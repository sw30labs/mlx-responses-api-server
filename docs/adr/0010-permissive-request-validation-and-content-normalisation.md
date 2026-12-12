# ADR-0010: Permissive request validation: ignore unknown fields, normalise content shapes

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Commit 1254f87 records that clients like OpenClaw sent multi-part or null `content` and got 422 errors. Different SDKs also add fields the server doesn't know.

## Decision

All request models use Pydantic with `extra="ignore"`. `content` may be a string, a list of parts (`text`/`input_text`, or any dict with `text`), or null, all normalised to a plain string (`_normalise_content`, `ChatMessage.text()`, `AnthropicMessage.text()`). Anthropic validation is lenient by design: consecutive same-role messages are accepted, missing `max_tokens` defaults to 4096, and an empty message list returns an Anthropic-style 400. The test suite treats this permissiveness as a warning, not a failure.

Some accepted fields are not applied. Chat `stop` and `repetition_penalty` are validated but never passed to generation (only `temperature`/`top_p` reach `make_sampler`); this has been true since 3e8e5ff. The README still lists them as configurable (A-007).

## Consequences

### Positive

- Broad client compatibility. The Anthropic suite reports 36/36 passed in the screenshot.

### Negative

- Silent no-ops: callers believe `stop` or `repetition_penalty` took effect when they didn't.
- Non-text content parts (images, files) are dropped silently, so multimodal input is unsupported without an error.
- Anthropic `system` blocks are joined with spaces, and tool_use/tool_result blocks in messages are discarded.

## Alternatives considered

- Strict validation that mirrors each provider's errors. Rejected in practice, per the tests' "permissive" warnings, in favour of compatibility.

## Evidence

- mlx_server/schemas.py
- mlx_server/routes.py (sampler construction; anthropic_messages empty-messages check)
- README.md (Chat Completions parameters table)
- tests/test_anthropic.py (errors and compatibility categories)
- images/anthropictest.png
- commit 1254f87
