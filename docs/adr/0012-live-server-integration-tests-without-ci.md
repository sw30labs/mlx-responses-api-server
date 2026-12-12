# ADR-0012: Integration tests against a running server, with lenient pass criteria and no CI

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Behaviour depends heavily on the loaded model, and MLX needs Apple Silicon, which hosted CI runners for this repo don't provide (no CI config exists).

## Decision

Tests are standalone scripts, not pytest suites, run manually against a live server.

- `tests/test_server.py` uses the OpenAI SDK plus urllib and runs 15 checks across Chat, Responses, tools, multi-turn, Anthropic and Azure.
- `tests/test_anthropic.py` runs 22 core checks plus optional SDK (4) and LangChain/LangGraph (10) checks, with a "compatibility score".

Tool tests pass even when the model answers in plain text ("some models don't support tools natively"). Many Anthropic checks report spec deviations as warnings. The README's tested-models table records manual runs of `test_server.py` across 8 models.

## Consequences

### Positive

- Exercises real models end-to-end through real client SDKs.
- The Anthropic suite doubles as a compatibility checklist for downstream tools.

### Negative

- No unit tests for the pure-Python parsers (tool_parsing, postprocess, StreamFilter, conversation store). These could be tested without MLX and are where regressions happened (see the ADR-0007 fix commits).
- Lenient criteria can mask regressions, e.g. tool calling silently degrading to text, or ADR-0009's buffered streaming.
- Docs drift: QUICKSTART says `python test_server.py` and "seven checks", but the file is now in `tests/` and has 15. tests/README_anthropic_test.md references `images/anthropictest.png` relative to `tests/`, which doesn't exist there.

## Alternatives considered

- pytest unit tests with a fake tokenizer and model for the parsing layers (not present).

## Evidence

- tests/test_server.py
- tests/test_anthropic.py
- tests/README_anthropic_test.md
- tests/requirements_anthropic_test.txt
- README.md (Tested models)
- QUICKSTART.md (§4)
- commits 8894a56, 1feee99
