# Safety, Observability, and Evaluation

[简体中文](V1-Safety-and-Evaluation) | **English**

Applies to v1.0.0. The trusted application and its execution environment share responsibility for enforcing security boundaries. Model output, tool results, retrieved records, MCP descriptions, Skill instructions, and external artifacts cannot grant permissions.

## What each layer owns

| Layer | Entry point | Responsibility |
| --- | --- | --- |
| Application identity and authorization | `SecurityContext`, `PermissionSet`, `CapabilityGate` | Bind user, tenant, project, and resources. Children can only narrow capabilities, risk, network access, and deadlines. |
| Components and policy | `CapabilityRegistry`, `CapabilitySpec`, `PolicyEngine` | Register, select, and invoke trusted Providers. Declare scope, read/write access, network use, risk, timeout, and approval requirements. |
| Lifecycle | `HookContext`, `HookDecision`, `PolicyHook` | Observe, rewrite, or block supported phases. Authorization should fail closed on errors and timeouts. |
| Content rules | Input, tool, and output Guardrails | Check inputs, parsed tool arguments, and final non-streaming output. Not an OS sandbox. |
| Human review | `HumanApprovalHook`, `ApprovalDecision`, `ApprovalToken` | Review actual operations. Approvals should expire, remain scoped, and require authenticated reviewers. |
| Execution isolation | `WorkspaceExecutionProvider`, `ExecutionRequirements` | Enforced by the execution environment, not by prompts, signatures, or directory names. |

`ToolProviderAdapter`, `MemoryProviderAdapter`, `SkillProviderAdapter`, `MCPProviderAdapter`, and `WorkflowProviderAdapter` bridge existing components to the registry. Assign only the required capabilities, scope resources by tenant, and diagnose same-scope conflicts with `registry.conflicts()`. Recheck authorization at invocation, not just when the model selects a tool. Approval-required calls should use an ApprovalToken bound to the operation, arguments, resources, and identity, not a generic credential.

## Hooks and Guardrails: offline rejection example

An exception simulates an unavailable authorization service. The `PolicyHook` rejects the request before it reaches a model. The local placeholder endpoint requires no credentials or server:

<!-- smoke -->
```python
from LightAgent import LightAgent, PolicyHook

def authorize(context):
    raise RuntimeError("授权服务暂不可用")

agent = LightAgent(
    name="policy-demo", model="offline-fixture", api_key="offline",
    base_url="http://127.0.0.1:1/v1",
    auto_discover_skills=False,
    hooks=[PolicyHook(authorize, phases={"before_run"}, timeout=1.0)],
)
result = agent.run("读取示例数据", result_format="object", trace=True, max_retry=1)
assert result.error and "LA-HOOK" in result.error
print(result.error)
```

Ordinary observation Hooks isolate their own failures. Use an explicit fail-closed `PolicyHook` for policy. Phases cover run start/end and errors, model requests and responses, tools, memory retrieval/write/promotion, Swarm handoff, and LightFlow steps, approvals, resume, and rerun. The external Codex backend supports policy only around run start/end and errors, not its internal tools. Use `HookDecision.continue_()`, `replace()`, or `block()` for explicit outcomes. A phase that cannot rewrite a request is not a routing mechanism.

`privacy_input_guardrail()`, `sensitive_tool_confirmation_guardrail()`, `high_risk_parameter_guardrail()`, and `output_redaction_guardrail()` are composable templates, not automatic compliance. Output rules cannot retract content already streamed. Do not expose legacy arbitrary-Python utilities to untrusted input; model/tool dispatch blocks them. `safe_expression` accepts only bounded expressions. See [Guardrails](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/guardrails.md) and [Hook Recipes](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/runtime_hook_recipes.md).

## Human approval and feedback

Configure `HumanApprovalHook(store=..., tools={...})` for protected tools or handoffs. If there is no synchronous reviewer, create a pending request and block the action. A trusted reviewer reads it from `InMemoryReviewStore` or `JsonReviewStore`, checks its actual arguments, and calls `resolve(request_id, ApprovalDecision.approve(...))`. Pass the explicit `approval_id` when rerunning the corresponding action, without sending it to the model. The application handles rejection, edits, batches, and `HumanFeedback`. See [Human Review](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/human_review.md), the [LightFlow persistent approval example](V1-Workflows-en), and [Durable Execution](V1-Durable-Runtime-en) for background interactions. These three interfaces do not share interchangeable IDs.

## Traces, logs, and regression evaluation

See [Usage and Budgets](V1-Usage-and-Cost-en) for reported token counts, cost estimates, and missing usage.

Use `agent.run(..., result_format="object", trace=True)` to read `trace_id` and events. Typical events cover run start/end, model requests, tool calls/results, reviews, Hook decisions, Guardrail blocks, and errors. Link delegated runs with `parent_trace_id` and `run_group_id`. `agent.summarize_trace()` summarizes latency, retries, tools, review, and token usage; `JsonlTraceExporter` exports local audit files. Raw tool arguments or outputs can contain sensitive data. Redact them before export and configure access and retention. Langfuse is an optional `langfuse` extra, not a requirement for local tracing. See [Trace Reference](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/tracing.md) and [Langfuse Configuration](Langfuse-Observability).

Use a deterministic local target for a model-free regression. Replace it with a real Agent, LightFlow, or a test double to assert required or forbidden tools, trace events, latency, recovery, and domain rules:

<!-- smoke -->
```python
from LightAgent import EvaluationCase, LightEvaluator, RunResult

class LocalTarget:
    def run(self, query, **kwargs):
        return RunResult(content="验收：" + query)

report = LightEvaluator().run(LocalTarget(), [
    EvaluationCase(name="输出契约", query="数据格式", expected_output_contains=("验收", "数据格式"))
])
assert report.passed == 1
print(report.to_dict())
```

See the [Evaluation Reference](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/evaluation.md) for custom assertions and cost estimation. An estimate is not a billing record, and missing usage does not establish zero cost.

## Provider signatures and host approval

Install the `signing` extra and run this offline example from the v1.0.0 checkout. It uses a temporary Ed25519 key, approves a specific digest, and shows that a change invalidates the old approval:

```bash
python example/17.signed_providers.py
```

The host obtains publisher keys from a trusted source. `ProviderAttestation` binds the file tree, publisher, release sequence, version, capability/configuration digests, and expiry. `ProviderTrustStore` records explicit approval and revocation. `AttestedProvider` checks trust at activation and invocation. For changed content or dynamic bindings, require a new signature and approval; do not silently reuse old trust. Signatures do not replace authorization, isolation, or operation approval, and do not prove the remote implementation is safe. Never use demonstration keys in production. See [Provider Supply Chain and Reapproval](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/provider_supply_chain.zh-CN.md).
