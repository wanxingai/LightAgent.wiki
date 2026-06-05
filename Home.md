# LightAgent Wiki

LightAgent is a lightweight Python agent framework for building tool-using agents, memory-enabled agents, MCP-connected agents, Skills-first workflows, deterministic LightFlow workflows, and simple multi-agent collaboration.

This wiki documents the current `main` branch of [wanxingai/LightAgent](https://github.com/wanxingai/LightAgent). The latest published release may differ from `main`; check [GitHub Releases](https://github.com/wanxingai/LightAgent/releases) when pinning a production version.

## Why LightAgent

- Small Python-native core for agent applications.
- OpenAI-compatible chat completion API support.
- Direct Python function tools with OpenAI-style function schemas.
- Runtime tools, built-in tools, and dynamic tool loading.
- External memory through a small `store()` and `retrieve()` protocol.
- MCP integration over stdio and SSE.
- Skills based on `SKILL.md` files for reusable task instructions.
- LightFlow for deterministic DAG-style multi-step workflows.
- LightSwarm for simple multi-agent routing.
- Optional structured run results, stream events, and trace events.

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
- English README: https://github.com/wanxingai/LightAgent/blob/main/README.md
- Chinese README: https://github.com/wanxingai/LightAgent/blob/main/README.zh-CN.md

## Documentation Map

- Getting started: [Quick Start](Quick-Start), [Examples Cookbook](Examples-Cookbook), [FAQ](FAQ)
- Core APIs: [Core Concepts](Core-Concepts), [API Reference](API-Reference), [Migration Guide](Migration-Guide)
- Capabilities: [Tools](Tools), [Memory](Memory), [MCP](MCP), [Skills](Skills), [LightFlow](LightFlow), [Tree of Thought](Tree-of-Thought), [Multi-Agent](Multi-Agent)
- Operations: [Tracing and Debugging](Tracing-and-Debugging), [Langfuse Observability](Langfuse-Observability), [Testing and CI](Testing-and-CI), [Deployment Guide](Deployment-Guide), [Security](Security)
- Project process: [Roadmap](Roadmap), [Release Process](Release-Process), [Contributing](Contributing)
