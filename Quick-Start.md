# Quick Start

For version-pinned examples and a choice between native models and the Codex CLI, see the [v1.0.0 getting started guide](V1-Getting-Started).

## Requirements

- Python 3.10 or newer.
- An OpenAI-compatible chat completion endpoint.
- A model name, API key, and API base URL.

## Install

Choose the base package for ordinary use, specific extras for selected integrations, or `all` for every optional Python SDK:

```bash
pip install lightagent
pip install 'lightagent[mcp,mem0]'
pip install 'lightagent[all]'
```

See the [optional dependencies table](V1-Operations-and-Migration-en#choose-optional-dependencies). For the exact v1.0.0 GitHub tag:

```bash
python -m pip install 'git+https://github.com/wanxingai/LightAgent.git@v1.0.0'
```

For local development from a checkout:

```bash
pip install -e .
```

Memory examples that use Mem0 also need:

```bash
python -m pip install 'lightagent[mem0] @ git+https://github.com/wanxingai/LightAgent.git@v1.0.0'
```

## Configure Credentials

You can pass credentials directly to `LightAgent`, or set environment variables:

```bash
export OPENAI_API_KEY="your_api_key"
export OPENAI_BASE_URL="https://api.openai.com/v1"
```

## Minimal Agent

```python
from LightAgent import LightAgent

agent = LightAgent(
    model="gpt-4.1",
    api_key="your_api_key",
    base_url="https://api.openai.com/v1",
)

response = agent.run("Hello, who are you?")
print(response)
```

`agent.run("hello")` returns a string by default. This is the compatibility mode for existing code.

## Structured Result

Use `result_format="object"` when you want metadata in addition to text:

```python
result = agent.run("Hello", result_format="object")

print(result.content)
print(result.tool_calls)
print(result.usage)
print(result.trace_id)
print(result.error)
```

## Streaming

Legacy streaming behavior is still the default when `stream=True`:

```python
for chunk in agent.run("Write a short note about AI.", stream=True):
    print(chunk, end="")
```

For structured streaming events:

```python
for event in agent.run("Write a short note about AI.", stream=True, result_format="event"):
    print(event.type, event.data)
```

## Trace a Run

Tracing is opt-in:

```python
result = agent.run("Check if tracing works.", result_format="object", trace=True)

print(result.content)
print(result.trace)

for event in agent.export_trace():
    print(event["type"], event["data"])
```

Trace events are intended for debugging and observability. They summarize model requests and tool names instead of storing full prompts by default.

## Next Steps

- Add a tool: [Tools](Tools)
- Add memory: [Memory](Memory)
- Connect MCP: [MCP](MCP)
- Use Skills: [Skills](Skills)
- Debug failures: [Tracing and Debugging](Tracing-and-Debugging)

