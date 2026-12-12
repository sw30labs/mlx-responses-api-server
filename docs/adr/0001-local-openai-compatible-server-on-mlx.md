# ADR-0001: Local OpenAI-compatible inference server on MLX, FastAPI and Uvicorn

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Apps and agent tools written against hosted LLM APIs (OpenAI, Azure OpenAI, later Anthropic) need a model endpoint. The repo's stated goal is to serve local models on Apple Silicon as a "drop-in replacement for any app that speaks the OpenAI protocol" (README). The README badges also mark it "Privacy: Local Inference". The first real commit (3e8e5ff) already contains the FastAPI server, an integration test client and the docs.

## Decision

Build one Python process that loads an MLX model with `mlx-lm` and exposes HTTP endpoints that mimic hosted-provider APIs. Use FastAPI for routing, Pydantic v2 for request and response schemas, and Uvicorn as the ASGI server. Apple Silicon (macOS M1–M4) and Python 3.10+ are the only supported platform (README Requirements).

## Consequences

### Positive

- Existing OpenAI-SDK clients only need a `base_url` change to run locally (QUICKSTART §3).
- Prompts and outputs stay on the machine (no hosted API call in the request path).
- Small dependency surface: five runtime packages in requirements.txt.

### Negative

- Apple Silicon only. MLX doesn't run on the DGX Spark or Linux boxes, so this server can't be reused there as-is.
- Every API surface has to be emulated by hand and kept in step with the providers' evolving specs (see ADR-0005).

## Alternatives considered

- Not recorded in the repo. Obvious options would be llama.cpp server, Ollama, LM Studio, or `mlx_lm.server` (which ships with mlx-lm). Why a custom server was preferred is not stated. Inferred: it gives full control over the Responses API, tool-call parsing and reasoning stripping (see A-001).

## Evidence

- README.md (intro, Requirements, badges)
- requirements.txt
- server.py
- commit 3e8e5ff (Add server, tests, and docs for OpenAI-compatible MLX inference server)
