# Discord App Setup

Include these steps in generated READMEs so users know how to create and install their Discord app before deploying the Worker.

Use the Discord Developer Portal and current Discord docs as the source of truth when UI labels change:

- Developer Portal: `https://discord.com/developers/applications`
- Build your first bot: `https://docs.discord.com/developers/quick-start/getting-started`
- Gateway intents: `https://docs.discord.com/developers/events/gateway#gateway-intents`

## Create The App

1. Open the Discord Developer Portal.
2. Create a new application and give it a user-facing name.
3. On the General Information page, copy the Application ID. This becomes `DC_APPLICATION_ID`.

## Create And Configure The Bot User

1. Open the app's Bot page.
2. Create or reset the bot token, then store it immediately in a password manager.
3. Set the Cloudflare secret:

```sh
npx wrangler secret put DC_BOT_TOKEN
```

4. Set the application id as a Cloudflare secret:

```sh
npx wrangler secret put DC_APPLICATION_ID
```

Never place the bot token in `.env`, source files, README examples, screenshots, logs, or git history.

## Enable Gateway Intents

For a mention-based Gateway bot, enable only the intents the generated code actually uses.

Recommended starting point:

- Server messages / guild messages.
- Direct messages if the bot should answer in DMs.
- Message Content Intent when the bot needs to read normal message text and detect mentions.

Message Content Intent is privileged. Tell users to enable it on the Bot page for development and to review Discord's privileged intent requirements before scaling or verification.

## Install The Bot In A Server

Use the app's Installation or OAuth2 page to generate an install link.

For a server-installed mention bot, use:

- Scope: `bot`.
- Optional scope: `applications.commands` only if the generated project includes slash commands.
- Bot permissions: at minimum, View Channels, Send Messages, and Read Message History. Add Attach Files if image generation sends Discord attachments.

Open the generated install link, choose a test server, and authorize the app. Test in a private development server before inviting the bot to an active community.

## Worker-Specific Notes

This Gateway-based template does not require an Interactions Endpoint URL unless the user adds slash commands or interaction webhooks. The Durable Object connects out to Discord Gateway over WebSocket, and Discord sends message events over that connection.

After secrets are set and the Worker is deployed, call the template's start route once to wake the Durable Object and connect the Gateway.
