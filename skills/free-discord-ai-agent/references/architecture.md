# Architecture

Build the bot around a single long-lived Discord Gateway owner.

## Data Flow

1. A user mentions the bot in Discord.
2. Discord sends `MESSAGE_CREATE` over the Gateway WebSocket.
3. The `DiscordGateway` Durable Object receives the event.
4. Pure Discord helpers decide whether the bot should reply.
5. The bot fetches bounded thread context when useful.
6. The AI layer builds messages for Cloudflare Workers AI and optional tools.
7. Tool calls run through a registry and return compact formatted results.
8. The final reply is normalized and sent via Discord REST.

## Boundaries

Keep these responsibilities separate:

- Gateway ownership and reconnect logic: Durable Object class.
- Discord constants, types, mention detection, thread context, and REST helpers: `src/discord.ts`.
- Prompt construction, model calls, tool loop, and fallback handling: `src/ai.ts`.
- Tool definitions and executors: `src/tools/`.
- Durable user state such as memories and scheduled tasks: Durable Object storage or dedicated modules.

## Operational Endpoints

Expose only the routes needed to operate the bot:

- A start route to ask the Durable Object to connect to Discord.
- A tick route for cron-triggered maintenance and scheduled tasks.

Use logs and Cloudflare observability for diagnostics. Do not generate public debug routes unless the user explicitly asks for a protected diagnostic surface.

## Why Durable Objects

Discord Gateway is a long-lived WebSocket connection with heartbeat, reconnect, session, and sequence state. A normal Worker request handler is stateless and may run in many isolates. A Durable Object gives the project one stable coordinator for the Gateway connection.
