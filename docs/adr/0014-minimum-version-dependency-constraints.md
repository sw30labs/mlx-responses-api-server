# ADR-0014: Lower-bound-only dependency constraints

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

The project has two requirement files: runtime and the optional Anthropic test extras.

## Decision

Declare only minimum versions (`mlx>=0.22.0`, `mlx-lm>=0.21.0`, `fastapi>=0.115.0`, `uvicorn[standard]>=0.30.0`, `pydantic>=2.0`; test extras `anthropic>=0.39.0`, `langchain-anthropic>=0.3.0`, `langgraph>=0.2.0`). There is no lock file and no pyproject packaging.

## Consequences

### Positive

- Easy installs that pick up new MLX/mlx-lm model support as soon as it ships.

### Negative

- Installs aren't reproducible. Code relies on the private `mlx_lm.utils._download` and on LangGraph's `create_react_agent` (whose deprecation warning is visible in the anthropictest screenshot), so upgrades can break silently.
- Six open VulnOps PRs (#1–#6, opened by ai-agents-cybersecurity 2026-11-04 to 2026-11-07) propose exact pins and CVE bumps for these files. Whether to adopt pinning is undecided (A-010).

## Alternatives considered

- Exact pins or a lock file (proposed by VulnOps PR #1, not merged).

## Evidence

- requirements.txt
- tests/requirements_anthropic_test.txt
- mlx_server/model.py (_download import)
- images/anthropictest.png
- open PRs sw30labs/mlx-responses-api-server #1–#6 (read via gh, not modified)
