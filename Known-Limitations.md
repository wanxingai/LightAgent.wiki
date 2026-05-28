# Known Limitations

This page documents current constraints so users can design around them.

## Model Function Calling Varies

LightAgent uses OpenAI-compatible tool schemas, but not every compatible provider implements function calling equally well.

Symptoms:

- the model ignores tools
- arguments are missing or malformed
- streaming tool-call chunks differ from OpenAI behavior

Mitigation:

- test the provider with `example/02.tools_agent.py`
- use `result_format="object"` and `trace=True`
- keep tool schemas small and explicit

## No Durable Execution Yet

LightAgent does not yet provide durable run storage, checkpointing, or `agent.resume(run_id)`.

Mitigation:

- make high-value tools idempotent
- persist external side effects in your application layer
- store important intermediate outputs outside the agent process

Durable execution is on the roadmap.

## LightSwarm Is Lightweight Routing

`LightSwarm` is useful for simple agent handoff, but it is not a deterministic workflow engine.

Use a workflow layer in your application when you need explicit step dependencies, retry policies per step, human approval gates, durable state, or strict audit trails.

## MCP Session Lifecycle Is Basic

MCP integration registers tools from enabled servers and calls them through the configured transport. Long-lived enterprise MCP operation may need additional supervision in the application layer.

Mitigation:

- test MCP servers independently
- keep server config small
- disable unused servers
- add retries and health checks outside the agent when needed

## Built-in Python Execution Tools Are Powerful

Built-in Python execution tools can be risky in untrusted contexts.

Mitigation:

- do not expose them to arbitrary users without isolation
- restrict filesystem and network access
- add approval for high-risk actions
- review logs for side effects

## Memory Security Depends on the Backend

LightAgent provides a small memory protocol and `MemoryPolicy`, but the backend remains responsible for persistence, provenance, deletion, access control, and conflict handling.

Mitigation:

- use namespaces
- store provenance metadata
- filter by user, tenant, agent, and trust level
- treat retrieved memories as untrusted context

## Skills Are Not Signed Packages

Skills are local directories with `SKILL.md` and optional scripts, references, and assets. LightAgent does not currently verify signatures or package provenance.

Mitigation:

- review third-party Skills
- inspect scripts before execution
- keep Skills in trusted repositories

## Tool Generator Produces Draft Code

`create_tool()` generates code from a prompt. Generated code can be incomplete, unsafe, or incompatible with production requirements.

Mitigation:

- review generated imports and side effects
- add tests
- run static checks
- avoid committing secrets

## Trace Data Can Contain Sensitive Tool Context

Trace model request events avoid full prompts by default, but tool arguments and outputs can contain sensitive values.

Mitigation:

- redact sensitive values before sharing traces
- disable tracing for sensitive workloads unless needed
- keep logs and trace exports access-controlled

