# ADR-0005: Emulate several provider APIs on one server (OpenAI Chat and Responses, Azure OpenAI, Anthropic Messages)

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

The tools Pedro wanted to point at local models speak different wire protocols. Examples: OpenClaw (Responses API, per README), an Azure-targeted CLI calling `/openai/deployments/gpt-5.3-codex/chat/completions` (screenshot images/emulatingAzureOpenAICodex5.3.png), and Anthropic-SDK pentesting tools Shannon, Strix and CAI (tests/README_anthropic_test.md).

## Decision

Expose all of these routes from one FastAPI router:

- `/v1/chat/completions` (OpenAI Chat Completions, streaming and not)
- `/v1/responses` (OpenAI Responses, streaming with typed `response.*` SSE events)
- `/openai/deployments/{id}/chat/completions`, `/openai/deployments/{id}/responses` and `/openai/deployments/{id}/models` (Azure). These set `req.model = deployment_id` and delegate to the OpenAI handlers; `api-version` is accepted and only logged.
- `/v1/messages` (Anthropic Messages, Anthropic SSE event sequence)
- `/v1/v1/messages`, a compatibility alias for SDK clients configured with `base_url=.../v1` (docstring explains the doubled prefix). The project's own SDK and LangChain tests configure exactly that.

All routes share one prompt builder and one model.

History note: the Azure and Anthropic routes first appear in commit 7a6e563, whose message only says "Refactor monolithic server.py into mlx_server/ package" (see A-002).

## Consequences

### Positive

- One local server can stand in for three vendors' clients. The README table lists them all as Available.
- Azure routes reuse the OpenAI handlers, so the behaviour is identical.

### Negative

- The Anthropic route has no tool support: no `tools` field and no `tool_use` blocks. LangChain `bind_tools` and LangGraph agents get no tool calls; the screenshot of the 36/36 run shows those warnings.
- Anthropic `stop_sequences` are applied after generation, by trimming. In streaming, part of a stop sequence can already have been sent before it is detected.
- Anthropic temperature is capped at 1.0 by schema and defaults to 0.7 when absent (the Anthropic API's own default is 1.0).
- More surface to keep in sync with three moving upstream specs.

## Alternatives considered

- Separate per-provider servers or a translation proxy such as LiteLLM in front of a single OpenAI-compatible server (not discussed in the repo).

## Evidence

- mlx_server/routes.py (all route handlers, anthropic_messages_sdk_compat docstring)
- mlx_server/schemas.py
- README.md (Emulated APIs table, Client compatibility)
- tests/README_anthropic_test.md
- images/emulatingAzureOpenAICodex5.3.png, images/anthropictest.png
- commits 7a6e563, 1feee99
