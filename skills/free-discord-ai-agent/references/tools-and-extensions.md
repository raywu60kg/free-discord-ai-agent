# Tools And Extensions

Use tools to make the chatbot useful without turning the Gateway handler into a large, tangled file.

## Tool Shape

Each tool should have:

- A function definition/schema shown to the model.
- Argument extraction and validation from the tool call.
- An executor that returns structured data.
- A formatter that turns structured data into compact model-readable text.

Recommended layout:

```text
src/tools/
├── types.ts
├── index.ts
├── web-search.ts
├── url-context-summary.ts
├── image-generation.ts
├── memory.ts
├── tasks.ts
└── code-execution.ts
```

`src/tools/index.ts` should export tool definitions and dispatch execution by resolved tool name. Keep dispatch explicit so unsupported tool calls fail safely.

## Tool Loop

The AI orchestration should:

- Send available tool definitions only when tools are enabled for this run.
- Limit tool-call iterations.
- Retry once without tools or with stricter instructions when the model returns malformed tool calls.
- Format tool results compactly before feeding them back to the model.
- Produce a final normalized reply even when a tool fails.

## Web Search

Recommended provider: Exa Search API. This mirrors the reference implementation's `web_search` tool and works well for current facts, news, schedules, scores, prices, and sourced public web information.

Implementation guidance:

- Use a secret named `EXA_API_KEY`.
- Call `https://api.exa.ai/search` with `type: "auto"`, a small result count such as 5, highlights enabled, and bounded text extraction.
- Return compact results with `title`, `url`, and `snippet`. Include published date, summary, highlights, and short text excerpts when available.
- Dedupe by URL and cap final results before feeding them back to the model.
- Use web search only when the user asks for current, external, or unknown information. Avoid dumping full pages into the model.

## URL Context Summary

Recommended provider: Google Gemini via `@google/genai`. This mirrors the reference implementation's `summarize_url` tool. Use Gemini URL Context for public HTTP(S) resources and Gemini video input for public YouTube links.

Implementation guidance:

- Use a secret named `GEMINI_API_KEY`.
- Use a low-cost fast model for summaries, such as `gemini-3.1-flash-lite` when available.
- For public YouTube URLs, call Gemini with `fileData.fileUri` and `mimeType: "video/*"`.
- For other public HTTP(S) URLs, call Gemini with the URL Context tool enabled.
- Require URL retrieval metadata to show success before trusting the summary. If retrieval fails, return a tool error and tell the model not to summarize from memory.
- Support public webpages, PDFs, images, JSON, text, and other provider-supported URL types.
- Fail clearly for private, unlisted, login-protected, paywalled, unsafe, unsupported, or inaccessible URLs.

## Image Generation

Image generation tools should return file bytes, content type, and filename. Discord sending code should attach the file through REST. Keep generated file size bounded and report failures as normal tool errors.

## Memory Tools

Memory tools should support:

- Remembering a concise user preference or fact.
- Listing memories for the current user.
- Forgetting one memory by id.
- Clearing memories only after careful user intent.

Scope memories by user id and avoid cross-user leakage. Store durable memory in Durable Object storage or another explicit storage binding.

## Scheduled Tasks

Scheduled task tools should support creating, listing, and deleting future tasks. Creating and deleting tasks should use a confirmation flow so the bot does not mutate schedules from an ambiguous model prediction.

A due task runner should be triggered by cron and should run with read-only context unless the user explicitly designed recurring mutation tools.

## Code Execution

Recommended provider: Cloudflare Sandbox via `@cloudflare/sandbox`. This mirrors the reference implementation's `execute_code` and `reset_code_session` tools. Code execution is an optional advanced extension; never make it part of the base template unless the user asks for it.

Implementation guidance:

- Add `@cloudflare/sandbox` and configure a `CODE_SANDBOX` binding plus the required container/Durable Object setup for the current Sandbox SDK.
- Use `getSandbox(env.CODE_SANDBOX, sandboxId)` from the Worker or Durable Object integration layer.
- Scope sandbox ids by Discord guild and user, for example `code-guild-<guildId>-user-<userId>` or `code-dm-user-<userId>`.
- Support only explicitly allowed languages, such as `python` and `javascript`.
- Create or reuse language-specific code contexts for warm sessions.
- Provide a reset tool that destroys the current user's sandbox session when explicitly requested.

Set strict limits:

- Execution timeout, such as 30 seconds.
- Output length and per-section truncation before returning tool output to the model.
- Session id ownership by Discord user and guild/DM scope.
- No secrets, hidden prompts, saved memories, private URLs, or internal URLs may be sent to executed code.
- Reset/destroy operations must be explicit and scoped to the requesting user.

## Exclusions

Do not include domain-specific trading, finance, or portfolio demo tools in the general free Discord chatbot template. If a user wants a domain-specific tool, add it as a separate focused tool file with explicit secrets, validation, and tests.
