# Installation and Your First Agent

[简体中文](V1-Getting-Started) | **English**

Applies to [LightAgent v1.0.0](https://github.com/wanxingai/LightAgent/releases/tag/v1.0.0). The default Agent in this guide uses an OpenAI-compatible Chat Completions service. To use an authenticated local Codex CLI instead of configuring a model API, see [Agent Backends and Codex](V1-Agent-Backends-en).

## 1. Choose how to install

The base package is enough for chat, Python tools, Skills, workflows, and local tracing. Select extras for the external integrations you need, or use `all` to install every optional Python dependency at once. These are **the same LightAgent package**, not different versions. Choose one of the following:

```bash
pip install lightagent
pip install 'lightagent[mcp,mem0]'
pip install 'lightagent[all]'
```

Without a version pin, pip resolves the package from your configured index. To pin PyPI v1.0.0, use `pip install 'lightagent==1.0.0'` or `pip install 'lightagent[all]==1.0.0'`. The [base and optional dependencies table](V1-Operations-and-Migration-en#choose-optional-dependencies) explains what each extra installs and what you still need to configure.

Use an isolated virtual environment with Python 3.10–3.13, the versions verified by this release's CI. These commands install the GitHub tag, regardless of which version is on PyPI:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install 'git+https://github.com/wanxingai/LightAgent.git@v1.0.0'
python -c 'from LightAgent import __version__; print(__version__)'
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`. An ordinary Agent does not require Codex, Docker, LightResearch, the MCP SDK, or a database. See [Deployment and Verification](V1-Operations-and-Migration-en) for optional dependencies.

## 2. Start a conversation with the native backend

Set `LIGHTAGENT_MODEL`, `LIGHTAGENT_API_KEY`, and `LIGHTAGENT_BASE_URL` before running this example. Inject the key from the environment or a secret manager rather than putting it in source. Use the model ID and base URL from your provider. The base URL is usually the `/v1` root, not `/chat/completions`.

```python
import os

from LightAgent import LightAgent

agent = LightAgent(
    name="docs-demo",
    instructions="你是一个用中文简洁回答的助手。",
    model=os.environ["LIGHTAGENT_MODEL"],
    api_key=os.environ["LIGHTAGENT_API_KEY"],
    base_url=os.environ["LIGHTAGENT_BASE_URL"],
    auto_discover_skills=False,
)

print(agent.run("用一句话介绍 LightAgent。"))

result = agent.run("给出三个项目验收要点。", result_format="object", trace=True)
if result.error:
    raise RuntimeError(result.error)
print(result.content)
print(result.usage, result.trace_id)
```

`name` identifies the Agent, `instructions` defines its behavior, and `role` can describe its responsibilities for LightSwarm routing. ToT and self-learning are disabled by default. This example disables automatic Skill discovery so the current project's files do not affect the run. For OpenAI, DeepSeek, Qwen, OpenRouter, Atlas Cloud, or local vLLM and llama.cpp, verify model IDs, function calling, and streaming against the provider: API compatibility does not imply identical behavior. `provider="litellm"` requires the corresponding extra. See [Model Provider Configuration](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/model_providers.md).

## 3. Choose a result format and execution style

| Call | What it returns and when to use it |
| --- | --- |
| `agent.run(query)` | The compatible string return, for the simplest call. |
| `agent.run(query, result_format="object", trace=True)` | A `RunResult` with `content`, `error`, `usage`, tool summaries, and a trace. Missing usage is not zero usage. |
| `agent.run(query, stream=True)` | The compatible streaming iterator. Forward chunks using the protocol your application expects. |
| `agent.run(query, stream=True, result_format="event")` | An iterator of `StreamEvent` objects; dispatch by `type` and `data`. |
| `await agent.arun(query)` | Use in async applications. In streaming mode, await the iterator, then consume it with `async for`. |

Continue with the `agent` created above:

```python
for event in agent.run("讲一个简短的技术比喻。", stream=True, result_format="event"):
    print(event.type, event.data)
```

```python
import asyncio

async def main():
    result = await agent.arun("你好", result_format="object")
    if result.error:
        raise RuntimeError(result.error)
    print(result.content)

asyncio.run(main())
```

For native execution, `max_retry` controls retries and `max_tool_iterations` caps the tool loop. Omitting the latter preserves the previous behavior. Check structured errors for timeouts and policy rejections rather than treating those as business success. A final output rule cannot retract content already streamed to a client; where review is required, buffer and inspect the response in your application. See [Error Handling](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/error_handling.md) and [Safety, Observability, and Evaluation](V1-Safety-and-Evaluation-en).

## 4. Optional planning and self-learning

- `tree_of_thought=True` adds planning and tool selection. Enable it when there are many tools or the work benefits from decomposition, and measure the added latency and call cost. You can configure `tot_model`, `tot_api_key`, and `tot_base_url` separately. See [Tree of Thought](Tree-of-Thought).
- `self_learning=True` uses memory to generate reflections. Internal reflections are not directly injectable user memories. Configure isolation, review, promotion, and cleanup before enabling it. See [Memory and RAG](V1-Memory-and-Knowledge-en).
- An ordinary conversation does not automatically become a reconnectable task. Use [LightFlow](V1-Workflows-en) for fixed workflows, LightDAG for dynamic workflows, and [ExecutionService](V1-Durable-Runtime-en) for ordinary tasks that must survive a process restart.
