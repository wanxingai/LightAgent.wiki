# Examples Cookbook

The v1.0.0 repository includes runnable examples under [`example/`](https://github.com/wanxingai/LightAgent/tree/v1.0.0/example). The [versioned offline walkthrough](V1-Operations-and-Migration) covers examples 13–17: RAG, dynamic DAG, durable tasks, Jobs and history, and signed Providers. The [Codex guide](V1-Agent-Backends) has a separate authenticated CLI example.

## Before Running Examples

Install the package locally:

```bash
pip install -e .
```

Set provider credentials:

```bash
export OPENAI_API_KEY="your_api_key"
export OPENAI_BASE_URL="https://api.openai.com/v1"
```

Some examples still show inline placeholder values such as `your_api_key` or `http://your_base_url/v1`. Replace them before running.

## Example Index

| File | Scenario | Extra dependencies | Command |
| --- | --- | --- | --- |
| `example/01.single_agent.py` | Minimal agent call | none | `python example/01.single_agent.py` |
| `example/02.tools_agent.py` | Python function tool | none | `python example/02.tools_agent.py` |
| `example/03.memory_mem0.py` | Mem0 memory adapter | `mem0ai` | `python example/03.memory_mem0.py` |
| `example/04.multi_agent.py` | LightSwarm multi-agent routing | none | `python example/04.multi_agent.py` |
| `example/05.self_learning.py` | Memory-backed self-learning | `mem0ai` | `python example/05.self_learning.py` |
| `example/06.chat_with_history.py` | OpenAI-format history messages | none | `python example/06.chat_with_history.py` |
| `example/07.use_mcp.py` | MCP tool registration | MCP server config | `python example/07.use_mcp.py` |
| `example/08.browser_use.py` | Browser automation as a tool | `browser-use`, `langchain-openai` | `python example/08.browser_use.py` |
| `example/09.create_tools.py` | Generate tool code | model access | `python example/09.create_tools.py` |

## Recommended Debug Order

1. Run the minimal agent example.
2. Run a simple tool example.
3. Enable `result_format="object"` and `trace=True`.
4. Test memory, MCP, or browser automation one at a time.
5. Add production guardrails only after the basic path is stable.

## Capability Notes

- Minimal agent: validates credentials and model routing.
- Tools: validates provider function-calling behavior.
- Memory: requires stable `user_id` values and a working memory backend.
- Multi-agent: works best when agent names and roles are specific.
- Chat history: expects OpenAI chat message format.
- MCP: requires at least one enabled server in `mcp/lightagent_mcp_settings.json`.
- browser-use: should be used when direct APIs are unavailable.
- Tool generator: produces draft code that must be reviewed before production use.

