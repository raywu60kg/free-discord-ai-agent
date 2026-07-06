# Cloudflare Workers Notes

Prefer current Cloudflare documentation, Workers types, and Wrangler schema when generating code. Cloudflare APIs change; retrieve or inspect current references when precision matters.

## Worker And Durable Object

The public Worker should route operational requests to the Durable Object. The Durable Object should own:

- Gateway WebSocket.
- Heartbeat timer.
- Reconnect timer.
- Connect promise guard.
- Sequence number.
- Session id.
- Resume Gateway URL.
- Bot user id and username.

Use `ctx.waitUntil()` for background work after returning operational responses.

## Config

For a new project, prefer `wrangler.jsonc` if it supports all needed fields in the current Wrangler version. If the user has an existing TOML project, follow that project style.

The config needs:

- Worker name.
- Main entrypoint.
- Current compatibility date.
- `nodejs_compat` only if dependencies require it.
- Durable Object binding for the Gateway owner.
- Durable Object migration.
- Cron trigger when scheduled tasks are included.
- Workers AI binding for the default model.
- Observability enabled.

## Secrets

Use Cloudflare secrets for sensitive values:

```sh
npx wrangler secret put DC_BOT_TOKEN
npx wrangler secret put DC_APPLICATION_ID
```

Optional extensions may add more secrets. Never place secret values in source, config, README examples, tests, or logs.

## Scheduled Maintenance

If the template includes scheduled tasks, add a cron trigger that calls the Durable Object tick path. The tick should:

- Ensure the Gateway connection is alive.
- Process due scheduled tasks.
- Avoid long blocking work in the request path.

## Observability

Enable Workers observability and use structured logs for useful events:

- Gateway connection lifecycle.
- Message selection and reply phases.
- AI call duration and fallback reason.
- Tool call name, duration, and sanitized result summary.

Do not log raw tokens, API keys, or unbounded user content.
