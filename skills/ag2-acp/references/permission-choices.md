# Handling ACP permissions

With `permission_policy="ask"`, the hook receives an `ACPPermissionRequest` (`ToolApprovalRequest` subclass) with `options`, `kind`, `locations`, `raw_input` and the title in `content`. Show the labels and return the selected option ID in an `ApprovalChoiceMessage`:

```python
from ag2.acp.events import ACPPermissionRequest
from ag2.events import ApprovalChoiceMessage, HumanInputRequest, HumanMessage

def choose(event: HumanInputRequest) -> str | HumanMessage:
    if not isinstance(event, ACPPermissionRequest):
        return input(event.content)
    choices = {str(number): option for number, option in enumerate(event.options, 1)}
    for number, option in choices.items():
        print(f"{number}. {option.name} [{option.kind}]")
    choice = input(f"{event.content} (number, or Enter to deny): ").strip()
    option = choices.get(choice)
    return ApprovalChoiceMessage(option.option_id) if option is not None else "no"
```

Pass `hitl_hook=choose` to `Agent`. Plain `yes` selects only a one-time allow (denies if none); `always` requests remembered approval (falls back to a one-time allow). An option ID is a selection only in `ApprovalChoiceMessage`. `"auto"` / `"deny"` prefer their one-time option and fall back to their remembered option if necessary. For the browser wire format see `ag2-ag-ui`.
