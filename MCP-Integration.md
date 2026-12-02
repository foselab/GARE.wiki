# MCP Integration and Schema Enforcement

This page describes how the framework connects the stochastic orchestration (*LangGraph*) with the deterministic verification service, using **MCP (Model Context Protocol)** as the transport over `stdio` and **Pydantic** models for runtime *schema enforcement*. To add a new domain see [New Use Case](New-Use-Case).

---

## 1. Protocol Map

The architecture separates the *in-process* orchestration from the *out-of-process* services. The core communicates with **a single** MCP server, that of the use case, which contains the enforcement framework and talks to AsmetaS via REST:

```mermaid
flowchart TD
    subgraph Cloud["External API Layer"]
        GeminiAPI["Google Gemini API"]
    end

    subgraph Host["LangGraph Host (core/, in-process)"]
        Planner["PlannerNode (LLM)"]
        Gate["FormalGateNode (Formal Guard)"]

        Planner -->|"1. Candidate action"| Gate
        Gate -->|"2. Decision or read result"| Planner
    end

    Planner <-->|"HTTPS / REST"| GeminiAPI

    subgraph MCPServer["Use case MCP server (stdio subprocess)"]
        Facade["enforcement/mcp_facade.py<br/>get_system_state, get_plan_status, submit_plan"]
        Gateway["enforcement/gateway.py<br/>enforcer, preview, commit, ACK"]
        Facade --> Gateway
    end

    Gate <-->|"MCP via stdio (persistent session)"| Facade

    subgraph BackendRuntime["Java Backend"]
        AsmetaSServer["AsmetaS Web Service"]
    end

    Gateway <-->|"HTTP / REST"| AsmetaSServer
```

The server is defined in `core/agent_graph.py` (`_build_mcp_config`) and connected through `MultiServerMCPClient` of `langchain-mcp-adapters`:
* the command is `UseCaseConfig.mcp_server_command` of the active use case;
* the server gets the AsmetaS address from the `ASMETAS_URL` variable, passed explicitly in the subprocess environment;
* there is **a single, persistent** MCP session (`client.session(...)`), not a new process for every call, because the server holds the live system and the enforcement state in memory.


---

## 2. How the MCP Integration Works

MCP is the standardized **Agent-to-Tool** communication protocol. The infrastructure has three levels:

1. **Transport (JSON-RPC 2.0 over `stdio`)**: the MCP server is an isolated subprocess. If its initialization fails (AsmetaS offline, model that cannot be loaded) the process terminates and the chat does not start.
2. **Messaging (MCP protocol)**: tools are discovered with `tools/list` and invoked with `tools/call`. The **MCP annotation** `readOnlyHint` tells the Formal Gate which tools are read-only.
3. **Schema Enforcement (Pydantic)**: the parameters of `submit_plan` are described by Pydantic models that MCP exposes to the LLM as JSON Schema, and the server validates them again on input.

The three exposed tools, generic and identical for every use case, are described in section 3.

---

## 3. The Use Case MCP Server


For each use case there is **a single MCP server**, run as an isolated subprocess communicating over standard input/output (`stdio`). There is no longer a separate server for AsmetaS or for the environment: the use case's server contains the enforcement framework, which talks directly to AsmetaS-web-service via REST.

```text
use_cases/
└── pillbox/
    ├── config.py          # UseCaseConfig (server command, steps per turn, Planner instructions)
    ├── mcp_server.py      # Calls enforcement.bootstrap.run_mcp_server(binding, enforcement.json)
    ├── binding.py         # ModelBinding: translation to/from the ASM I/O
    ├── enforcement.json   # Models to upload and trusted parameters
    ├── run_scenario.py    # Experiments without the LLM (optional)
    └── scenarios/         # JSON plans (M1, M2-A, M2-B, M2-C)
```

The server is thin: `enforcement/mcp_facade.py` exposes three generic tools, the same for every use case, with no ASM steps, domain rules or commit logic.

| Tool | Parameters | Read-only | Description |
| :--- | :--- | :---: | :--- |
| `get_system_state` | None | ✅ (`readOnlyHint`) | Current state and version of the managed system, read from the live ASM model. The content is the `summary` of the use case's binding (for the pillbox: version, `medication`, times, latest commands). |
| `get_plan_status` | `request_id: str` | ✅ (`readOnlyHint`) | Outcome of an already submitted plan, without executing it again. |
| `submit_plan` | `submission: Plan` | ❌ | The only actuating tool. It verifies the plan with the ASMs, executes at most the **first** action (original or corrected) and returns the decision. |

`Plan` is `{request_id, expected_version, actions[], goals?}`; each action is `{kind, parameters}`. The description of `submit_plan` is composed: the common part (plan fields, the rule "only the first action is applied") belongs to the framework, the domain part (allowed actions, parameters, `goals`) is provided by `ModelBinding.plan_description()`. When a decision has a reason, the result includes `reason_explanation`, taken from `ModelBinding.reason_glossary()`. The actions after the first serve to verify the plan: to execute them the agent reads the state again and resends them with the new version. The `submission` parameter name and the tool names are fixed in `enforcement/contracts.py` (`SUBMIT_TOOL`, `SUBMIT_ARGUMENT`, `STATE_TOOL`).

Only read tools skip the Formal Gate: the gate recognizes them from the MCP annotation `readOnlyHint=True`.

