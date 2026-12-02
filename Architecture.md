# Architecture

This page describes the logical and software architecture of **GARE**: how the stateful orchestration of **LangGraph** integrates with the **Model Context Protocol (MCP)** and with deterministic runtime formal verification based on **AsmetaS**.

---

## 1. Overview: The Neuro-Symbolic Pattern

Large language models (LLMs) are powerful for high-level reasoning, understanding human intentions and breaking down tasks, but they are intrinsically **probabilistic**: they can hallucinate, violate constraints and offer no mathematical guarantees of correctness.

In mission-critical applications (medical robotics, industrial systems, healthcare devices) direct actuation by an LLM is unacceptable.

**GARE** addresses this challenge with a **neuro-symbolic** architecture:
* **Neural (Probabilistic) Component**: the LLM acts as the *Planner*, understands the user and plans the actions.
* **Symbolic (Deterministic) Component**: the *Formal Gate* forwards every action to the use case's MCP server. The server verifies it with the **ASM** (*Abstract State Machines*) models executed on **AsmetaS**, executes it on the live system and returns the decision.

The system separates the generic engine (`core/`), the enforcement framework (`enforcement/`), the use cases (`use_cases/`), the ASM models (`resources/`) and the external formal verification service.

```mermaid
flowchart TD
    User["User (CLI stdin / stdout)"]

    subgraph AgentFramework["GARE"]
        direction TB

        subgraph Core["core/ (generic engine, no domain logic)"]
            Main["agent_graph.py (Entrypoint / Orchestrator)"]
            Config["config.py (UseCaseConfig, load_use_case)"]
            Planner["Planner Node (LLM: Gemini)"]
            FormalGate["Formal Gate Node (Deterministic, fail-closed)"]
        end

        subgraph Server["Process of the use case's MCP server"]
            UseCase["use_cases/name/ (mcp_server.py, binding.py, enforcement.json)"]
            Enforcement["enforcement/ (bootstrap, MCP facade, gateway, preview, runtime)"]
        end

        Resources["resources/ (ASM models and libraries)"]

        Main --> Config
        Main --> Planner
        Planner -->|Action proposal| FormalGate
        FormalGate -->|Decision or feedback| Planner
        FormalGate -.->|submit_plan and reads via MCP stdio| Enforcement
        UseCase --> Enforcement
        Resources -.->|uploaded at startup| Enforcement
    end

    AsmetaSWS["AsmetaS-web-service (Java / Spring Boot)\nExternal REST service (FOSelab), NOT MODIFIABLE\nStores and executes the .asm files"]

    User <-->|Requests / Responses| Main
    Enforcement <-->|HTTP / REST port 8080| AsmetaSWS
```

The LangGraph graph has only two nodes, **Planner** and **Formal Gate**. There is no node that executes the actions after the gate: execution on the live system takes place inside the MCP server, only after verification. The Formal Gate directly executes only the tools declared read-only.

> [!NOTE]
> The verification mechanism (scheduler, preview on a twin, commit with ACK) is described in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

---

## 2. Project Structure: Core, Enforcement and Use Cases

```text
core/                         Generic orchestration engine (domain-independent)
  agent_graph.py              Entrypoint: LangGraph graph Planner <-> Formal Gate, MCP session, CLI loop
  agent_state.py              Schema of the shared state (AgentState)
  planner_node.py             LLM node and planner routing
  formal_gate_node.py         Formal Gate: direct reads, submit_plan, blocking of everything else; decodes MCP responses
  cli_formatter.py            Terminal rendering (Rich) and input reading
  config.py                   UseCaseConfig and use case loading
enforcement/                  Enforcement framework (external to LangGraph, domain-free)
  contracts.py                Shared types, ModelBinding protocol, contract with the Formal Gate
  rest_client.py              Multi-session REST client to AsmetaS-web-service
  asm_runtime.py              Session lifecycle, reconstruction of the twin
  preview_orchestrator.py     Simulation of the correction and remaining actions on the twin
  gateway.py                  Request -> enforcer -> preview -> commit on the live system -> ACK
  deploy.py                   Upload of the models to AsmetaS
  mcp_facade.py               MCP tools get_system_state, get_plan_status, submit_plan
  bootstrap.py                Entry points run_mcp_server and run_scenario_cli
use_cases/
  pillbox/                    Simulated pillbox (reference use case)
    config.py                 USE_CASE = UseCaseConfig(...)
    mcp_server.py             Calls enforcement.bootstrap.run_mcp_server
    binding.py                ModelBinding implementation
    enforcement.json          Models to upload and trusted parameters
    run_scenario.py           Execution of JSON scenarios without the LLM
    scenarios/                M1, M2-A, M2-B, M2-C
resources/
  models/                     ASM models (scheduler, PreviewCoordinator, pillboxDevice, ...)
  libraries/                  ASM libraries (StandardLibrary.asm)
```

