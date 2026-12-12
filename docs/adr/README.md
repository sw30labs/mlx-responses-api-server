# Architecture Decision Records

Retrospective ADRs for **mlx-responses-api-server**, written 2026-12-12 from a full read of the default branch at commit 1feee99 (all source, tests, docs, images and git history).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence. When the reason behind a decision is inferred rather than stated in the repo, the ADR says so, and the inference is logged in [../assumptions.md](../assumptions.md).

| # | Title | Status |
|---|---|---|
| [0001](0001-local-openai-compatible-server-on-mlx.md) | Local OpenAI-compatible inference server on MLX, FastAPI and Uvicorn | Accepted (retrospective) |
| [0002](0002-single-process-model-preloaded-before-serving.md) | Single process, model loaded before the server starts | Accepted (retrospective) |
| [0003](0003-one-global-model-holder-model-field-echoed.md) | One global model per process; the request's model field is echoed, not routed | Accepted (retrospective) |
| [0004](0004-global-asyncio-lock-serialises-inference.md) | Serialise all inference behind one asyncio lock | Accepted (retrospective) |
| [0005](0005-emulate-multiple-provider-apis-on-one-server.md) | Emulate several provider APIs on one server (OpenAI Chat and Responses, Azure OpenAI, Anthropic Messages) | Accepted (retrospective) |
| [0006](0006-in-memory-responses-conversation-store-with-ttl-and-archive.md) | Server-side Responses conversation state in memory, with TTL, cap and JSON archiving | Accepted (retrospective) |
| [0007](0007-tool-calling-via-chat-template-and-output-parsing.md) | Tool calling via the tokenizer chat template plus multi-format output parsing | Accepted (retrospective) |
| [0008](0008-buffer-streaming-output-when-tools-are-present.md) | Buffer the whole streamed output when tools are provided | Accepted (retrospective) |
| [0009](0009-strip-reasoning-output-think-tags-and-channels.md) | Strip reasoning output (think tags and GPT-OSS channels) before returning text | Accepted (retrospective) |
| [0010](0010-permissive-request-validation-and-content-normalisation.md) | Permissive request validation: ignore unknown fields, normalise content shapes | Accepted (retrospective) |
| [0011](0011-no-authentication-open-cors-localhost-default.md) | No authentication, open CORS, localhost bind by default | Accepted (retrospective) |
| [0012](0012-live-server-integration-tests-without-ci.md) | Integration tests against a running server, with lenient pass criteria and no CI | Accepted (retrospective) |
| [0013](0013-refactor-monolith-into-mlx-server-package.md) | Split the monolithic server.py into the mlx_server package | Accepted (retrospective) |
| [0014](0014-minimum-version-dependency-constraints.md) | Lower-bound-only dependency constraints | Accepted (retrospective) |
