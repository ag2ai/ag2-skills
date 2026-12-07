# Recover a distributed network participant

Use this after a process restart, when the hub still has the identity and task state. Keep the original passport securely (including its auth claim) outside the process. `get_agent` and the remote `AgentClient.passport` omit the claim.

```python
from ag2.network import HubClient, WsLink

# `url` is the hub's WebSocket URL; `agent` is the rebuilt local AG2 Agent.
hc = HubClient(WsLink(url))
await hc.open()
bob = await hc.attach(agent, name="bob", passport=saved_passport)
await bob.resume_pending_turns()
```

Over the wire, `attach` rebinds the identity and defaults to `since_envelope_id=""`, which replays unacknowledged deliveries using each channel's saved cursor. Pass `None` only to skip replay. A non-empty ID applies to **all** channels, so the latest ACK from just one channel is not a safe cutoff. `resume_pending_turns()` re-fires turns the protocol still expects. Close `hc` when done. For auth configuration see `ag2-network-governance`.

## Checkpoint a task before a restart

Use `HubBackedCheckpointStore(hc)` over the wire or `HubBackedCheckpointStore(hub)` in process. To survive a hub restart as well, use a persistent knowledge store such as `DiskKnowledgeStore` on the hub.

```python
from ag2.network import HubBackedCheckpointStore
from ag2.task import Task, TaskSpec

async with Task(
    owner_id=bob.agent_id,
    spec=TaskSpec(title="Process a batch"),
    checkpoint_store=HubBackedCheckpointStore(hc),
) as task:
    saved_task_id = task.task_id  # persist this ID outside this process
    await task.checkpoint({"next_step": 4})
```

After attaching as the same owner, construct the new task with the same store and `resume_from=saved_task_id`:

```python
async with Task(
    owner_id=bob.agent_id,
    spec=TaskSpec(title="Process a batch"),
    checkpoint_store=HubBackedCheckpointStore(hc),
    resume_from=saved_task_id,
) as task:
    next_step = (task.resumed_state or {}).get("next_step", 0)
```

A resumed task has a new ID: persist it to recover from its future checkpoints. Over the wire, reads of hub-observed tasks require the task owner. For an unobserved task written over the wire, a reader must reattach as one of the identities bound to the first writing connection. A checkpoint created in process for an unobserved task has no such writer record; do not rely on owner-only access for it.

Upstream: `website/docs/user-guide/network/distributed.mdx`.
