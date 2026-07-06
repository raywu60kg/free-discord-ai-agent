# Discord Gateway Notes

Use Discord Gateway v10 JSON payloads.

## Required Events And Ops

Handle these op codes and events:

- Gateway op `10`: Hello. Start heartbeat using `heartbeat_interval`.
- Gateway op `1`: Heartbeat request. Send heartbeat with the latest sequence.
- Gateway op `0`: Dispatch. Update sequence and handle events such as `READY` and `MESSAGE_CREATE`.
- Gateway op `7`: Reconnect. Close and reconnect.
- Gateway op `9`: Invalid session. Clear session state and reconnect without resume when needed.
- Gateway op `11`: Heartbeat ACK. Useful for observability, but not required for the first template.

Update `sequence` whenever Discord sends `payload.s`.

## Identify And Resume

The first connection should identify with:

- Bot token.
- Intents for guild messages, direct messages, and message content when needed.
- A small presence only if the user asks for one.

When Discord provides `session_id` and `resume_gateway_url`, store them in memory and attempt resume on reconnect. Do not assume this survives Durable Object eviction unless you deliberately persist it.

## Message Handling

Reply only when:

- The author is not a bot.
- The author is not the bot itself.
- The message mentions the bot by Discord mention syntax or a clearly supported fallback.

Before sending user content to the model:

- Strip the bot mention.
- Include bounded thread context when the message is in a thread.
- Include image attachment references only if image support is implemented.

## REST Replies

Send replies through Discord REST using the bot token. Always include:

```json
{
  "allowed_mentions": { "parse": [] }
}
```

This prevents accidental pings from model output.

## Sharding

The default template uses one named Durable Object for one Gateway owner. If the user needs large-scale guild support, design sharding explicitly with one Durable Object per shard, such as `discord-gateway-shard-${shardId}`.
