# Deployment, Migration, and Verification

[简体中文](V1-Operations-and-Migration) | **English**

Applies to [LightAgent v1.0.0](https://github.com/wanxingai/LightAgent/releases/tag/v1.0.0). Ordinary calls can stay unchanged; verify persistent state and external integrations separately. Neither the current branch, PyPI distribution, nor historical development records define what this tag shipped.

## Choose optional dependencies

The base install includes Skills and PyYAML. There is no `skills` extra. Install integrations as needed; for example, MCP and Langfuse:

```bash
python -m pip install 'lightagent[mcp,langfuse] @ git+https://github.com/wanxingai/LightAgent.git@v1.0.0'
```

| Extra | Purpose | Required for basic use? |
| --- | --- | --- |
| `mcp` | MCP SDK, tool connections, and stdio serving | No. The Codex App Server dynamic bridge does not need MCP transport either. |
| `mem0` | Mem0 memory backend | No. Custom adapters do not require Mem0. |
| `langfuse` | External Langfuse observability | No. Local tracing is unaffected. |
| `litellm` | LiteLLM model routing | No. An ordinary OpenAI-compatible connection does not need it. |
| `oss`, `nos` | boto3 object storage integrations | No. Install according to the tools you use. |
| `signing` | Ed25519 Provider verification | No. Opt-in signing fails closed if its dependency is missing. |
| `all` | All of the Python extras above | Does not install the Codex CLI, a browser, Docker, or LightResearch. |

## Repeatable offline verification

```bash
git clone --branch v1.0.0 --depth 1 https://github.com/wanxingai/LightAgent.git
cd LightAgent
python -m pip install -e '.[signing]'
python example/13.runtime_v010.py
python example/14.dynamic_dag.py
python example/15.durable_execution.py
python example/16.jobs_and_history.py
python example/17.signed_providers.py
```

These examples check local RAG, a dynamic DAG, an ordinary durable task, Subagent and history reconnection, and signature invalidation. None needs a live model. Other model, Mem0, MCP, and browser examples have separate dependencies, services, and credential requirements.

## Release CI is not live integration coverage

- The [release CI](https://github.com/wanxingai/LightAgent/actions/runs/43710201265) passed on Python 3.10, 3.11, 3.12, and 3.13, and MCP 1.12.4, 1.30.0, and 2.3.0. The core matrix checks a base install without MCP, the core suite with locked dependencies, wheel building, and an installed-wheel smoke test outside the repository. It does not cover every extra, OS, or production service combination.
- Review separate evidence for Docker and real Workers, soak tests, real Codex, real Mem0 Graph, your remote MCP server, and joint LightResearch tests. A skipped opt-in test is not a pass. A 15-minute soak is a bounded local check, not a 24-hour stability guarantee.
- The containerized `tests/acceptance/clean_matrix.py` records versions, dependency locks, JUnit reports, wheel digests, and logs. Without Docker, run `tests/acceptance/verify.py` in a clean virtual environment with a built core wheel. See [Clean Environment Verification](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/clean_environment_acceptance.zh-CN.md) and the [historical acceptance record](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/v100_validation.zh-CN.md) for procedures and evidence.

## Migrate, reconcile, and roll back

1. **Separate ordinary calls from long-running tasks.** Existing `run()`, `arun()`, streaming, Tools, Hooks, Guardrails, Memory, LightFlow, LightSwarm, and LightDAG entry points remain available. Do not replace every conversation with `ExecutionService`. Add extras only for SDKs you use.
2. **Stop all writers before backing up.** `HistoryBundle.capture(source, backup, quiescent=True)` copies controlled local history into a new directory. `HistoryBundle.restore(backup, candidate)` restores into another new directory. Keep the original history and do not overwrite the original database. A consistent SQLite backup with permission and hash checks is not a safe importer for untrusted input.
3. **Verify the copy.** Check Jobs, Subagents, sessions, message receipts, budgets, and artifacts. Rebind trusted instances and execution settings. Record unanchored history as such; use `SqliteSessionStore.anchor_legacy(...)` only after explicit review. Stop on configuration, permission, path, or digest mismatches. Do not edit a digest to force compatibility.
4. **Reconcile unknown outcomes.** Check external receipts and distinguish complete, incomplete, and unknown work. The host must explicitly reconcile unknown work rather than replaying possible side effects in bulk.
5. **Prepare rollback.** Restore a read-only copy for the previous version from the pre-migration backup. Do not write to a newly anchored copy with the old version. Rehearse restoration with the frozen old wheel using [Jobs and History Migration](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/jobs_history_migration.zh-CN.md) before a real upgrade.

## LightResearch and application integration

Research loops, research chat, report search, evaluation, and the reference panel belong to the separate LightResearch extension. Legacy `mode="persistent"` still means research mode. Install a compatible LightResearch and explicitly call `LightResearch.enable_legacy_api()` on the host to enable it. For ordinary long-running tasks use `ExecutionService`. A LightResearch wheel that accepts only older prereleases of LightAgent will not work directly with 1.0.0.

Joint validation requires an explicit `--research-source ../LightResearch` or `--research-wheel /path/to/lightresearch.whl`; it does not search sibling directories automatically. Production applications provide authentication, tenant isolation, operations, monitoring, and their UI. The core does not provide distributed scheduling, a production UI, or exactly-once external side effects. See [Research Migration](https://github.com/wanxingai/LightAgent/blob/v1.0.0/docs/persistent_research.zh-CN.md) and [Service Templates](https://github.com/wanxingai/LightAgent/tree/v1.0.0/docs/service_templates).
