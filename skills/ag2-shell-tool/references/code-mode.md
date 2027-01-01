# Code Mode: call host tools from Python

Install `pip install "ag2==1.4.5" "ag2-extension[monty]"`. Use `CodeModeTool` when the model should see the result of a calculation, not every intermediate record. For calculations without callbacks, use `SandboxCodeTool` instead.

This offline example uses `TestConfig` to supply the program. Run it inside an async function. The assertion checks what reaches the next model request.

```python
import json
from ag2 import Agent, DataInput, tool
from ag2.events import ToolCallEvent, ToolResultEvent, ToolResultsEvent
from ag2.testing import TestConfig, TrackingConfig
from ag2.tools import CodeModeTool
from ag2_extension.monty import MontyEnvironment

@tool(output_schema={"type": "array", "items": {"type": "integer"}})
def temperatures(city: str) -> DataInput:
    return DataInput([18, 22, 19] if city == "Oslo" else [])

program = 'samples = await tools.temperatures(city="Oslo")\nmax(samples) if samples else "No data"'
call = ToolCallEvent("code_mode", arguments=json.dumps({"code": program}))
config = TrackingConfig(TestConfig(call, "22 degrees"))
async with MontyEnvironment(scope="call") as env:
    mode = CodeModeTool(env, tools=[temperatures])
    agent = Agent("weather", config=config, tools=[mode])
    await agent.ask("What was the highest temperature in Oslo?")

assert config.calls[1].messages[-1] == ToolResultsEvent([ToolResultEvent.from_call(call, "22")])
```

- To let the model write the program, replace `config` with a provider config and remove the test assertion. Register callbacks on `CodeModeTool`; add the same function to `Agent.tools` only if the model should also call it directly.
- Inside Python use `await tools.name(keyword=value)` even for sync functions. Return one text or JSON-compatible data part. Each program gets a fresh session; keep dependent steps together.
- AG2 applies dependency injection, middleware and approvals to host calls. Observers can correlate nested calls by `outer_call_id`. Treat program output as model-visible: it can include any data the callbacks return. Expose only necessary tools.
- `timeout=` covers the program and callbacks. Cancellation stops further dispatch but does not undo side effects. A nested `ToolResult(final=True)` ends the program and supplies the agent reply.

[Tagged Code Mode guide](https://github.com/ag2ai/ag2/blob/v1.4.5/website/docs/user-guide/tools/code_execution.mdx#call-host-functions-from-python)
