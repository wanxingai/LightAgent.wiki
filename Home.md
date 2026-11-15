# LightAgent Wiki

LightAgent is a lightweight Python agent framework for building tool-using agents, memory-enabled agents, MCP-connected agents, Skills-first workflows, deterministic LightFlow workflows, and simple multi-agent collaboration.

The versioned guide below documents [LightAgent v1.0.0](https://github.com/wanxingai/LightAgent/releases/tag/v1.0.0), not later changes on `main`. Existing English topic pages remain available as companion references.

## v1.0.0 中文使用指南

第一次使用从「安装与第一个 Agent」开始。准备上线时，先读「安全、观测与评测」和「部署、升级与验收」。

| 目标 | 指南 | 示例 |
| --- | --- | --- |
| 安装并接入模型，处理结果、流式输出与错误 | [安装与第一个 Agent](V1-Getting-Started) | 基础对话、结构化结果、异步与 ToT |
| 扩展工具、MCP、Skills 和连接器 | [工具和集成](V1-Tools-and-Integrations) | 本地 Python 工具、MCP 配置、Skills、浏览器与对象存储 |
| 保存会话、用户偏好与可引用文档 | [记忆、会话与 RAG](V1-Memory-and-Knowledge) | SharedMemoryPool、Session 回放、SQLite 文档检索 |
| 编排固定流程、角色交接或动态任务图 | [工作流与多 Agent](V1-Workflows) | LightFlow 审批恢复、LightSwarm、离线 LightDAG |
| 用 Codex 或宿主后端执行工作区任务 | [执行后端与 Codex](V1-Agent-Backends) | 已登录 Codex CLI 调用、会话恢复、Worker 适配 |
| 持久运行长任务，处理重启、取消与未知结果 | [持久执行、Jobs 与 Subagents](V1-Durable-Runtime) | 离线任务冷重连、预算、审批交互、历史备份 |
| 构建权限边界，审计和评估运行 | [安全、观测与评测](V1-Safety-and-Evaluation) | 失败即拒绝的 Hook、Trace 汇总、离线回归、Provider 验签 |
| 安装可选依赖、升级历史、验证部署 | [部署、升级与验收](V1-Operations-and-Migration) | 环境矩阵、wheel 检查、LightResearch 迁移与回退 |

## Why LightAgent

- Small Python-native core for agent applications.
- OpenAI-compatible chat completion API support.
- Direct Python function tools with OpenAI-style function schemas.
- Runtime tools, built-in tools, and dynamic tool loading.
- External memory through a small `store()` and `retrieve()` protocol.
- Optional MCP integration over stdio, SSE, and Streamable HTTP.
- Skills based on `SKILL.md` files for reusable task instructions.
- LightFlow for deterministic DAG-style multi-step workflows.
- LightSwarm for simple multi-agent routing.
- Optional structured run results, stream events, and trace events.
- Dynamic verified workflows with LightDAG, durable tasks with ExecutionService, and an optional Codex CLI agent backend.

## Start Here

| Goal | Page |
| --- | --- |
| Install and run the first agent | [Quick Start](Quick-Start) |
| Understand the core runtime | [Core Concepts](Core-Concepts) |
| Add Python tools | [Tools](Tools) |
| Add memory safely | [Memory](Memory) |
| Connect MCP tools | [MCP](MCP) |
| Use reusable Skills | [Skills](Skills) |
| Build deterministic multi-step workflows | [LightFlow](LightFlow) |
| Build multi-agent workflows | [Multi-Agent](Multi-Agent) |
| Use Tree of Thought planning | [Tree of Thought](Tree-of-Thought) |
| Enable self-learning behavior | [Self-Learning](Self-Learning) |
| Generate tool code | [Tool Generator](Tool-Generator) |
| Use browser automation | [browser-use Integration](browser-use-Integration) |
| Debug runs and traces | [Tracing and Debugging](Tracing-and-Debugging) |
| Connect Langfuse | [Langfuse Observability](Langfuse-Observability) |
| Configure providers and local models | [Model Providers](Model-Providers) |
| Check API parameters and return types | [API Reference](API-Reference) |
| Find runnable examples | [Examples Cookbook](Examples-Cookbook) |
| Upgrade between versions | [Migration Guide](Migration-Guide) |
| Understand current constraints | [Known Limitations](Known-Limitations) |
| Run tests and CI checks | [Testing and CI](Testing-and-CI) |
| Deploy an app | [Deployment Guide](Deployment-Guide) |
| Review production safety guidance | [Security](Security) |
| Check common answers | [FAQ](FAQ) |
| Track planned work | [Roadmap](Roadmap) |

## Repository Links

- Repository: https://github.com/wanxingai/LightAgent
- Releases: https://github.com/wanxingai/LightAgent/releases
- Issues: https://github.com/wanxingai/LightAgent/issues
- Pull requests: https://github.com/wanxingai/LightAgent/pulls
- PyPI: https://pypi.org/project/lightagent/
- English README: https://github.com/wanxingai/LightAgent/blob/v1.0.0/README.md
- Chinese README: https://github.com/wanxingai/LightAgent/blob/v1.0.0/README.zh-CN.md

## Documentation Map

- Getting started: [Quick Start](Quick-Start), [Examples Cookbook](Examples-Cookbook), [FAQ](FAQ)
- Core APIs: [Core Concepts](Core-Concepts), [API Reference](API-Reference), [Migration Guide](Migration-Guide)
- Capabilities: [Tools](Tools), [Memory](Memory), [MCP](MCP), [Skills](Skills), [LightFlow](LightFlow), [Tree of Thought](Tree-of-Thought), [Multi-Agent](Multi-Agent)
- Operations: [Tracing and Debugging](Tracing-and-Debugging), [Langfuse Observability](Langfuse-Observability), [Testing and CI](Testing-and-CI), [Deployment Guide](Deployment-Guide), [Security](Security)
- Project process: [Roadmap](Roadmap), [Release Process](Release-Process), [Contributing](Contributing)
