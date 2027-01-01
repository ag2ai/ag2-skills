# Knowledge & memory — details (AG2 1.3)

## Full wiring

```python
from ag2 import Agent
from ag2.aggregate import AggregateTrigger, ConversationSummaryAggregate, WorkingMemoryAggregate
from ag2.assembly import AssemblerMiddleware
from ag2.compact import CompactTrigger, SummarizeCompact
from ag2.config import OpenAIResponsesConfig
from ag2.knowledge import KnowledgePlugin, SqliteKnowledgeStore
from ag2.middleware import HaltCheckMiddleware, Middleware
from ag2.policies import (
    AlertPolicy, ConversationPolicy, EpisodicMemoryPolicy,
    SlidingWindowPolicy, WorkingMemoryPolicy,
)

main = OpenAIResponsesConfig(model="gpt-4.1")
cheap = OpenAIResponsesConfig(model="gpt-4.1-mini")

agent = Agent(
    "assistant",
    config=main,
    plugins=[KnowledgePlugin(
        SqliteKnowledgeStore("./state.db"),
        compact=SummarizeCompact(target=40, config=cheap),
        compact_trigger=CompactTrigger(max_events=120),
        aggregate=ConversationSummaryAggregate(config=cheap),
        aggregate_trigger=AggregateTrigger(every_n_turns=10, on_end=True),
    )],
    middleware=[
        Middleware(AssemblerMiddleware, policies=[
            WorkingMemoryPolicy(),
            EpisodicMemoryPolicy(max_episodes=3),
            AlertPolicy(),                       # one instance per Agent (dedup state)
            SlidingWindowPolicy(max_events=80),
        ]),
        Middleware(HaltCheckMiddleware),         # right after the assembler when using AlertPolicy
    ],
)
```

Pass middleware **classes** (or `Middleware(Cls, **kwargs)`), never instances. Plugin-contributed middleware (aggregation/compaction) follows your explicit `middleware=` list.

## Aggregation (`ag2.aggregate`)

`AggregateStrategy.aggregate(events, ctx, store) -> None`.

| Strategy | Writes | Read by |
|---|---|---|
| `WorkingMemoryAggregate(config, *, prompt=...)` | `/memory/working.md` (overwritten each fire) | `WorkingMemoryPolicy` |
| `ConversationSummaryAggregate(config)` | `/memory/conversations/{ts}_{stream_id}.md` | `EpisodicMemoryPolicy` |

- `prompt=` overrides the merge template; placeholders `{existing}` and `{events}`. The default keeps *topical facts*; override it to track e.g. tactics.
- `AggregateTrigger(every_n_turns=0, every_n_events=0, on_end=False)` — all off by default; each fire is one LLM call.
- Path constants: `WORKING_MEMORY_PATH`, `CONVERSATIONS_PREFIX`, `LOG_PREFIX` in `ag2.knowledge`.

## Compaction (`ag2.compact`)

`CompactStrategy.compact(events, ctx, store) -> list[BaseEvent]` replaces stream history.

| Strategy | Behaviour |
|---|---|
| `TailWindowCompact(target)` | Keep last ~`target` events (zero LLM calls) |
| `SummarizeCompact(target, config)` | Summarise dropped events into a `CompactionSummary` (from `ag2.compact`) at the head; `strategy.last_usage` has token usage |

Both persist dropped events to `/log/{stream_id}.dropped-N.jsonl`. `CompactTrigger(max_events=0, max_tokens=0, chars_per_token=4)` fires when any threshold is crossed. Boundaries snap to whole turns (a tool call is never split from its result), so retained count can be slightly below `target`. `ConversationPolicy` lets `CompactionSummary` through.

Assembly policies change only the LLM's *view*; compaction changes the *stream*. `HistoryLimiter`/`TokenLimiter` middleware also trim the view — pick one mechanism.

## Custom policy

```python
class RunbookPolicy:
    name = "runbook"
    def __init__(self, text: str) -> None:
        self._text = text
    async def apply(self, prompts, events, context):
        return prompts + [f"## Runbook\n{self._text}"], events
```

Policies must be side-effect free (no stream events). Memory policies find the store via `context.dependencies.get(KnowledgeStore)` and are no-ops without one. `Plugin.add_policy(...)` also contributes policies; they join the first registered `AssemblerMiddleware`.

## Store change notifications

`await store.on_change(path, callback)` returns a subscription. In 1.3.4, closing it (`await subscription.close()`) prevents the polling watchers used by `SqliteKnowledgeStore` and `RedisKnowledgeStore` from starting new callbacks, including callbacks already queued in the current polling batch.

## Lifecycle events (`ag2.events`)

