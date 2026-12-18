# Contributing to SGLang-Neuron

Thank you for contributing to `sglang-neuron`. This guide covers both human contributors and coding agents.

## Local CPU-Only Setup (No Trainium Required)

You can develop and verify host-side validation, pure-Python utilities, `sglang_patches/`, tooling, and docs on CPU using `uv` (or standard `venv`):

```bash
uv venv sglang-neuron --python 3.12
uv pip install --python sglang-neuron/bin/python --no-deps -e .
uv pip install --python sglang-neuron/bin/python pytest aiohttp uvicorn fastapi
```

## Local Verification Checks

Run these before opening a pull request:

```bash
# 1. Bytecode / syntax check
sglang-neuron/bin/python -m compileall -q sglang_neuron tools

# 2. Release source guard (ensures no disallowed GpSimd / direct path-based CDLL loads)
sglang-neuron/bin/python tools/neuron_release.py guard source

# 3. CPU-only unit tests (must pass under both pytest and unittest)
sglang-neuron/bin/pytest tests/unit -v
sglang-neuron/bin/python -m unittest discover -s tests/unit -v
```

Hardware-dependent tests (NeuronCores, NKI kernels, model accuracy/perf) must be run on a Trainium instance; document clearly in your PR description which checks were run on CPU vs. Trainium.

## Code & PR Guidelines

- **License header**: Include `# SPDX-License-Identifier: Apache-2.0` at the top of every new `.py` file.
- **Scoped PRs**: Keep each PR focused on a single bug fix, feature, refactor, or test suite.
- **Check active work**: Review open PRs and the roadmap issue before starting large changes to avoid duplicate effort.
- **Environment variables**: Any new `SGLANG_NEURON_*` variable must be registered in `sglang_neuron/env_registry.py` and documented in `docs/guides/reference-configuration.md`.
- **Upstream SGLang patches**: Modules under `sglang_neuron/sglang_patches/` pin upstream targets via `source_guard`; keep patches minimal and note the upstreaming path in the module docstring.

## Guidelines for Coding Agents

When contributing with an automated coding agent:

1. **Verify before modifying**: Read surrounding callers, docstrings, and comments before treating a pattern as a bug. Do not change intentional hardware/runtime workarounds without verifying their invariants.
2. **Respect hardware boundaries**: On CPU-only hosts, never fabricate hardware benchmark numbers or claim Trainium verification that was not executed. Use minimal `sys.modules` stubs or synthetic modules when unit-testing host logic that imports `torch`/`sglang`.
3. **Preserve clean history & scope**: Work on an isolated feature branch off `main`, avoid unrelated formatting churn, and keep local scratch/tracking files out of git (use `.git/info/exclude` instead of modifying `.gitignore`).
4. **Run all CPU gates**: Always run `compileall`, `tools/neuron_release.py guard source`, and unit tests (`pytest` + `unittest`) after the final edit, and report exact commands and results in the PR description.
