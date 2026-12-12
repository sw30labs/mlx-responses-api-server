# ADR-0009: Strip reasoning output (think tags and GPT-OSS channels) before returning text

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Reasoning models (Qwen3/3.5, MiniMax) emit `<think>...</think>`, sometimes without the opening tag. GPT-OSS-style models emit `<|channel|>analysis/final<|message|>...<|end|>`. Clients expect only the final answer. Think stripping exists from 3e8e5ff; channel handling arrives in d72f556.

## Decision

Non-streaming: `postprocess()` removes think blocks with a regex that tolerates a missing opening tag, then keeps only `final` channel content.

Streaming: a `StreamFilter` state machine starts by assuming the output may be inside a think block. It buffers until `</think>` (or a channel marker) appears. In channel mode it emits only `final` channel text, holding back up to 30 characters after a trailing `<` in case a special token is forming. `flush()` at end-of-stream releases what remains (think-stripped). Reasoning is never exposed to the client in any API, so there is no `reasoning` field or Anthropic `thinking` block.

## Consequences

### Positive

- Clean answers for clients that would otherwise render chain-of-thought.
- One shared filter for all three streaming APIs.

### Negative

- Inferred from code, not tested: because the filter starts in "thinking" mode and only leaves it on `</think>` or a channel marker, a model that never emits `</think>` streams nothing until `flush()`. The whole answer then arrives as one final chunk. Streaming tests still pass because they only require ≥1 chunk (A-006).
- Usage `output_tokens` in streaming counts generated tokens including hidden reasoning. Non-streaming re-encodes only the visible text, so the two modes report different numbers.
- Reasoning content is discarded entirely, so clients that could display or use it can't.

## Alternatives considered

- Pass reasoning through in a separate field (e.g. Responses `reasoning` items or Anthropic `thinking` blocks). Not done.
- Disable thinking via the chat template's `enable_thinking` flag (not used).

## Evidence

- mlx_server/postprocess.py
- mlx_server/streaming.py
- mlx_server/routes.py (StreamFilter use, comp_tokens vs comp_len)
- tests/test_server.py (think-tag leak checks)
- commits 3e8e5ff, d72f556
