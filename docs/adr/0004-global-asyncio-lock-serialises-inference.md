# ADR-0004: Serialise all inference behind one asyncio lock

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

The code comment in model.py says "MLX models are NOT thread-safe". The README frames this as letting "concurrent callers queue cleanly instead of corrupting MLX GPU state". The lock was present from the first commit (3e8e5ff, `_inference_lock`).

## Decision

A single module-level `asyncio.Lock` (`inference_lock`) wraps every `generate()` and `stream_generate()` call in all three API families. Requests are processed strictly one at a time. There is no batching.

## Consequences

### Positive

- No concurrent access to model state.
- Easy to reason about. Fits the single-user, local-dev target.

### Negative

- No throughput scaling. The Anthropic tests note batch calls "may serialize (single-worker server)".
- Inferred from code, not tested: `generate()` and `stream_generate()` are synchronous and run directly in async handlers, not in a thread executor. A long generation therefore blocks the whole event loop, including `/health` and new connections, not just other inference requests (A-004).
- Prompt building (`build_prompt`, tokenizer encode) runs outside the lock. That's fine for MLX but worth knowing if tokenizers ever become stateful.

## Alternatives considered

- Continuous batching or a request queue with a worker thread (not implemented; not discussed in ROADMAP).

## Evidence

- mlx_server/model.py (inference_lock and comment)
- mlx_server/routes.py (async with inference_lock around each generation)
- README.md (Features: Inference lock)
- tests/test_anthropic.py (test_langchain_batch warning text)
- commit 3e8e5ff
