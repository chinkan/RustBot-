# ADR-0079: Fit the local fallback request to the qwen4 context

- **Status:** Proposed
- **Date:** 2026-12-14
- **Product lock:** Kan said "Go" at 02:28 HKT on 2026-12-14 in the Product Owner chat, after the Product Owner asked whether to shrink the prompt and reduce tools. RustFox Product Owner then agreed grill rounds 1 to 3, including Q7 as corrected by Product and Q10. This draft is for Product review. It is not an implementation GO, not a land, merge, tag, deploy, official WSL reinstall, or official-config change.
- **Does not change:** Official config, model, fallback chain, `context_window`, or `max_tokens`. It does not raise the Ollama context.
- **Out of scope:** The OpenCode validation 400 and the OpenRouter 402 with 0 credits seen on the 02:00 HKT arXiv schedule. Those stay separate unless a later check shows that qwen4 can fit and the schedule still fails because of them.

## Context

On 2026-12-14 the official WSL trial build was combo `dba3dca6`. At 02:00 HKT the schedule "每日02:00 HKT arXiv 論文摘要" failed. The first OpenCode call with 171 tools completed. The next OpenCode call returned validation 400. OpenRouter returned 402 because credits were 0. The fallback `ollama/qwen4` then started with 171 tools and, about 65 seconds later, returned 400: `the prompt is longer than the context length currently available to the model`. Ollama loaded that chat with `n_ctx = 49152`.

The assembly log still recorded `context_window=512000`. The official OpenCode provider does not set `context_window`, so it uses the default 512000. The official Ollama provider sets `context_window = 49152`. The loop prepares messages once with the primary model window. Fallback then sends that same prepared prompt and the same tool definitions to `ollama/qwen4`.

`estimate_tokens` counts message content and tool-call arguments. It does not count tool schemas. A message budget of about 12,000 to 21,000 tokens can therefore look small while 171 tool schemas still push the qwen4 request past 49152.

Smaller qwen4 calls with 8 or 10 tools have completed, in about one minute. Slowness is not the failure. The rejected request is too large for the context that is actually available.

## Decision

### 1. Only the request sent to `ollama/qwen4`

Shrink only the request that is actually sent to `ollama/qwen4`. OpenCode and OpenRouter keep the tools they send today. The model chain does not change. This applies to scheduled runs and interactive turns whenever that request is sent to `ollama/qwen4`.

### 2. Budget uses the real qwen4 window and includes tool schemas

For that request, count message content and tool schemas together. Compare the total with the qwen4 provider window, 49152, not with 512000.

Reserve the request `max_tokens` inside that window, because the reply occupies context. The official Ollama provider does not set `max_tokens`, and the code default is 4096. The prompt plus tool schemas must then fit in about 45056 tokens. This ADR does not change `max_tokens` or `context_window`.

### 3. Shorten descriptions before anything else

If the counted request is over that budget, shorten tool schema descriptions first. Keep every tool name and its parameter structure, so the model can still call the tool.

If, after that shortening, the request with all tools fits, send all tools.

### 4. Compact conversation only if it is still over

If it is still over after shortening descriptions, compact conversation content against the same budget. Do not drop tool names or parameter structure to do this.

### 5. Send all tools whenever they fit

The list below is not a reduced send list. Whenever the request with all tools fits the budget, send all tools.

Do not decide which tools to keep by matching hardcoded sentences. Do not omit MCP tools that have not been called in order to make the request fit.

Earlier discussion named tools that should stay available: tools already called in this run, basic file read, file write, and terminal tools, `read_skill_file`, `read_agent_file`, and a bot or persona tool whitelist when one exists. That naming is not a reduced send list, and it does not authorize sending only those tools.

The schedule has no tool list. Its first step may need an MCP tool that has not been called yet and is not on a whitelist. If, after shortening descriptions and compacting conversation, the request still does not fit, and it would fit only by not sending MCP tools that have not been called, do not send that reduced tool set. Do not treat that as success.

### 6. If it still does not fit, stop and say so

Do not send the oversized request and wait for the context 400. Stop. The scheduled-task failure notice and the interactive reply both show the same meaning: the local fallback prompt is still too large, so it was not sent. Do not leave that only in the log.

## Consequences

- A qwen4 fallback can keep all 171 tools when shortened descriptions, and conversation compaction if needed, make the counted request fit in the reserved budget.
- A qwen4 fallback that still cannot fit with all tools stops with a visible sentence, instead of a context 400 after about one minute.
- OpenCode validation 400 and OpenRouter 402 are unchanged by this ADR.
- No official setting changes, and the Ollama context stays 49152.
