# Preview-Based Runtime Enforcement

> [!NOTE]
> **Status: implemented** and the only flow of the project (PGA architecture, already in `main`), use case `use_cases/pillbox/`. The search for the correction is deterministic (commit `29d27c8` of the original `agentic-mcp-framework` repository) and the slowness on wide windows is resolved (see section 4).

The component extends the Formal Gate with a **counterfactual** check. When the enforcer corrects an action of the agent, the correction and the rest of the plan are simulated on an **isolated twin** of the system. The correction is executed on the real system only if:
- the outcome of the simulation is `COMPATIBLE`;
- the real state has not changed in the meantime.

In all other cases the agent must replan.

**Guiding principle:** all safety decisions are in the ASM models. Python only starts the sessions on AsmetaS-web-service, executes the steps, passes the outputs of one model as inputs of another and checks that requests, commands and acknowledgements match. AsmetaComp is not used.

---

## 1. Outcomes and Their Mapping in the Graph

The MCP server answers with a decision of the scheduler, which the Formal Gate uses as is as its verdict (`FINAL_DECISIONS` in `enforcement/contracts.py`):

| Decision | What happens |
| :--- | :--- |
| `ALLOW` | action executed as is; the Planner continues |
| `REPLACE` | corrected version executed (e.g. 17:30 → 17:00); the Planner continues |
| `REPLAN` | nothing executed; the Planner receives the reason and replans |
| `BLOCK` | nothing executed; the Planner can only explain to the user, without tools |

Component roles:

| Role | Component |
| :--- | :--- |
| MCP server | `use_cases/pillbox/mcp_server.py` (contains the enforcement framework) |
| Actuating tool | `submit_plan` (the only one allowed) |
| Read-only tools (`readOnlyHint`) | `get_system_state`, `get_plan_status` |
| Who decides | `scheduler.asm` + `PreviewCoordinator.asm` |
| State being reasoned on | **read** from the simulated pillbox (`pillboxDevice.asm`), not declared by the Planner |
| What is verified | the first action and, if it needs correcting, also the rest of the plan on the twin |
| Who executes | the MCP server itself, with acknowledgement (ACK) from the pillbox |
| Verifier error | end of turn (`ERROR`), no fallback action |

### An example

User: *"move the 12:10 sumatriptan to 17:30, then the second dose to 18:20"*:
1. the Planner reads `get_system_state`: `compartment2 = [730, 1140]`, version 0;
2. it sends `submit_plan` with two actions: dose 0 → 1050 and dose 1 → 1100;
3. the scheduler sees that 1050 is too close to 1140 (minimum gap 120) and proposes the correction 1020;
4. the correction and the remaining action are executed on the **twin**: `[1020, 1100]` has a gap of 80 < 120;
5. the coordinator answers `CONFLICT` → `REPLAN` with reason `PREVIEW_CONFLICT_REASON`. Nothing has been written to the real pillbox.

Without the second action the preview would be `COMPATIBLE`: the correction 1020 is executed and acknowledged (`REPLACE`).

---

## 2. Architecture

```
core/ (LangGraph)                        use_cases/pillbox/mcp_server.py (separate process)
  Planner ──► Formal Gate ── MCP stdio ──► enforcement/mcp_facade.py
     ▲             │ (persistent session)          │
     └─────────────┘                         enforcement/gateway.py
                                                   │
                                     enforcement/preview_orchestrator.py
                                                   │
                                      enforcement/rest_client.py ── HTTP ──► AsmetaS-web-service
```

The enforcement framework is **external to LangGraph**: it runs in the process of the use case's MCP server. The agent keeps **a single MCP session** with that server for the whole chat, because the server holds the simulated pillbox and the enforcement state in memory.

### Folders

| Folder | Content |
| :--- | :--- |
| `resources/models/` | `scheduler.asm`, `PreviewCoordinator.asm`, `pillboxDevice.asm`, `configurationMgr.asm`, `knowledge.asm` |
| `resources/libraries/` | `StandardLibrary.asm` |
| `enforcement/` | generic, domain-free framework (derived from the `PGA_Simple` prototype) |
| `use_cases/pillbox/` | `binding.py` (translation to/from the ASM I/O), `enforcement.json`, `mcp_server.py`, `run_scenario.py`, `config.py`, `scenarios/` |

### Modules of `enforcement/`

| Module | Role |
| :--- | :--- |
| `rest_client.py` | multi-session REST client; closes only its own sessions; no retry of writes |
| `asm_runtime.py` | session lifecycle; reconstruction of the twin by replaying the input history of the live system, checking that the states match |
| `preview_orchestrator.py` | executes correction + remaining actions on the twin and calls the coordinator after each step |
| `gateway.py` | request → scheduler → preview → commit on the live system → ACK |
| `deploy.py` | uploads the models listed in `enforcement.json` to the web service |
| `mcp_facade.py` | MCP tools `get_system_state`, `get_plan_status` (read-only) and `submit_plan` |
| `bootstrap.py` | generic entry points `run_mcp_server` and `run_scenario_cli` |
| `contracts.py` | shared types, `ModelBinding` protocol, contract with the Formal Gate |

### Role of the models