### 3.1 Model upload (`enforcement/deploy.py`)
Before serving requests, the server uploads to AsmetaS the models and libraries listed in the `asmeta` section of `enforcement.json`:
* **service with no active sessions**: uploads all files, replacing those with the same name;
* **service with active sessions**: uploads only the missing files, with a warning for the existing ones;
* at the end it checks that the service has stored all the files, otherwise startup fails.

The libraries (`StandardLibrary.asm`) end up in the service's models folder, because the models import them from their own folder (`import StandardLibrary`).

---

## 4. Startup and Fail-Fast

Since the safety of the actions depends on the formal barrier, the system cannot operate without the guard active:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as core/agent_graph.py
    participant Server as Use case MCP server
    participant AsmetaS as AsmetaS-web-service (port 8080)

    User->>Agent: Start (python core/agent_graph.py or docker)
    Agent->>Agent: load_use_case(USE_CASE)
    alt USE_CASE not set, use case missing or invalid
        Agent->>User: initialization error, exit (exit 1)
    end
    Agent->>Server: Spawn subprocess stdio

    rect rgb(30, 41, 59)
        note over Server, AsmetaS: Model upload and gateway initialization
        Server->>AsmetaS: POST /upload-model, POST /start, PUT /step
        alt AsmetaS offline or model cannot be loaded
            AsmetaS--xServer: Error
            Server--xAgent: The process terminates, pipe closed
            Agent->>User: session error, exit (exit 1)
            note over Agent, User: THE CHAT DOES NOT START (FAIL-FAST)
        else Gateway initialized
            Agent->>Server: list_tools (submit_plan, get_system_state)
            Agent->>Server: get_system_state
            Server-->>Agent: System state
            Agent->>User: Interactive prompt "You:"
        end
    end
```

The agent keeps **a single persistent MCP session** with the server for the whole chat, because the server holds the live system and the enforcement state in memory. Before opening the chat it checks that `submit_plan` exists and that `get_system_state` is declared read-only and answers with a valid state.

> [!CAUTION]
> If the handshake fails at startup, the framework must **Fail-Fast**, stopping the process before the user input loop.

---

## 5. Execution Flow

1. **Initialization and discovery** (`enforcement_session`):
   - the agent starts the MCP server and loads its tools;
   - the server, before serving, uploads the models to AsmetaS and initializes the gateway;
   - the agent checks that `submit_plan` exists and that `get_system_state` is read-only, then invokes it as a *health check*. An empty or non-JSON answer, or one with status `recovery_required`, stops the startup.
2. **Runtime interception**:
   - the Planner proposes a tool call;
   - if the tool is read-only the Formal Gate executes it directly (`BYPASS`); if it is `submit_plan` the gate assigns a new `request_id` and sends it to the server; any other tool ends the turn with `ERROR`.
3. **Verification and execution in the server**: the gateway queries the ASM scheduler, simulates the correction (if any) on a twin, executes the command on the live system and verifies the ACK (see [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)).
4. **Return to the Planner**: the decision (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`) becomes, as is, the gate's verdict and a `ToolMessage` with the reason and the actions still to be executed.


---

## 6. Pydantic Validation Contracts

The shared types are in `enforcement/contracts.py`. The plan sent by the Planner is:

```python
class Action(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    kind: str
    parameters: dict[str, Any]

class Plan(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    request_id: str = Field(min_length=1, max_length=100)
    expected_version: int = Field(ge=0)
    actions: list[Action] = Field(min_length=1, max_length=32)
    goals: dict[str, Any] = Field(default_factory=dict)

    @field_validator("goals", mode="before")
    @classmethod
    def _null_goals_are_empty(cls, value: Any) -> Any:
        return {} if value is None or value == "" else value
```

* `extra="forbid"` and `strict=True` reject fields added by the LLM and implicit type conversions.
* The only exception is `goals`: `null` and `""` become `{}`. The LLM often sends an empty value instead of omitting an optional field, and all three mean "no constraint". Without this conversion every such submission was rejected and cost a step of the turn. Any other string is still rejected and the schema shown to the LLM does not change.
* After the schema, the use case's `ModelBinding` runs `validate_plan` (action type, parameters and allowed values).
* A non-conforming plan returns `status: invalid_request` and the gate turns it into `REPLAN`: nothing reaches the ASMs and the Planner receives the reason, followed by an instruction: fix only the format without removing actions or constraints, or explain to the user that the request cannot be carried out (see [Architecture](Architecture), §3.2).

The operational outcomes of the server have these `status` values:

| Status | Meaning | Gate verdict |
| :--- | :--- | :--- |
| `completed` | The gateway has a decision (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`). | the decision becomes the verdict (see `FINAL_DECISIONS`) |
| `invalid_request` | Plan rejected by schema or binding. | `REPLAN` |
| `recovery_required` | Inconsistency or AsmetaS error: the gateway rejects every write until restart. | `ERROR`, end of turn |


---

## 7. Component Comparison

| Component | Location | Communication | Contract |
| :--- | :--- | :--- | :---: |
| **`PlannerNode`** | In-process (Python) | RAM (`AgentState`) | N/A (State Schema) |
| **`FormalGateNode`** | In-process (Python) | RAM (`AgentState`) | N/A (State Schema) |
| **Use case MCP server** | Out-of-process (subprocess) | MCP (JSON-RPC over `stdio`) | **✅ Pydantic (`Plan`) + `readOnlyHint`** |
| **AsmetaS-web-service** | External service | HTTP / REST (port 8080) | Fixed REST API |
