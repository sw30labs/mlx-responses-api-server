# ADR-0003: One global model per process; the request's model field is echoed, not routed

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Clients always send a `model` name (e.g. "gpt-5.3-codex", "claude-3-5-sonnet-20241022", "minimax"), but the server holds exactly one loaded model.

## Decision

A module-level `ModelHolder` singleton (`holder`) holds the model, tokenizer and path. Every endpoint generates with that model whatever the request asks for. It echoes `req.model` (or the Azure deployment id) back in the response, and falls back to the loaded path. `/v1/models` lists only the loaded model. The Azure `/models` route echoes the requested deployment id.

Model resolution (`_resolve_path`, added in d72f556) prefers a local path. Next it tries the newest Hugging Face cache snapshot that has both `*.safetensors` and `tokenizer*` files, which avoids network calls. Only then does it call mlx-lm's private `_download`. Weights load with `strict=False`, `lazy=False`.

The CLI default model is `mlx-community/Qwen3.5-9B-bf16` (server.py).

## Consequences

### Positive

- Clients hard-wired to a cloud model name work unchanged. The Anthropic test suite checks the echo (`test_model_echo`).
- Offline restarts work once a model is cached.

### Negative

- A client can't tell which model actually answered from the response body. Only `/health` and `/v1/models` reveal it.
- `_download` is a private mlx-lm API (leading underscore), and `strict=False` tolerates weight mismatches silently. Both can break or mask problems on mlx-lm upgrades.
- Docs drift: QUICKSTART's options table says the default is `MiniMax-M2.5-8bit`, while code defaults to `Qwen3.5-9B-bf16` (A-009).

## Alternatives considered

- Multi-model routing keyed on `model` (not implemented).
- Rejecting unknown model names (not done; deliberately permissive for compatibility).

## Evidence

- mlx_server/model.py
- mlx_server/routes.py (health, list_models, model_name = req.model or holder.model_path, Azure routes)
- server.py (parse_args default)
- QUICKSTART.md (Server options)
- commit d72f556 (first appearance of _resolve_path and strict=False)