| Model | Session | Role |
| :--- | :--- | :--- |
| `pillboxDevice.asm` | live (for the whole chat) + twin (for each preview) | the simulated pillbox: applies the commands and acknowledges them |
| `scheduler.asm` | one, for the whole chat | the enforcer: validates the request, searches for the correction, requests the preview, issues the command, waits for the ACK |
| `PreviewCoordinator.asm` | one per preview | judges the simulated plan: `COMPATIBLE` / `CONFLICT` / `UNKNOWN` |
| `configurationMgr.asm` | one, for the whole chat | updated with the live state at startup and after each commit |
| `knowledge.asm` | none (imported module) | domain data (medications, interferences), imported by the scheduler, the coordinator and `configurationMgr` |

`pillbox.asm` was renamed `pillboxDevice.asm` because AsmetaS-web-service already contains a model with that name.

---

## 3. Flow of a request (`gateway.submit_plan`)

1. **Validation** of the plan (pydantic + `binding.validate_plan`). A `request_id` already used with the same plan returns the previous result, never a second commit.
2. **Snapshot** of the live system: state + input history.
3. **Scheduler step** with the first action. In order, the scheduler checks:
   - the dose exists, otherwise `BLOCK INVALID_TARGET`;
   - `expected_version` equals the live version, otherwise `REPLAN STALE_STATE`;
   - the window of the goals is consistent, otherwise `BLOCK INVALID_WINDOW`;
   - admissible time → direct command (`ALLOW`, **without preview**);
   - otherwise it searches for the closest admissible time: if none exists `REPLAN NO_LOCAL_REPAIR`, if one exists it requests the preview.
4. **Preview** (only for a correction):
   - new session of `pillboxDevice.asm`, reconstructed by replaying the history of the live system; the states are checked to match;
   - new session of `PreviewCoordinator.asm`: `begin`, then for each action (correction + remaining ones) a step on the twin and an `inspect`, finally `finalize` with the goals;
   - both sessions are closed; the live system is never touched.
5. **Second scheduler step** with the preview outcome: with `COMPATIBLE` and an unchanged version it issues the command, otherwise `REPLAN` (`PREVIEW_CONFLICT_REASON` or `PREVIEW_UNAVAILABLE`).
6. **Checks before the commit**, all in Python:
   - the identifier and base version of the command are those of the request;
   - the command is exactly the evaluated action (or the correction validated by the preview);
   - the live state has not changed since the snapshot.
7. **Commit and ACK:** step of the live system with the command, then scheduler step with the updated state. The final decision and the pillbox acknowledgement must agree.

**Only the first action** of the plan (original or corrected) is executed. The following actions serve only the preview; to execute them the Planner reads the state again and resends them.

Any inconsistency or AsmetaS error is not an ASM verdict: the gateway answers `recovery_required` and rejects every further write until the MCP server is restarted.

### 3.1 `last_applied_command` and `last_rejected_command`

Each plan evaluated by the enforcer gets a command number, starting from 101. For each compartment, `get_system_state` reports two numbers, read from `pillboxDevice.asm`:

| Field | Meaning | ASM function |
| :--- | :--- | :--- |
| `last_applied_command` | Number of the last command the pillbox executed on that compartment. | `lastAppliedCommandId` |
| `last_rejected_command` | Number of the last command the pillbox received for that compartment and refused. | `lastRejectedCommandId` |

* **The value `0`** means that no command has been applied (or rejected) since startup.
* **Purpose:** they are the pillbox's acknowledgement (ACK). After sending a command, the gateway and the scheduler compare its number with these fields to know whether it was applied. The pillbox also uses them to ignore a command whose number is the last one it applied or rejected on that compartment.
* **A request stopped by the scheduler appears in neither field.** With `BLOCK`, or with `REPLAN` before the commit, no command reaches the pillbox. Its number is still used up, so the numbers can have gaps.
* **When the pillbox rejects a command:** it is based on an old state version, the dose does not exist or has already passed, or the new time has already passed. The scheduler then answers `REPLAN` with reason `COMMIT_REJECTED`.
* **Why `last_rejected_command` normally stays `0`:** the scheduler checks the same conditions first, the gateway checks that the state has not changed just before sending the command, and the simulated clock does not advance. The pillbox check is a second protection; the scenarios and the [Multi-Turn Session](Multi-Turn-Session) do not exercise it.

---

## 4. Known limitations and open issues

- **Correction time (resolved):** with the non-deterministic search (`choose`) the `scheduler.asm` step on wide windows (`[0, 1439]`: fosamax and second sumatriptan dose) took from 2.6 to 218 s, and with the 30 s timeout per call it usually ended in `recovery_required`. Commit `29d27c8` of the original repository replaced it with a deterministic scan in a single step (`r_FindClosestCorrection`): the request *"move the fosamax to 8"* now completes in about 1 s, with the same outcome (`REPLACE` at 370). The time of the ASM step alone has not been measured precisely; the scan is linear in the width of the window, so windows much wider than a day should be rechecked.
- **Gateway blocked after an error:** after `recovery_required` every write is rejected until the MCP server is restarted.
- **State reset on restart:** the simulated pillbox lives in the MCP server process; restarting the agent starts again from version 0.
- **Full replay at every preview:** the twin replays the whole history of the live system (limit of 1000 steps). Fine for experiments, not for long sessions.
- **Source hashes:** the check that the models do not change during execution covers `resources/models/`, not the libraries.
- **Split plan:** that the Planner does not split a plan after `PREVIEW_CONFLICT_REASON` is guaranteed only by the instructions, not by the server.
