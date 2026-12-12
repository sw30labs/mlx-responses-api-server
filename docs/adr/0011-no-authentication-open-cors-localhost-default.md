# ADR-0011: No authentication, open CORS, localhost bind by default

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Clients must send some API key (`api_key="local"` in the docs; `x-api-key` and `api-key` headers in the tests). The server is meant for local use.

## Decision

Don't check any credential: `Authorization`, `x-api-key` and `api-key` are all accepted and ignored. Enable CORS for all origins, methods and headers so browser apps can call the server directly. Bind to `127.0.0.1` by default; `--host 0.0.0.0` exposes it on the LAN (QUICKSTART). A global exception handler returns OpenAI-style error JSON that includes `str(exc)`.

## Consequences

### Positive

- Zero-config for any SDK, and browser apps work.

### Negative

- With `--host 0.0.0.0`, anyone on the network can use the model and read conversation continuations by guessing or obtaining response ids. Any website the user visits can also call a localhost server, because CORS is `*`.
- Error messages may leak internal details (paths, exception text) to callers.

## Alternatives considered

- Optional shared-secret key checked from an env var or flag (not implemented).

## Evidence

- mlx_server/app.py (CORSMiddleware, global_exception_handler)
- server.py (--host default)
- QUICKSTART.md (Server options)
- tests/test_anthropic.py (test_headers_x_api_key)
