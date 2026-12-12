# ADR-0002: Single process, model loaded before the server starts

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Loading a multi-GB MLX model takes from seconds to minutes (the screenshots show 34.3 s for MiniMax-M2.5-8bit and 1.7 s for a cached Qwen3.5-9B). MLX state is per process.

## Decision

`server.py main()` calls `holder.load(args.model)` synchronously and only then calls `uvicorn.run(app, ...)`. The FastAPI `lifespan` hook is a deliberate no-op ("Model is loaded before uvicorn starts"). `--workers` defaults to 1, and QUICKSTART says to "keep at 1 for MLX". `app = create_app()` is also built at module import so `uvicorn server:app` style usage is possible (comment in server.py).

## Consequences

### Positive

- The server never accepts traffic with no model, so the first request doesn't pay load time.
- Simple mental model: one process = one model = one GPU context.

### Negative

- The `/health` endpoint can't report a "loading" state in practice, because the port isn't open until loading finishes. The 503 "Model not loaded yet" branches in routes.py only fire if the app is served some other way (e.g. `uvicorn server:app`, which skips `main()`).
- Inferred, not verified: `uvicorn.run()` with an app object rather than an import string can't start multiple workers, so `--workers N>1` probably fails or is ignored (A-005).
- Running `uvicorn server:app` directly starts a server with no model loaded and no way to load one.

## Alternatives considered

- Lazy load inside the FastAPI lifespan hook (the hook exists but is empty).
- Multiple workers, each with its own model copy. Rejected in docs ("keep at 1 for MLX").

## Evidence

- server.py (main, parse_args, module-level app)
- mlx_server/app.py (lifespan)
- QUICKSTART.md (Server options table)
- images/screen.png, images/emulatingAzureOpenAICodex5.3.png (load-time logs)