### 2.1 `core/`: generic orchestration engine
* **Role:** orchestrate the Planner and the Formal Gate with LangGraph. The conversation stays in memory for the whole chat (`InMemorySaver`); counters and verdict are reset at every turn.
* **What it does NOT include:**
  - the formal ASM models (`.asm`), which are in `resources/`;
  - domain logic: the Planner discovers the tools via MCP introspection, the Formal Gate recognizes read-only tools from the `readOnlyHint` annotation and every domain parameter comes from `UseCaseConfig`;
  - the verification engine: decisions come from the use case's MCP server.
* **Dependency on `enforcement/`:** the core imports only `enforcement/contracts.py`, for the contract with the server (tool names, final decisions, default AsmetaS URL). The rest of the enforcement runs in the server process.

### 2.2 `use_cases/<name>/`: use cases
Each use case connects the engine to a concrete domain. It must contain:
* `config.py` with `USE_CASE = UseCaseConfig(...)`;
* `binding.py` with the `ModelBinding` implementation;
* the enforcement configuration (`enforcement.json`), with the models to upload from `resources/` and the trusted parameters;
* `mcp_server.py`, which calls `enforcement.bootstrap.run_mcp_server`.

Optional: `run_scenario.py`, for controlled experiments without the LLM.

The active use case is chosen with the `USE_CASE` variable in `.env`. The variable is required and has no default: if it is missing, if the use case does not exist or if the configuration is incomplete, startup stops and lists the available use cases.

### 2.3 `UseCaseConfig` [`core/config.py`]
Everything the engine needs to know about a domain is contained in an immutable dataclass:

| Field | Description | Value for `pillbox` |
| :--- | :--- | :--- |
| `mcp_server_command` | Stdio command of the use case's MCP server. | `python use_cases/pillbox/mcp_server.py` |
| `max_steps_per_turn` | Limit of Planner steps per turn (at least 1). | `6` (default `3`) |
| `planner_hints` | Domain instructions appended to the Planner prompt. | what the system represents, time format towards the user (the rest comes from the binding) |

The verification logic does not appear here: models, clinical windows and minimum gaps are in `enforcement.json` and in the ASMs.

### 2.4 `enforcement/`: enforcement framework
It orchestrates multiple ASM models on AsmetaS-web-service, without AsmetaComp. It runs in the process of the use case's MCP server, **external to LangGraph**. Safety decisions stay in the ASMs; Python starts the sessions, executes the steps, connects outputs and inputs and checks the correlation between request, preview, command and ACK. The boundary with the domain is the `ModelBinding` protocol, implemented in `use_cases/<name>/binding.py`: it translates requests, commands and observations to and from the ASM I/O. The modules are detailed in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

