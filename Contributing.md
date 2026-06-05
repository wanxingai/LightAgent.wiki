# Contributing

Thanks for contributing to LightAgent.

Start with:

- [CONTRIBUTING.md](https://github.com/wanxingai/LightAgent/blob/main/CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](https://github.com/wanxingai/LightAgent/blob/main/CODE_OF_CONDUCT.md)
- [SECURITY.md](https://github.com/wanxingai/LightAgent/blob/main/SECURITY.md)

## Local Setup

```bash
git clone https://github.com/wanxingai/LightAgent.git
cd LightAgent
pip install -e .
```

## Run Focused Tests

```bash
python -m compileall -q LightAgent tests/test_v065_core.py tests/test_v070_tracing.py tests/test_memory_policy.py tests/test_lightflow.py
PYTHONPATH=. python -m pytest -q tests/test_v065_core.py tests/test_v070_tracing.py tests/test_memory_policy.py tests/test_lightflow.py
```

## Pull Request Checklist

- Keep changes scoped.
- Preserve existing `agent.run()` compatibility unless the change is explicitly breaking.
- Add or update tests for runtime behavior.
- Update docs when public behavior changes.
- Do not commit generated build output, local secrets, or private test data.

## Useful Links

- Issues: https://github.com/wanxingai/LightAgent/issues
- Pull requests: https://github.com/wanxingai/LightAgent/pulls
- Releases: https://github.com/wanxingai/LightAgent/releases
