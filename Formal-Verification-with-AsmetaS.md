# Formal Verification with AsmetaS

This page presents the theoretical foundations and the practical implementation of the formal guard based on **AsmetaS** and **Abstract State Machines (ASM)** in **GARE**.

---

## 1. Theoretical Foundations: Abstract State Machines (ASM)

**Abstract State Machines (ASM)**, introduced by Yuri Gurevich, provide a rigorous mathematical model for describing discrete state-transition systems.

A state of an ASM is an algebraic structure that maps a set of function symbols to their values in specific domains.

### Types of Functions in an ASM
1. **`monitored` (Inputs)**:
   - Values read from the external environment at every execution step.
   - In the agentic architecture, they represent readings of the system state (e.g. `scheduleVersion: Natural`, `previewOutcome: PreviewOutcome`) and the agent's request (e.g. `agentRequestedTime: Natural`).
   - The ASM cannot modify these functions: it takes them as external stimuli.
2. **`controlled`**:
   - Internal state variables managed and modified by the ASM's transition rules.
3. **`out` (Outputs)**:
   - Decisions produced by the ASM for the outside world (e.g. `agentDecision: AgentDecision`, `agentReason: AgentReason`). They represent the enforcer's decision and, with `REPLACE`, the correction computed by the formal logic.
4. **`static`**:
   - Immutable constants of the mathematical model.

---

## 2. The `AsmetaS@run.time` Microservice

The formal simulator runs as a REST microservice (`AsmetaS-web-service`), which exposes the `AsmetaServer.jar` execution engine at `http://localhost:8080` (variable `ASMETAS_URL`). The service **cannot be modified**; the framework uses it only through the client [`enforcement/rest_client.py`], which manages multiple sessions, closes only its own and never retries writes.

Endpoints used:

* **`GET /model-list`**: lists the models present (inventory, used after the upload to check that the service has stored them).
* **`POST /upload-model`**: uploads a model or a library (`enforcement/deploy.py`).
* **`POST /start?name={model}`**: starts a simulation session and returns a positive numeric ID.
* **`PUT /step`**: executes a transition step, sending the monitored variables and extracting the computed outputs.
* **`GET /get-model-status?id={id}`**: reads the current state of a session without advancing it.
* **`GET /running-models`**: lists the active sessions (determines whether the service is free).
* **`DELETE /stop-model?id={id}`**: ends the session, freeing the slot.

---

## 3. Analysis of the Formal Specification: the Pillbox Models

The models are in `resources/models/` and are uploaded at startup. Each has a precise role (the full table is in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)):

| Model | Formal role |
| :--- | :--- |
| `scheduler.asm` | **Enforcer**: validates the request, decides `ALLOW` / `REPLACE` / `REPLAN` / `BLOCK` with a reason, searches for the correction, requests the preview and waits for the ACK. |
| `PreviewCoordinator.asm` | Judges the plan simulated on the twin: `PREVIEW_COMPATIBLE`, `PREVIEW_CONFLICT` or `PREVIEW_UNKNOWN`. |
| `pillboxDevice.asm` | The simulated system: applies the commands and acknowledges them. |
| `configurationMgr.asm`, `knowledge.asm` | Configuration updated with the live state; domain data (medications, interferences). |

### 3.1 Enforcer protocol

The scheduler is a phase machine (`AgentPhase = AP_IDLE | AP_WAIT_PREVIEW | AP_WAIT_COMMIT`) that communicates with Python through `monitored` and `out` functions. An ASM step never contains Python logic: the gateway only passes the value of an `out` function as a `monitored` function of the other model.

| Direction | Main functions |
| :--- | :--- |
| Request → scheduler | `agentRequestPending`, `agentRequestId`, `agentTargetCompartment`, `agentTargetDoseIndex`, `agentRequestedTime`, `patientAvailableFrom`, `agentGoalLatestTime`, `agentExpectedScheduleVersion` |
| Live state → scheduler | `scheduleVersion`, `lastAppliedCommandId`, `lastRejectedCommandId`, clinical window (`clinicalEarliestTime`, `clinicalLatestTime`) |
| Scheduler → Python | `agentDecision`, `agentReason`, `decisionRequestId`, preview request (`previewRequested`, `previewCandidateTime`, ...), command (`commandId`, `newTime`, `agentUpdate`) |
| Coordinator → scheduler | `previewCompleted`, `previewOutcome`, `previewResultRequestId`, `previewResultBaseVersion` |

Returned reasons (`AgentReason`): `NO_REASON`, `INVALID_TARGET`, `STALE_STATE`, `INVALID_WINDOW`, `NO_LOCAL_REPAIR`, `PREVIEW_CONFLICT_REASON`, `PREVIEW_UNAVAILABLE`, `REACTIVE_PRIORITY`, `COMMIT_REJECTED`, `COMMIT_TIMEOUT`.

### 3.2 Deterministic search for the correction

When the requested time is not admissible, the scheduler searches for the closest admissible time with the rule `r_FindClosestCorrection`:

```asm
rule r_FindClosestCorrection =
    seq
        par
            repairScanTime := clinicalEarliestTime
            repairBestTime := 0n
            repairBestDistance := 0
            repairFound := false
        endpar
        while repairScanTime <= clinicalLatestTime do
            seq
                if agentTimeAdmissible(repairScanTime) then
                    let ($distance = agentTimeDistance(repairScanTime,agentRequestedTime)) in
                        if not repairFound or $distance < repairBestDistance then
                            par
                                repairBestTime := repairScanTime
                                repairBestDistance := $distance
                                repairFound := true
                            endpar
                        endif
                    endlet
                endif
                repairScanTime := repairScanTime + 1n
            endseq
    endseq
```

* **A single increasing scan** of the clinical window: when distances are equal the lowest time is kept, so the result is deterministic.
* **All iterations happen in the same ASM step** (`seq` / `while`), with no intermediate states visible from outside.
* If `repairFound` stays false, the decision is `REPLAN` with reason `NO_LOCAL_REPAIR`; otherwise the scheduler requests the preview of the correction.
* Since commit `29d27c8` of the original `agentic-mcp-framework` repository, it replaces a `choose` with a minimality condition (nested `forall`), which AsmetaS evaluated by trying the times in random order, with highly variable durations (see the limitations section in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)).

### 3.3 Example: sumatriptan dose

Given `compartment2 = [730, 1140]`, a minimum gap of 120 between two doses and the request *dose 0 → 1050*:
* 1050 is 90 minutes from 1140: not admissible;
* the admissible time closest to the request is 1020 (120 minutes from 1140), hence `REPLACE`;
* the correction is simulated on the twin and the coordinator answers `PREVIEW_COMPATIBLE`; only then does the command go to the live system.

With a second action `dose 1 → 1100` the twin reaches `[1020, 1100]` (80 < 120): `PREVIEW_CONFLICT` and therefore `REPLAN` with `PREVIEW_CONFLICT_REASON`, without writing anything to the real system. The full traces are in [Examples](Examples).

---

## 4. Domain Independence of the Framework

`core/` and `enforcement/` are independent of the domain: no safety rule is written in Python and every verdict comes from the ASMs (see [Architecture](Architecture) and [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)). A new domain needs a model of the system, an enforcer and a preview coordinator, with the interfaces read by the binding (see [New Use Case](New-Use-Case)).
