# ADR-0006: Server-side Responses conversation state in memory, with TTL, cap and JSON archiving

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

The OpenAI Responses API lets clients chain turns with `previous_response_id`, so the server must remember prior turns. ROADMAP.md lays out the options, from an in-memory dict to Postgres, and marks "In-memory + TTL" as current.

## Decision

Keep conversations in a module-level dict keyed by response id: `response_id -> (timestamp, session_id, full message list)`. Entries have a 1-hour TTL (`_CONVERSATION_TTL = 3600`) and the store is capped at 1000 entries (`_CONVERSATION_MAX`), oldest evicted first. Eviction happens on every store and on expired lookups. Evicted or expired conversations are written as pretty-printed JSON to `conversation_logs/<UTC time>_<session>_<resp>.json`. That directory is created at import time next to the package and is git-ignored. When `instructions` is given on a follow-up turn, it replaces the stored system message. Inline history in `input` (user/assistant/function_call items) is accepted without a previous id. This design is present from 3e8e5ff.

## Consequences

### Positive

- Multi-turn Responses clients work, verified by `test_responses_multi_turn` ("Alice").
- Memory is bounded, and history isn't silently lost (it's archived).

### Negative

- All state is lost on restart. A client holding an old response id after a restart gets a fresh conversation silently (lookup MISS is only logged).
- Full conversation content, including tool outputs, is written in plaintext to disk. A privacy or retention concern if prompts are sensitive (A-008).
- A lookup MISS logs every key in the store. That's noisy, and it exposes ids in logs.
- Not safe across multiple workers (each would have its own dict). That's consistent with ADR-0002.

## Alternatives considered

- JSON file, SQLite, Redis or Postgres. All listed in ROADMAP.md's comparison table as future options.

## Evidence

- mlx_server/conversation.py
- mlx_server/prompt.py (responses_input_to_messages)
- ROADMAP.md (Conversation State Management)
- .gitignore (conversation_logs/)
- tests/test_server.py (test_responses_multi_turn)
- commit 3e8e5ff
