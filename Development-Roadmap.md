# Development Roadmap

Development plan of the framework, tracking completed phases and future goals:

- [x] **Architectural Setup:** Docker environment configuration and project containerization.
- [x] **Toy Example (Echo & Petstore):** First test of the MCP protocol, connecting external tools over standard I/O.
- [x] **Interactive CLI & UI Formatter:** Interactive terminal with clean Rich formatting, decoupled in `cli_formatter.py`.
- [x] **LangGraph Integration (Formal Gate):** Graph with the `PlannerNode` and `FormalGateNode` nodes and conditional routing.
- [x] **Domain-Agnostic Formal Gate:** No domain logic hardcoded in the core; the domain comes from `UseCaseConfig`.
- [x] **Simplified Integration:** Removal of the A2A federation (Agent Card).
- [x] **Multi-Use-Case Support:** Separation between the generic engine (`core/`) and the use cases (`use_cases/<name>/`), configured through `UseCaseConfig` and selected with `USE_CASE`.
- [x] **Fail-Closed Gate:** Bypass allowed only for tools annotated `readOnlyHint`, a single verified action per response and a limit on steps per turn.
- [x] **Enforcement framework (`enforcement/`):** Multiple AsmetaS sessions orchestrated without AsmetaComp, preview on an isolated twin, commit with acknowledgement (ACK) and a generic MCP facade (`submit_plan`, `get_system_state`, `get_plan_status`).
- [x] **Pillbox use case:** Binding, enforcement configuration and scenarios M1, M2-A, M2-B and M2-C, which can also run without the LLM (`run_scenario.py`).
- [x] **Models in `resources/`:** The ASM models live in the repository, and the use case's MCP server uploads them to AsmetaS at startup.
- [x] **PGA Architecture:** There is a single Formal Gate and it works only in `submit` mode: verification and execution take place in the use case's MCP server.
- [x] **Removal of the Vehicle use case:** Removed the `vehicle` use case, the `sanitise` mode, the `EnvironmentNode`, the AsmetaS MCP adapter (`core/mcp_server/`) and the `SanitiseResult` contract.
- [x] **Deterministic search for the correction:** `scheduler.asm` searches for the closest admissible time with a loop in a single ASM step (`r_FindClosestCorrection`) instead of the non-deterministic `choose`. Verified in chat: the correction on the `[0, 1439]` window goes from over 30 s (timeout) to about 1 s.
- [ ] **Multi-Domain Extension:** Integration of a second use case, to validate that `core/` and `enforcement/` are independent of the domain.
- [ ] **Web UI / Dashboard:** Optional graphical interface (e.g. Streamlit or FastAPI WebSockets) alongside the terminal CLI.

---

## History of design choices

- **Initial design (superseded):** coordinator translated into Python and in-memory twin behind a `PreviewSystem` interface, with a `preview_gate` node in LangGraph.
- **Professor's guidance (October 2026):**
  - proceed incrementally;
  - all logic in the ASMs, Python only as orchestrator, no AsmetaComp; reference prototype `PGA_Simple`;
  - Formal Gate as a LangGraph node that talks to the MCP server, enforcement external to LangGraph;
  - models in `resources/` with a configuration file, as in `medicine_reminder_example` of AsmetaS-web-service;
  - keep the JSON scenario runner for the experiments.
- **Implementation:** phases 0-4 of the `feat/implement-pga-architecture` branch of the original `agentic-mcp-framework` repository (project rules, prototype import, MCP server, gate in `submit` mode, chat tests).
