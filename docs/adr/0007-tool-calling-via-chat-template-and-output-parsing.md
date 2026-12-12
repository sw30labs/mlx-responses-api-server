# ADR-0007: Tool calling via the tokenizer chat template plus multi-format output parsing

## Status

Accepted (retrospective, inferred 2026-12-12)

## Context

Local models emit tool calls as text in model-specific formats. Agent clients (OpenClaw, Azure Codex-style CLIs) need structured `tool_calls` or `function_call` items back. Tool support landed in d72f556 and was hardened over the next four commits on 2026-02-21, Pacific-time commit dates (1317b45, c4d7850, 8964fc2, c9ae11e, 4b500ac).

## Decision

- Normalise both OpenAI tool shapes (nested Chat `{type, function:{...}}` and flat Responses `{type,name,...}`) into the Chat shape and pass them to `tokenizer.apply_chat_template(tools=...)` (`normalize_tools_for_template`).
- Convert assistant `tool_calls` arguments from JSON strings to dicts for templates. Map Responses `function_call` and `function_call_output` input items to assistant tool_calls and `tool` messages.
- Template fallback chain: try with tools; then without tools; then flatten tool turns into plain text (`[Tool result]: ...`, `[Called tools: name(...)]`).
- Parse generated text with regexes: `<tool_call>` blocks (Qwen3 JSON, or Qwen3.5 XML `<function=..><parameter=..>`), then MiniMax `<prefix:tool_call>` blocks with `<invoke name=...>`, then bare `<invoke>` blocks. Each inner block is tried as JSON, then XML, then invoke. Argument values are JSON-decoded when possible, else kept as strings.
- Return `finish_reason="tool_calls"` with generated `call_<hex>` ids. Chat `tool_choice="none"` suppresses tools; other values are treated as auto.

## Consequences

### Positive

- Works across Qwen3, Qwen3.5 and MiniMax output formats without per-model configuration.
- Clients do full round-trips, verified by `test_chat_tool_results` and the screenshot of `read_file` calls over the Azure route.

### Negative

- Regex parsing is brittle. Commit history shows four successive fixes in one evening.
- Only the first `<invoke>` inside a MiniMax wrapper block is parsed (`_INVOKE_RE.search`), so several parallel invokes in one block may collapse to one call (inferred from code, A-013).
- The flatten fallback loses tool-call structure, so the model sees a lossy transcript.
- Heavy INFO-level logging of raw model output and tool arguments (file paths and contents can land in logs).
- Responses API ignores `tool_choice` (not in the schema). Only Chat honours `"none"`.

## Alternatives considered

- mlx-lm's own tool parsing or a constrained-decoding/grammar approach (not discussed).
- Per-model parser selection by config (not done; parsing is format-sniffing).

## Evidence

- mlx_server/tool_parsing.py
- mlx_server/prompt.py (normalize_tools_for_template, build_prompt, responses_input_to_messages)
- mlx_server/routes.py
- ROADMAP.md (Tool/Function Calling — Done)
- tests/test_server.py (test_chat_tool_calls, test_chat_tool_results, test_responses_tool_calls)
- images/emulatingAzureOpenAICodex5.3.png
- commits d72f556, 1317b45, c4d7850, 8964fc2, c9ae11e, 4b500ac
