# Wiki

Documentation of **GARE**, the neuro-symbolic architecture that integrates **LangGraph**, the **Model Context Protocol (MCP)** and deterministic runtime formal verification based on **AsmetaS** (Abstract State Machines).

---

### Architecture
* **[Architecture](Architecture)**: core, enforcement, use cases, LangGraph nodes and runtime flow.
* **[MCP Integration](MCP-Integration)**: MCP server, tools, fail-fast startup and schema enforcement with Pydantic.
* **[Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)**: scheduler, preview on a twin, commit with ACK, known limitations.
* **[Formal Verification with AsmetaS](Formal-Verification-with-AsmetaS)**: ASMs, REST service and pillbox models.

### Guides
* **[New Use Case](New-Use-Case)**: how to connect a new domain.
* **[Examples](Examples)**: pillbox scenarios, traces and experiments without the LLM.
* **[Multi-Turn Session](Multi-Turn-Session)**: a 9-turn chat on the same state, with outcome and full trace.

### Project
* **[Development Roadmap](Development-Roadmap)**: completed phases, goals and history of design choices.
