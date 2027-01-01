---
name: ag2-shell-tool
description: Give an AG2 `Agent` the ability to run shell commands or code. Covers `SandboxShellTool` (client-side, any provider) with local, Docker, Daytona, Tenki, `E2BEnvironment` and `BoxdEnvironment` backends; command filtering and restricted mode (`allowed`, `blocked`, `ignore`, `readonly`); `AnthropicBashTool` (Anthropic's `bash_20250124`, executed locally by AG2); the provider-hosted `ShellTool` (OpenAI Responses only, needs `ContainerAutoEnvironment` / `ContainerReferenceEnvironment` + `NetworkPolicy`); and `SandboxCodeTool` (`run_code`) with `MontyEnvironment` for local Python without a shell. Use `CodeModeTool` (Code Mode) to call selected AG2 tools inside one Python program. Use when the agent should execute commands, build/test code, or operate on a workspace. For provider-run code execution (`CodeExecutionTool`) and other built-in tools see `ag2-use-builtin-tools`; to gate commands behind human approval see `ag2-hitl`.
license: Apache-2.0
metadata:
  ag2_version: "1.4.5"
---

# Shell tools

## When to use — pick one deliberately

| Need | Use |
|---|---|
| Shell on **any** provider, you own where it runs | `SandboxShellTool` (default choice) |
| Claude using the bash tool it was trained on, executed on your side | `AnthropicBashTool` (Anthropic only) |
| Throwaway container hosted by OpenAI, no local access | `ShellTool(environment=ContainerAutoEnvironment())` (OpenAI Responses, gpt-5.2+) |
| A `run_code(code, language)` tool instead of raw shell | `SandboxCodeTool(env)` |
| Chain host tools and filter their results in Python | [`CodeModeTool(env, tools=[...])`](references/code-mode.md) |

`SandboxShellTool`, `AnthropicBashTool` and `SandboxCodeTool` take an AG2 sandbox backend; `ShellTool` uses OpenAI's own container.

## Recipe — `SandboxShellTool`

```python
from ag2 import Agent
from ag2.config import OpenAIResponsesConfig
from ag2.tools import SandboxShellTool

agent = Agent(
    "coder",
    "You write and run Python code.",
    config=OpenAIResponsesConfig(model="gpt-4.1-mini"),   # any provider works
    tools=[SandboxShellTool()],
)
reply = await agent.ask("Write a hello world script with python3 and run it.")
print(await reply.content())
```

No argument → `LocalEnvironment()`: a temp dir (prefix `ag2_sandbox_`) deleted at exit. `LocalEnvironment("/path")` uses (and creates) that dir and keeps it. `tool.workdir` gives the resolved dir. Files persist across `ask()` / `reply.ask()` turns.

## Lock it down

```python
from ag2.tools import LocalEnvironment, SandboxShellTool

sh = SandboxShellTool(
    LocalEnvironment("/srv/project", timeout=30, max_output=50_000, env_vars={"CI": "1"}),
    allowed=["ls", "cat", "grep", "diff"],                 # prefix match, word by word
    ignore=["**/.env", "*.key", "secrets/**"],              # refuse matching paths
)
ro = SandboxShellTool(LocalEnvironment("/srv/project"), readonly=True)
```

**Restricted mode (1.3):** setting *any* of `allowed`, `blocked`, `ignore`, `readonly` splits the command into argv once and runs it **without a shell**. Pipes/redirects/chaining (`|`, `>`, `;`, `&&`, …) are rejected with a clear error; globs (`*.py`), `$VARS`, `~`, `$(...)` are passed literally; `echo`/`pwd` are the PATH binaries. With no filter set, commands run through `sh -c` with full syntax.

- `readonly=True` allows only `cat head tail ls grep egrep fgrep wc du df diff stat which pwd echo printenv cut` — **no `git`, `find`, `file`** (they can write/exec). Need `git log`? Pass your own `allowed=[...]` (it replaces the read-only set).
- `blocked=["rm"]` matches the program by basename (`/bin/rm` caught) — but can't stop `sh -c`, `env`, `xargs`. Not a security boundary; use `allowed` or a container backend.

## Python without a shell

Install `pip install "ag2==1.4.5" "ag2-extension[monty]"`. Import `MontyEnvironment` and `MontyMount` from `ag2_extension.monty`. The bundled 1.4.4 implementation lacks Code Mode callbacks. Monty runs a subset of Python in local workers, without host packages or file access by default.

```python
from ag2 import Agent
from ag2.tools import SandboxCodeTool
from ag2_extension.monty import MontyEnvironment

async with MontyEnvironment() as env:
    agent = Agent("analyst", config=config, tools=[SandboxCodeTool(env)])
    reply = await agent.ask("Use Python to sum the squares of integers from 1 through 100.")
```

Print results or end with an expression. Calls start fresh by default. For `SandboxCodeTool`, `MontyEnvironment(scope="turn")` shares Python variables and functions within one `ask()` only. Code Mode requires `scope="call"`. Use `MontyMount` for explicit directory access. See the [interpreter defaults](references/shell_reference.md#custom-backends).

## Isolated backends

```python
from ag2_extension.docker import DockerEnvironment     # pip install "ag2-extension[docker]" + Docker daemon
from ag2.tools import SandboxCodeTool, SandboxShellTool

async with DockerEnvironment(image="python:3.12-slim", network_mode="none") as env:
    agent = Agent("dev", config=config, tools=[SandboxShellTool(env), SandboxCodeTool(env)])
    await agent.ask("Write hello.txt with the shell, then read it with Python.")
# container removed here; shell and run_code shared one container (workdir /workspace)
```

Swap Docker for a managed backend (`DaytonaEnvironment`, `TenkiEnvironment`, `E2BEnvironment`, or `BoxdEnvironment`) using the [backend matrix](references/shell_reference.md#backends) for imports, SDK installs and credentials. Use the same `async with` scope to share the sandbox between tools and clean it up. For Tenki's default image, pass `env.code_environment()` to `SandboxCodeTool` because it ships `python3`, not `python`.

## `AnthropicBashTool` and `ShellTool`

```python
from ag2.config import AnthropicConfig, OpenAIResponsesConfig
from ag2.tools import AnthropicBashTool, ContainerAutoEnvironment, NetworkPolicy, ShellTool

claude = Agent("ops", config=AnthropicConfig(model="claude-haiku-4-5"),
               tools=[AnthropicBashTool(LocalEnvironment("/srv/project"))])  # same allowed/blocked/ignore/readonly kwargs

hosted = Agent("ops", config=OpenAIResponsesConfig(model="gpt-5.2"),
               tools=[ShellTool(environment=ContainerAutoEnvironment(
                   network_policy=NetworkPolicy(allowed_domains=["pypi.org"])))])
```

Parameter tables, filter order, backend matrix, custom backends (`SandboxFactory`, `WorkdirAware`): `references/shell_reference.md`.

## Common pitfalls

- **`ShellTool()` without `environment=` raises `ClientExecutedShellUnsupportedError`** — pass `ContainerAutoEnvironment()` (or use `SandboxShellTool`). Hosted shell needs **gpt-5.2 or later**; older models return 400 "Tool 'shell' is not supported".
- **Wrong provider raises `UnsupportedToolError`** — `ShellTool` is OpenAI-only; `AnthropicBashTool` is Anthropic-only. `SandboxShellTool` works everywhere.
- **Restricted mode surprises the model** — it still writes `ls *.py | wc -l` and may conclude "0 files". `SandboxShellTool`'s auto-description says "runs without a shell"; `AnthropicBashTool`'s fixed definition cannot, so say it in the agent prompt ("commands run without a shell: no pipes, redirects or globs").
- **No filters on `LocalEnvironment` = arbitrary commands on your machine** (60 s timeout). Use `allowed`/`readonly` to narrow the command set, and an isolated backend for untrusted code.
- **`ignore` is a filter, not isolation.** AG2 1.3.4 also checks directory reads by `grep`/`diff` locally and refuses those commands on remote backends when `ignore` is set. Keep interpreters and runners off the allowlist when relying on path filters. For untrusted code, use an isolated backend with no secrets mounted or injected. See [filter details](references/shell_reference.md#filter-order-per-call).
- **Shared hard-coded dirs race** across parallel agents — use `tempfile.mkdtemp()`.
- **Human approval before each command** — `SandboxShellTool(env, middleware=[approval_required()])` (`from ag2.middleware import approval_required`) plus an agent `hitl_hook`; see `ag2-hitl`.
