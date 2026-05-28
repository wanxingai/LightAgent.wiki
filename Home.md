# LightAgent Wiki

LightAgent is a lightweight Python agent framework for building tool-using agents, memory-enabled agents, MCP-connected agents, Skills-first workflows, and simple multi-agent collaboration.

This wiki documents the current `main` branch of [wanxingai/LightAgent](https://github.com/wanxingai/LightAgent). The latest published release may differ from `main`; check [GitHub Releases](https://github.com/wanxingai/LightAgent/releases) when pinning a production version.

## Why LightAgent

- Small Python-native core for agent applications.
- OpenAI-compatible chat completion API support.
- Direct Python function tools with OpenAI-style function schemas.
- Runtime tools, built-in tools, and dynamic tool loading.
- External memory through a small `store()` and `retrieve()` protocol.
- MCP integration over stdio and SSE.
- Skills based on `SKILL.md` files for reusable task instructions.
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
| Build multi-agent workflows | [Multi-Agent](Multi-Agent) |
| Debug runs and traces | [Tracing and Debugging](Tracing-and-Debugging) |
| Configure providers and local models | [Model Providers](Model-Providers) |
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

