# ADR-0008: Buffer the whole streamed output when tools are provided

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Tool-call tags can't be recognised reliably until they're complete, and both OpenAI streaming formats expect structured tool-call deltas or items.

## Decision

When tools are in play (`has_tools`), the Chat and Responses streaming handlers collect all filtered text first. Only after generation ends do they parse it. If tool calls are found, they emit them as complete tool-call chunks (Chat) or as `output_item.added / function_call_arguments.delta / .done / output_item.done` events with the full arguments in one delta (Responses). Otherwise they emit the full text as a single delta. Without tools, text deltas stream as produced (subject to ADR-0009).

## Consequences

### Positive

- Correct structured output for streaming clients with simple code.

### Negative

- No incremental output at all when tools are attached, which is the common case for agent clients. Time-to-first-token equals full generation time.
- ROADMAP.md lists incremental parsing ("Streaming Tool Call Optimization") as future work.

## Alternatives considered

- Incremental tag-aware parsing that streams text until a tool tag opens (ROADMAP future item).

## Evidence

- mlx_server/routes.py (raw_buf / has_tools branches in chat_completions and responses_create)
- ROADMAP.md (Streaming Tool Call Optimization)
- commit d72f556
