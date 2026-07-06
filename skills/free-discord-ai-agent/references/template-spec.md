# Template Spec

Use this as the minimum project contract for a new generated bot.

## Files

```text
package.json
README.md
tsconfig.json
wrangler.jsonc or wrangler.toml
src/index.ts
src/discord.ts
src/ai.ts
src/tools/index.ts
src/tools/types.ts
test/discord.test.ts
```

Add more files only when a requested feature needs them, such as `src/memory.ts`, `src/tasks.ts`, `src/tools/web-search.ts`, or `src/tools/code-execution.ts`.

## Package Scripts

Include scripts for local development, deployment, typechecking, and tests:

```json
{
  "dev": "wrangler dev",
  "deploy": "wrangler deploy",
  "typecheck": "tsc --noEmit",
  "test": "vitest run"
}
```

Use TypeScript and Vitest. Use Cloudflare Workers types and Wrangler as dev dependencies.

## AI Provider Defaults

Use Cloudflare Workers AI for the default chat model. Avoid making Gemini free tier the default provider because its availability can be low and it may return frequent 500-class errors. Gemini can still be documented as an optional provider for URL summaries, image features, or user-requested provider swaps.

## Required Secrets

Document these Cloudflare secrets:

```text
DC_BOT_TOKEN
DC_APPLICATION_ID
```

`DC_APPLICATION_ID` is used as a fallback bot user id until the Gateway `READY` event provides the actual bot user id.

Optional tools may add optional secrets, such as a web search API key or a third-party AI provider key. Keep optional secrets out of the core path.

## README Requirements

The generated README should include:

- What the bot does.
- Discord Developer Portal setup.
- How to create the Discord application, copy the Application ID, create/reset the bot token, enable needed Gateway intents, and generate the bot install link.
- Required bot permissions and intents.
- How to set Cloudflare secrets.
- How to run local development.
- How to deploy.
- How scheduled tasks work if generated.
- How to add tools.

## Tests

At minimum, add tests for pure helpers:

- Mention detection ignores bot/self messages.
- Mention detection works for Discord mention syntax.
- Bot mentions are stripped before prompt construction.
- Thread context is bounded and ordered.
- Image attachments are filtered and capped if image support exists.

Do not try to unit test the full live Discord Gateway connection in the base template. Extract pure decision logic instead.
