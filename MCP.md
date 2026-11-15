# MCP

LightAgent can register tools from Model Context Protocol servers. In v1.0.0, install the optional `mcp` extra to use stdio, SSE, or Streamable HTTP. See the [v1.0.0 integrations guide](V1-Tools-and-Integrations) for installation, credentials, and session cleanup.

## Configuration Shape

MCP settings are passed as a dictionary with `mcpServers`:

```python
mcp_settings = {
    "mcpServers": {
        "weather-stdio": {
            "command": "python",
            "args": ["./mcp/mcpServers/mcpServer_demo_stdio.py"],
            "disabled": False,
        },
        "weather-sse": {
            "url": "http://localhost:8000/sse",
            "headers": {
                "Authorization": "Bearer token",
            },
            "disabled": True,
        },
    }
}
```

Set `disabled` to `False` for servers that should be connected.

## Register MCP Tools

`setup_mcp()` is async:

```python
import asyncio
from LightAgent import LightAgent

agent = LightAgent(
    model="gpt-4.1",
    api_key="your_api_key",
    base_url="https://api.openai.com/v1",
)

asyncio.run(agent.setup_mcp(mcp_setting=mcp_settings))

response = agent.run("Use the available MCP tools to check the weather.")
print(response)
```

During setup, LightAgent lists tools from enabled MCP servers and adds them to the agent tool registry.

## Stdio Servers

Use stdio for local MCP servers:

```python
{
    "command": "python",
    "args": ["./mcp/mcpServers/mcpServer_demo_stdio.py"],
    "env": {"SOME_KEY": "value"},
    "disabled": False,
}
```

Validate the command independently before connecting it to LightAgent.

## SSE Servers

Use SSE for remote or long-running MCP servers:

```python
{
    "url": "http://localhost:8000/sse",
    "headers": {
        "Content-Type": "application/json",
        "Authorization": "Bearer token",
    },
    "disabled": False,
}
```

Confirm the SSE endpoint is reachable before debugging the agent layer.

## Troubleshooting

- If no MCP tools appear, check `disabled`, command paths, and server startup logs.
- If a stdio server fails, run the command directly in a terminal.
- If an SSE server fails, test the endpoint and headers independently.
- If a tool call fails, check the MCP tool input schema and required arguments.
- Keep MCP server credentials out of committed files.

Reference files:

- [mcp_release.md](https://github.com/wanxingai/LightAgent/blob/main/mcp_release.md)
- [MCP examples](https://github.com/wanxingai/LightAgent/tree/main/mcp)
- [example/07.use_mcp.py](https://github.com/wanxingai/LightAgent/blob/main/example/07.use_mcp.py)

