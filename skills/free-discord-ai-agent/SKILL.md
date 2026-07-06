---
name: free-discord-ai-agent
description: Build a free, powerful, self-hosted Discord AI chatbot on Cloudflare Workers. Use this whenever the user wants to create a Discord AI bot, Discord chatbot, Cloudflare Workers bot, Durable Object Gateway bot, self-hosted Discord agent, or a free chatbot that can run on Cloudflare, even if they do not mention every technology by name.
---

# Free Discord AI Agent

Help users build a free, powerful, self-hosted Discord AI chatbot on Cloudflare Workers.

This skill is for generating or adapting a real TypeScript project, not just writing a tutorial. The default architecture uses a Cloudflare Durable Object to own the Discord Gateway WebSocket and Cloudflare Workers AI to produce concise chat replies.

## Start Here

First decide whether the user wants:

1. A new project template.
2. Changes added to an existing Workers project.
3. A design review of their current Discord bot architecture.

For new projects, create a complete runnable TypeScript Workers app with docs, tests, and deployment instructions. For existing projects, preserve the repo's current style and add only the pieces required for the Discord agent.

## Required Architecture

Use this shape unless the user explicitly asks for a different runtime:

- A public Worker routes operational requests to one named Durable Object instance, such as `env.DC_GATEWAY.idFromName("discord-gateway")` or `env.DC_GATEWAY.getByName("discord-gateway")` depending on the current Workers API and project style.
- The Durable Object owns the Discord Gateway WebSocket, heartbeat timer, reconnect timer, session id, resume gateway URL, sequence number, and bot user id.
- The Worker exposes only operational routes needed to start and maintain the bot, such as a start route and a cron tick route. Do not add public debug routes by default.
- Discord messages are processed only when the bot is mentioned, and bot/self messages are ignored.
- Replies are sent through Discord REST with `allowed_mentions: { parse: [] }`.
- Thread context is collected and capped before it is sent to the model.
- The AI layer is separate from Discord transport code.
- Tool definitions and tool executors live in focused files under `src/tools/`.

Read these references as needed:

- `references/architecture.md` for the end-to-end data flow.
- `references/template-spec.md` for the generated project shape.
- `references/discord-app-setup.md` for Discord Developer Portal app, bot, intent, and invite setup.
- `references/discord-gateway.md` for Gateway behavior and Discord REST rules.
- `references/cloudflare-workers.md` for Workers, Durable Objects, cron, and config rules.
- `references/tools-and-extensions.md` for tool registry, memory, tasks, URL summaries, image generation, and code execution.

## Default Generated Project

For a new project, generate at least:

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

Prefer `wrangler.jsonc` for new projects when the current Wrangler schema supports the needed bindings. If the user's project already uses TOML, follow the existing style.

Use scripts equivalent to:

```json
{
  "dev": "wrangler dev",
  "deploy": "wrangler deploy",
  "typecheck": "tsc --noEmit",
  "test": "vitest run"
}
```

## AI Defaults

Default to Cloudflare Workers AI because it keeps the first working bot inexpensive, self-hosted on Cloudflare, and available without depending on third-party free-tier reliability. Prefer Cloudflare AI models for the core chat loop whenever they can satisfy the user's requirements.

Do not use Gemini free tier as the default chat provider. In practice it can have low availability and may return frequent 500-class errors, which makes the first-run template feel unreliable. If the user asks for Gemini, OpenAI, Anthropic, Exa, or another third-party service, add that provider as an optional extension or fallback and require secrets. Do not hardcode API keys or tokens.

## Tools

Add a tool system when the user asks for a capable agent or when the requested feature needs external actions. Keep tool output compact and safe to feed back into the model.

Recommended tool families:

- Web search.
- URL context summaries for public HTTP(S) content.
- Image generation.
- Memory tools for remembering, listing, forgetting, and clearing user memories.
- Scheduled task tools for creating, listing, and deleting future AI tasks.
- Optional code execution through Cloudflare Sandbox or another isolated runtime.

Do not include domain-specific trading demo tools in the general template.

## Safety And Operational Rules

- Never log Discord bot tokens, AI keys, or user secrets.
- Do not commit `.env` files or secret values.
- Use Cloudflare secrets for `DC_BOT_TOKEN` and `DC_APPLICATION_ID`.
- Use Workers observability and structured logs for diagnostics instead of public debug endpoints.
- Avoid expensive work directly inside Gateway event handling; use `ctx.waitUntil`, queues, cooldowns, or scheduled processing when appropriate.
- Do not assume Durable Object in-memory state survives restart. Persist deliberately when restart recovery matters.
- Avoid opening multiple Gateway connections for the same bot token. If scaling to many guilds, design Discord sharding explicitly.

## Verification

After implementing a generated project or adapting an existing one, run:

```sh
npm run typecheck
npm test
```

Also inspect the output for these acceptance criteria:

- The Gateway owner is a Durable Object, not a stateless Worker request.
- The generated app has no public debug endpoint by default.
- Discord replies cannot accidentally mention users, roles, or channels.
- Secrets are documented as Cloudflare secrets, not source files.
- Tool definitions, tool execution, and tool formatting are separated.
- No generic template code depends on trading or finance sample APIs.