### 2.5 `AsmetaS-web-service`: external service
Java application (JRE 17+, Spring Boot) from [foselab/AsmetaS-web-service](https://github.com/foselab/AsmetaS-web-service), listening on port `8080`. **It cannot be modified**: it must be treated as a black-box REST service. It stores and executes the ASM models and libraries, which the enforcement uploads at startup (see [Formal Verification with AsmetaS](Formal-Verification-with-AsmetaS)).

---

## 3. Anatomy of the LangGraph Nodes

The `StateGraph` is typed by `AgentState` [`core/agent_state.py`]:
* `messages`: the conversation;
* `guard_verdict`: the enforcer's decision as is (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`) or an outcome of the gate itself (`BYPASS`, `ERROR`);
* `guard_feedback`: the reason for the verdict;
* `planner_steps`: counter of the steps in the turn;
* `final_answer_only`: set by the gate, the Planner can only answer.

```mermaid
flowchart LR
    Start([User message]) --> Planner
    Planner -->|proposed tool| Gate[Formal Gate]
    Planner -->|answer| End([End of turn])
    Gate -->|BYPASS: read executed| Planner
    Gate -->|ALLOW / REPLACE / REPLAN| Planner
    Gate -->|BLOCK: answer only| Planner
    Gate -->|ERROR| End
```

### 3.1 `PlannerNode` [`core/planner_node.py`]
* **Responsibility**: interacts with the operator, maintains the context and formulates the candidate action with native tool calling.
* **System prompt**: the generic text, with no references to a domain, is in `core/planner_prompt.md`; `PlannerNode` reads it at startup and appends the `planner_hints` instructions (if the file is missing, startup stops). It is short (six rules) because what the code guarantees or what the gate writes in the result is not repeated. It contains the semantics of the Formal Gate markers (the only source from which the LLM infers the outcome of the verification), the rule of sending all the requested actions in a single `submit_plan` with at most one tool call per response, the rule of explaining reasons only through `reason_explanation` (in its own words, without quoting it, without showing the user verdict names or reason codes and without adding causes) and the prohibition on replacing an unsupported request with an action that has a different effect. The tools are not listed in the prompt: the LLM receives their names, descriptions and schemas through function calling (`bind_tools`). The allowed actions and the meaning of the reasons therefore come from the description of `submit_plan` and from the server's result, provided by the binding. The prompt and the descriptions are in English.
* **Step limit**: once `max_steps_per_turn` is reached, the LLM can only produce the final answer (`tool_choice="none"`). If it still returns a tool call or an empty answer, the call is not executed and the user receives a fixed notice.
* **Routing**: `planner_router` routes to `formal_gate` if the last message contains a `tool_call`, the limit has not been exceeded and `final_answer_only` is false; otherwise it ends the turn.

### 3.2 `FormalGateNode` [`core/formal_gate_node.py`]
* **Responsibility**: it is the only point the agent's actions pass through. It does not decide on safety, which is up to the ASMs, but applies the fail-closed rules and uses the server's decision as the verdict, adding the instructions for the Planner.
* **Fail-closed**: every tool call goes through the gate, and only two categories of tools have a way through:
  - tools with the MCP annotation `readOnlyHint` are executed directly (verdict `BYPASS`);
  - `submit_plan` goes to the MCP server, which verifies and executes it.

  Any other tool ends the turn with `ERROR`.
* **`request_id` assigned by the gate**: a new identifier at every submission; the LLM never chooses it.
* **A single action per response**: if the LLM proposes several tool calls in the same message, only the first is evaluated; the others receive an error `ToolMessage`.
* **Final decisions** (`FINAL_DECISIONS` in `enforcement/contracts.py`): the gate uses the server's decision as the verdict, without translating it. The message for the Planner starts with `[FORMAL GATE: <decision>]`.

| Decision (= verdict) | What happens |
| :--- | :--- |
| `ALLOW` | Action executed as proposed; the Planner continues. |
| `REPLACE` | The version corrected by the enforcer is executed (shielding, marker `[FORMAL GATE: REPLACE - SHIELDING APPLIED]`); the Planner continues. |
| `REPLAN` | Nothing executed; the Planner receives the reason and replans. |
| `BLOCK` | Nothing executed; the Planner can only explain to the user (`final_answer_only`). The result ends with `BLOCK_INSTRUCTION`: explain the reason and what the user could change in the request. |

* **Other outcomes**:
  - plan rejected before the ASMs (`invalid_request`, by schema or binding) → `REPLAN`. After the reason the gate adds `REJECTED_PLAN_INSTRUCTION`: if only the format is wrong, the Planner fixes it and resends the same plan without removing any of the user's actions or constraints; if the request cannot be carried out, it does not change it and explains why to the user;
  - `recovery_required`, a decision outside `FINAL_DECISIONS` or a transport error → `ERROR`, end of turn, no fallback action. The message states whether the command was applied, not applied or unknown.
* **Texts for the Planner**: the fixed texts (markers and instructions) are constants at the top of the file; those with values to insert (REPLACE and remaining actions) are built by `_shielding_notice` and `_remaining_actions_notice`. The instructions are in the result and not in the prompt because they are the last thing the LLM reads before acting or answering: after a `BLOCK` the final answer is generated with the tools disabled, and rules present only in the prompt were followed inconsistently.
* **Remaining actions**: after `ALLOW` or `REPLACE` the gate lists for the Planner the actions of the plan still to be executed. At most the first action of each submission is executed; the others must be resent one at a time in the same turn.

### 3.3 Routing after the Gate [`core/agent_graph.py`]
`gate_router` always routes back to the `planner` for `BYPASS`, `ALLOW`, `REPLACE`, `REPLAN` and `BLOCK`; after `BLOCK` the Planner can only answer. `ERROR` ends the turn at `END`.

---

## 4. Startup and Fail-Fast

If AsmetaS is unreachable or a model fails to load, the MCP server terminates and the chat does not start (fail-fast). The startup sequence and the handshake checks are in [MCP Integration](MCP-Integration#4-startup-and-fail-fast).

---

## 5. Runtime Operational Flow

During the chat, every user message follows this pipeline:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Planner as Planner (Gemini LLM)
    participant Gate as Formal Gate Node
    participant Server as Use case MCP server (enforcement)

    User->>Planner: User intention or command
    Planner->>Gate: Proposed tool call
    alt Tool annotated readOnlyHint
        Gate->>Server: BYPASS: read
        Server-->>Gate: result
        Gate-->>Planner: result of the read
    else Actuating tool other than submit_plan
        Gate-->>User: ERROR: action blocked, end of turn
    else submit_plan
        Gate->>Server: submit_plan (request_id assigned by the gate)
        Server->>Server: ASM enforcer, preview, commit on live system, ACK
        alt ALLOW / REPLACE
            Server-->>Gate: action executed (original or corrected)
            Gate-->>Planner: ALLOW / REPLACE with outcome and remaining actions
        else REPLAN or plan rejected before the ASMs
            Server-->>Gate: no change, reason
            Gate-->>Planner: feedback for replanning
        else BLOCK
            Server-->>Gate: no change, reason
            Gate-->>Planner: BLOCK, final answer only
        else operational error
            Gate-->>User: ERROR with the command outcome, end of turn
        end
    end
    Planner->>User: Final answer
```


Mapping to the phases of the agentic layer in the guide document:

| Phase | Where it happens | Detail |
| :--- | :--- | :--- |
| `load_context` | Planner + `get_system_state` | state reading, gate bypass (`readOnlyHint`) |
| `plan` | Planner (Gemini) | builds `submit_plan` with `expected_version`, actions and goals |
| `submit` | Formal Gate | assigns a new `request_id` and calls `submit_plan` on the persistent session |
| `route` | gate router | uses the decision as the verdict if it is in `FINAL_DECISIONS`, otherwise `ERROR` |
| `advance` / `replan` | Planner | after `ALLOW`/`REPLACE` it reads the state again and sends the next action; after `REPLAN` it replans using the reason; at most `max_steps_per_turn` (6) steps per turn |
| `respond` | Planner | final answer; after `BLOCK` it is the only thing allowed (`final_answer_only`) |

---

## 6. UI Decoupling: `cli_formatter.py`

Terminal formatting is isolated in [`core/cli_formatter.py`]:
* **Rich encapsulation**: style, colors, panels, tables, markdown and spinners reside in this module.
* **Step rendering**: `print_step_update(step_data)` shows the Planner's proposals and the gate's verdicts in real time (`ALLOW` in green, `REPLACE` and `REPLAN` in yellow, `BLOCK` and `ERROR` in red, `BYPASS` in gray).
* **Input**: pasted text stays a single message until Enter.
* **Text abstraction**: `extract_text_content()` extracts the text, leaving out signatures or internal metadata of the LLM providers.

---

## 7. Guidelines for Future Changes

1. **ASM models only in `resources/`**: do not copy `.asm` files to other folders.
2. **Do not modify the external web service**: every adaptation is made in the REST client of `enforcement/`.
3. **Keep Fail-Fast**: without a reachable AsmetaS or without the required models, the interactive session must not start.
4. **Keep Fail-Closed**: only `readOnlyHint` tools can skip the gate and the only actuating tool is `submit_plan`. No unverified action may reach the system.
5. **Domain independence**: `core/` and `enforcement/` assume no details of any use case. For a new domain see [New Use Case](New-Use-Case).
