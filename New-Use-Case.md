# New Use Case

Guide to replacing the pillbox with another critical system without touching `core/` or `enforcement/`. The MCP server and its tools are described in [MCP Integration](MCP-Integration).

---

### Structure of a use case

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

The pluggable architecture makes it possible to replace the pillbox with another critical system without touching `core/` and `enforcement/`:

```mermaid
flowchart TD
    Step1["1. ASM models<br/>(resources/models/)"] --> Step2["2. enforcement.json<br/>(use_cases/&lt;name&gt;/)"]
    Step2 --> Step3["3. ModelBinding<br/>(use_cases/&lt;name&gt;/binding.py)"]
    Step3 --> Step4["4. mcp_server.py and config.py"]
    Step4 --> Step5["5. USE_CASE=&lt;name&gt;<br/>(.env)"]
```

### Step 1: Add the Formal ASM Models
Put the models in `resources/models/` (the libraries in `resources/libraries/`). You need a model for the managed system, one for the enforcer and one for the preview coordinator, plus any supporting models. They must import the library with `import StandardLibrary`. If two models share domain data, put it in an imported module (like `knowledge.asm` for the pillbox). Avoid names already present in AsmetaS-web-service: `pillbox.asm` was renamed `pillboxDevice.asm` for this reason.

### Step 2: Write `enforcement.json`
The `asmeta` section lists the folders and files to upload (paths relative to the file); the rest contains the trusted parameters of the domain:

```json
{
  "asmeta": {
    "models_path": "../../resources/models",
    "libraries_path": "../../resources/libraries",
    "models": ["scheduler.asm", "PreviewCoordinator.asm", "pillboxDevice.asm", "configurationMgr.asm", "knowledge.asm"],
    "libraries": ["StandardLibrary.asm"]
  },
  "system_time": 350,
  "compartments": ["compartment1", "compartment2"],
  "windows": { "compartment1": [[0, 1439]], "compartment2": [[960, 1080], [0, 1439]] },
  "preview_min_gap": { "compartment1": { "compartment1": 360, "compartment2": 360 },
                       "compartment2": { "compartment1": 360, "compartment2": 120 } }
}
```

### Step 3: Implement the `ModelBinding`
`use_cases/<name>/binding.py` implements the `ModelBinding` protocol of `enforcement/contracts.py`: it **translates** application data to and from the ASM I/O, without deciding on safety. It exposes the model names (`device_model`, `enforcer_model`, `coordinator_model`, `setup_models`) and the methods to:
* validate the plan (`validate_plan`), read the version and the state summary (`version`, `summary`);
* **describe the domain to the Planner** (`plan_description`, `reason_glossary`), see below;
* build the inputs of the enforcer, the command and the preview (`enforcer_inputs`, `command_inputs`, `action_inputs`, `preview_inputs`);
* read the outputs (`enforcer_output`, `preview_output`) and recognize the commit outcome (`commit_applied`, `commit_rejected`, `same_target`).

No model name, medication, interval or compartment belongs to the core: everything related to the domain lives in the binding, in `enforcement.json` and in the ASMs.

#### What the binding tells the Planner
The Planner discovers the system only from the MCP tools. The framework has no prompt for the domain: it composes the descriptions from the pieces the binding provides, and the protocol makes them **mandatory**, so whoever creates a use case knows what to write.

| Binding method | What it returns | Where it reaches the Planner |
| :--- | :--- | :--- |
| `plan_description()` | The allowed actions (`kind` and `parameters`), the units of measurement and the meaning of `goals`, with an example. | It is added to the description of the `submit_plan` tool. The common plan fields (`request_id`, `expected_version`, `actions`) are already described by the framework. |
| `reason_glossary()` | A code → explanation dictionary, for every reason the enforcer can return. The entry can also say what to do next (e.g. read the state again). | The gateway adds to the result of every decision the `reason_explanation` field, taken from the entry of the returned reason. If the code is not in the glossary, the field is missing. |
| `summary(state)` | The state summary: version, and the information the Planner must know (names, times, latest commands). | It is the result of `get_system_state`. |

`summary` is the right place for the **domain mappings** the Planner must know (for the pillbox: which medication is in which compartment, field `medication`). Read them from the ASM state, so they are not duplicated and do not drift from the model.

### Step 4: `mcp_server.py` and `config.py`

```python
# use_cases/<name>/mcp_server.py
from pathlib import Path
import sys
sys.path.insert(0, str(Path(__file__).resolve().parents[2]))

from enforcement.bootstrap import run_mcp_server
from use_cases.<name>.binding import MyBinding

if __name__ == "__main__":
    raise SystemExit(run_mcp_server(MyBinding, Path(__file__).with_name("enforcement.json")))
```

```python
# use_cases/<name>/config.py
from pathlib import Path
import sys
from core.config import UseCaseConfig

USE_CASE_DIR = Path(__file__).resolve().parent

USE_CASE = UseCaseConfig(
    mcp_server_command=[sys.executable, str(USE_CASE_DIR / "mcp_server.py")],
    max_steps_per_turn=6,
    # domain instructions for the Planner, in a Markdown file next to config.py
    planner_hints=(USE_CASE_DIR / "planner_hints.md").read_text(encoding="utf-8"),
)
```

#### What goes in the prompt and what does not
A long prompt is a sign that the domain has not been described where it originates. Before writing in `planner_hints`, check whether the information has a better place:

| Information | Where it goes |
| :--- | :--- |
| Shape of `submit_plan`, allowed actions, parameters, units, meaning of `goals` | `plan_description()` of the binding |
| Meaning of the enforcer's reasons and what to do after each one | `reason_glossary()` of the binding |
| Mappings between the user's names and the system's identifiers (e.g. medication → compartment) | `summary()` of the binding, read from the ASM state |
| Behavior rules valid for every domain (read the state before acting, do not invent limits, explain reasons using only `reason_explanation`) | already in the base prompt, `core/planner_prompt.md` |
| Numeric parameters of the domain (windows, minimum gaps) | `enforcement.json` and ASMs: the Planner does not know them and **must not** invent them |
| Everything else: what the system represents, how to talk to the user, format conversions | `planner_hints` |

For the pillbox `planner_hints` comes down to four points: what the system represents, how to talk to the user (medications and HH:MM times), the conversion of minutes and the rule of copying times from `schedule_hhmm`.

**Language:** the prompt, the tool descriptions, `planner_hints`, `plan_description()` and the glossary are written in **English**. The base prompt tells the Planner to answer in the user's language.

### Step 5: Select the Use Case in `.env`

```env
USE_CASE=<name>
```

The `FormalGateNode` and the `PlannerNode` adapt **automatically**: the Planner receives the tools discovered on the server through function calling (the description of `submit_plan` contains `plan_description()`), and the `planner_hints` of `UseCaseConfig` are appended to the base prompt. If `USE_CASE` is missing or the use case is incomplete, startup stops and lists the available use cases.

### Trying the use case without the LLM

```bash
python use_cases/pillbox/run_scenario.py deploy      # uploads the models (service must be free)
python use_cases/pillbox/run_scenario.py run use_cases/pillbox/scenarios/M1.json
```

See also [Examples](Examples).
