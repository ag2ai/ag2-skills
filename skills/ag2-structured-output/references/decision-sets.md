# Several decisions in one request

Use `OpenAIDecisionsConfig`, `GeminiDecisionsConfig` or `TypeSafeConfig` and a flat dataclass, `TypedDict`, or Pydantic model. Each required field is an independent question; the provider receives all the questions and the shared input in one request. A scalar schema still asks one question.

```python
from dataclasses import dataclass
from enum import Enum
from typing import Annotated

from ag2 import Agent
from ag2.config import OpenAIDecisionsConfig
from ag2.response import Question

class Team(str, Enum):
    BILLING = "billing"
    SUPPORT = "support"

@dataclass
class Triage:
    spam: Annotated[bool, Question("Is this spam?")]
    team: Annotated[Team, Question("Which team should handle it?")]

agent = Agent("triage", prompt="Triage support tickets.",
              config=OpenAIDecisionsConfig(), response_schema=Triage)
reply = await agent.ask("I was charged twice.")
triage = await reply.content()                        # Triage instance
confidence = reply.response.metadata["team"]["confidence"]
```

- Use `bool`, a string `Enum`, a consecutive zero-based `IntEnum`, or a float constrained to `0..1`. Nested, optional, defaulted and questionless fields fail locally.
- Question text comes from `Question`, then `Field(description=...)`, then the enum docstring. Put shared context in the agent prompt; don't attach a question to the whole class.
- Use per-field `Question(options=...)` or enum member docstrings instead of config-level `descriptions=` / `criteria=`. TypeSafe requires descriptions for every level of an `IntEnum` rubric. Aliases affect validation, not question names or metadata keys.
- Use one enum field for mutually exclusive choices and separate `ask()` calls for dependent questions. A refusal from OpenAI fails the whole reply; OpenAI supports at most 400 questions per request.

Gemini variant: install `ag2[gemini]`, import `GeminiDecisionsConfig` from `ag2.config` and swap it into the recipe. It defaults to `gemini-decision-1` on the Gemini Developer API (`v1beta`, not Vertex AI). For this schema, `reply.response.metadata["spam"]["noul"]` is the yes probability; `boolean_threshold` (default `0.5`) controls the typed bool. Gemini Decisions has no tools, streaming or file uploads; use `GeminiConfig` to upload files. Question keys must be 1–64 ASCII letters, digits, `_` or `-`; choices and scores take 2–255 options, and each choice value is 1–128 characters with no surrounding whitespace. See [Gemini Decisions Configuration](https://github.com/ag2ai/ag2/blob/v1.4.0/website/docs/user-guide/model_configuration.mdx#gemini-decisions-configuration).

See the [tagged Decision Models guide](https://github.com/ag2ai/ag2/blob/v1.4.0/website/docs/user-guide/decision_models.mdx#several-questions-at-once) for provider setup and limits.