`AggregationStarted` → `AggregationCompleted(strategy, usage)` | `AggregationFailed`; `CompactionStarted` → `CompactionCompleted(strategy, events_before, events_after, usage)` | `CompactionFailed`; `EventLogFailed` if the `/log/` dump raised (the reply still returns); `HaltEvent` when `AlertPolicy` sees a FATAL alert. Subscribe: `stream.where(CompactionCompleted).subscribe(cb)` with `agent.ask(..., stream=stream)`.

## EventLogWriter and JSON history

`MemoryStorage.get_history()` returns a shallow list copy. Adding or removing entries in the returned list does not change stored history.

For a turn collected in a plain `MemoryStream()`:

```python
from ag2.knowledge import EventLogWriter

writer = EventLogWriter(store)
await writer.persist(stream.id, list(await stream.history.get_events()))
records = await writer.load(stream.id)  # list[UnknownEvent], including known event types
```

`KnowledgePlugin` persists the log after each `ask()` unless `write_event_log=False`. For manual archival of JSON Redis history, read `await stream.history.storage.get_history(stream.id)` directly: the decoded history view may omit fields that should be archived. `UnknownEvent` retains the original `type_name` and raw `data`. Choose concrete classes from your application's schema and call `ConcreteEvent.from_dict(record.data, field_decoders=...)` when nested fields need explicit decoding. `Agent.resume()` requires a typed trajectory and rejects a raw prefix or trigger before replacing target history.

With default JSON Redis storage, pass that application decoder as `decode_history=` to `RedisStream`, `MemoryStream(storage=RedisStorage(...))`, or the ACP/MCP `SessionConfig`. `Agent.ask()` and `Agent.resume()` require it. Returning `None` keeps a record raw and out of model replay; decode source `UsageEvent`s to preserve historical token totals. Remote JSON Pub/Sub still delivers `UnknownEvent` even when history is decoded; subscribe to that type and decode explicitly if needed. See the [tagged text-only Redis decoder example](https://github.com/ag2ai/ag2/blob/v1.4.4/website/docs/user-guide/advanced/stream.mdx#basic-usage).

For Anthropic tool continuations, preserve the original request, completed assistant response (including signed thinking blocks), client-tool handoff if present, and tool results. Resume from the `ToolResultsEvent` batch, not a drained-input marker; A2A/AG-UI transcripts do not carry the full replay state. AG2 1.4.1 can read older Anthropic records, but older AG2 versions cannot replay new Anthropic response records, even for text-only turns. Upgrade readers before writers sharing the same log. The text-only Redis decoder does not handle `AnthropicModelResponse`. See the [tagged replay tests](https://github.com/ag2ai/ag2/blob/v1.4.1/test/config/anthropic/test_thinking_replay.py#L104-L125) for explicit `replay_blocks` and legacy-record decoding, and [Anthropic replay](https://github.com/ag2ai/ag2/blob/v1.4.4/website/docs/user-guide/model_configuration.mdx#resuming-anthropic-tool-rounds) for the continuation contract.

For Bedrock reasoning tool rounds, preserve the original prompt, history and complete assistant blocks (including `reasoningContent`) in order. Editing a signed round can prevent continuation. For mixed local and client tools, keep the local results already recorded by AG2; supply only the outstanding client results. See the [Bedrock replay tests](https://github.com/ag2ai/ag2/blob/v1.4.2/test/config/bedrock/test_reasoning_replay.py).

## Pitfalls

- **Reduction before injection** — reducers can't budget for injected context. Validate with `AssemblerMiddleware.validate_order(policies)`.
- **`AlertPolicy` without `HaltCheckMiddleware`** — FATAL alerts are injected but the model call isn't stopped.
- **`DiskKnowledgeStore` without watchdog** — `ImportError` at construction; install `watchdog>=4.0,<7` or use `SqliteKnowledgeStore`.
- **Root vs in-store path** — `DiskKnowledgeStore("./memory")` puts working memory at `./memory/memory/working.md`; name the root `./agent-state`.
- **`on_end` fires per `ask()` call** — every `reply.ask(...)` in a multi-turn chain is its own execution scope, so `ConversationSummaryAggregate(on_end=True)` writes one summary file per call. Use `every_n_turns=N` or aggregate once at session end if that's too many.
- **`read_range` uses byte offsets**, not characters.
- **Workers don't inherit the parent's knowledge tool** — give a delegated worker its own `KnowledgePlugin` (a per-request `ask(dependencies={KnowledgeStore: s})` does reach workers).
- **Approval** — `approval_required()` middleware gates the `knowledge` tool, not automatic bootstrap/aggregation/compaction/log writes.
