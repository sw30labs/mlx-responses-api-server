# ADR-0013: Split the monolithic server.py into the mlx_server package

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

By 4b500ac, server.py had grown to roughly 1,450 lines holding schemas, prompt building, tool parsing, streaming, the conversation store and all routes (7a6e563 removes 1,430 lines from it).

## Decision

In commit 7a6e563 (2026-03-07), move the code into `mlx_server/`: `app.py` (factory, CORS, error handler), `model.py`, `schemas.py`, `routes.py`, `prompt.py`, `tool_parsing.py`, `postprocess.py`, `streaming.py` and `conversation.py`. `server.py` stays a ~100-line CLI entry point that still exposes a module-level `app`. Images and tests move into `images/` and `tests/` (57312eb, 8894a56), and the docs are updated (d769f47).

## Consequences

### Positive

- Clear module boundaries that match the concerns. The README Project Structure section documents them.
- Parsing and streaming logic are now importable for unit tests (none written yet).

### Negative

- `routes.py` is still ~830 lines with large duplicated SSE-building blocks per API.
- Some imports stay inside functions (`JSONResponse`, `postprocess`, `strip_think`), a leftover of the move.
- The same commit also introduced the Azure and Anthropic routes (ADR-0005), so the change history for those features is hidden inside a "refactor" commit.

## Alternatives considered

- Keep a single file (the prior state).

## Evidence

- commits 7a6e563, 57312eb, 8894a56, d769f47
- mlx_server/*
- server.py
- README.md (Project Structure)
