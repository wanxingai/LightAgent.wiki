# 安装与第一个 Agent

**简体中文** | [English](V1-Getting-Started-en)

适用版本：[LightAgent v1.0.0](https://github.com/wanxingai/LightAgent/releases/tag/v1.0.0)。本页的默认 Agent 使用 OpenAI 兼容的 Chat Completions 服务。想用已登录的本机 Codex CLI，而不是配置模型 API，请跳到 [执行后端与 Codex](V1-Agent-Backends)。

## 1. 选择安装方式

如果只需要对话、Python 工具、Skills、工作流或本地 Trace，安装基础包即可。需要外部集成时再选择对应的 extra；想一次装齐可选 Python 依赖时使用 `all`。它们是**同一个 LightAgent 包**，不是不同版本。下面三种命令按需选择一种：

```bash
pip install lightagent
pip install 'lightagent[mcp,mem0]'
pip install 'lightagent[all]'
```

不指定版本时，pip 从配置的包索引解析；要固定 PyPI 的 v1.0.0，可用 `pip install 'lightagent==1.0.0'` 或 `pip install 'lightagent[all]==1.0.0'`。完整的 [基础与可选依赖对照表](V1-Operations-and-Migration#选择可选依赖) 说明每个 extra 装什么、还需要哪些配置。

建议用 Python 3.10–3.13 和独立虚拟环境。这四个版本是该发布的 CI 验证范围。以下命令固定到 GitHub 标签，不依赖 PyPI 上的当前版本：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install 'git+https://github.com/wanxingai/LightAgent.git@v1.0.0'
python -c 'from LightAgent import __version__; print(__version__)'
```

Windows PowerShell 激活虚拟环境用 `.venv\Scripts\Activate.ps1`。普通 Agent 不需要 Codex、Docker、LightResearch、MCP SDK 或数据库。可选依赖见 [部署与验收](V1-Operations-and-Migration)。

## 2. 用原生后端发起对话

设置 `LIGHTAGENT_MODEL`、`LIGHTAGENT_API_KEY` 和 `LIGHTAGENT_BASE_URL`，然后运行代码。API key 从环境变量或密钥管理器注入，不写进源代码。模型 ID 和 Base URL 以实际服务配置为准；Base URL 通常是 `/v1` 根路径，不是 `/chat/completions`。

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

`name` 是 Agent 标识，`instructions` 定义行为，`role` 可描述职责，便于 LightSwarm 路由。默认关闭 ToT 和自我学习。本例主动关闭 Skills 自动发现，使运行结果不受当前项目的 Skill 文件影响。OpenAI、DeepSeek、Qwen、OpenRouter、Atlas Cloud 或本地 vLLM/llama.cpp 的接法都要核对模型 ID、工具调用和流式实现；协议兼容不保证能力完全一致。使用 `provider="litellm"` 要安装对应 extra。见 [模型 Provider 参考](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/model_providers.md)。

## 3. 选择结果格式与并发方式

| 用法 | 返回与适用场景 |
| --- | --- |
| `agent.run(query)` | 兼容的字符串返回，最短路径。 |
| `agent.run(query, result_format="object", trace=True)` | `RunResult`，包含 `content`、`error`、`usage`、工具摘要、Trace 等；供应商不返回 usage 时不要假设为零。 |
| `agent.run(query, stream=True)` | 兼容流式迭代；按实际应用协议转发。 |
| `agent.run(query, stream=True, result_format="event")` | `StreamEvent` 迭代，按 `type`、`data` 分发。 |
| `await agent.arun(query)` | 在异步应用内调用；流式模式等待取得迭代器后用 `async for`。 |

接续上面的 `agent`：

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

原生模式通过 `max_retry` 控制重试，通过 `max_tool_iterations` 控制工具循环上限；不显式传后者时保留原有兼容行为。超时或策略拒绝时要检查结构化错误，不将业务失败当成成功。流式内容已经发给客户端后不能靠最终输出规则撤回；敏感场景请在业务层先缓冲和审查。详见 [错误处理](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/error_handling.md) 和 [安全、观测与评测](V1-Safety-and-Evaluation)。

## 4. 可选规划与自我学习

- `tree_of_thought=True` 增加规划和工具筛选环节。已有工具很多或任务需要分步时才启用，先测额外延迟与调用成本。可独立配置 `tot_model`、`tot_api_key`、`tot_base_url`。见 [Tree of Thought](Tree-of-Thought)。
- `self_learning=True` 结合记忆生成反思；内部反思并不是可直接注入的用户记忆。开启前配置隔离、审查、晋升和清理机制。见 [记忆与 RAG](V1-Memory-and-Knowledge)。
- 基础对话不会自动成为可重连长任务。固定流程选择 [LightFlow](V1-Workflows)，动态任务选择 LightDAG，跨进程恢复的普通任务选择 [ExecutionService](V1-Durable-Runtime)。
