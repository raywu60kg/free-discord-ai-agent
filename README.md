# Free Discord AI Agent

![Free Discord AI Agent banner](assets/readme-banner.png)

A Codex/Claude-style plugin and skill for building free, powerful, self-hosted Discord AI chatbots on Cloudflare Workers.

The skill is intentionally based on a practical Discord Gateway + Durable Object architecture:

- A Cloudflare Durable Object owns the long-lived Discord Gateway WebSocket.
- A Worker exposes only operational endpoints needed to start and maintain the gateway owner.
- Cloudflare Workers AI is the default reply engine.
- Tooling is modular: web search, URL context summaries, image generation, memories, scheduled tasks, and optional code execution can be added without tangling the gateway loop.

## Layout

```text
.codex-plugin/
└── plugin.json
.claude-plugin/
└── plugin.json
.agents/
└── plugins/
    └── marketplace.json
assets/
├── app-icon.png
├── free-discord-ai-agent-small.svg
└── readme-banner.png
skills/
└── free-discord-ai-agent/
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── app-icon.png
    │   └── free-discord-ai-agent-small.svg
    ├── SKILL.md
    ├── references/
    │   ├── architecture.md
    │   ├── template-spec.md
    │   ├── discord-app-setup.md
    │   ├── discord-gateway.md
    │   ├── cloudflare-workers.md
    │   └── tools-and-extensions.md
    └── evals/
        └── evals.json
```

## Install With Codex CLI

This repo is structured like `obra/superpowers`: the repo root is the plugin package, and `.agents/plugins/marketplace.json` exposes it as a marketplace source.

Register the GitHub-backed marketplace:

```sh
codex plugin marketplace add raywu60kg/free-discord-ai-agent
```

Then open the plugin picker:

```sh
/plugins
```

Choose the `Free Discord AI Agent Dev` marketplace and install `free-discord-ai-agent`.

For local development from this checkout, register the local repo root instead:

```sh
codex plugin marketplace add /Users/k/projects/free-discord-ai-agent
```

## Install With Claude Code

Claude Code can use the `.claude-plugin/plugin.json` manifest from the same repo.

Register the marketplace:

```sh
/plugin marketplace add raywu60kg/free-discord-ai-agent
```

Install the plugin:

```sh
/plugin install free-discord-ai-agent@free-discord-ai-agent-dev
```

For local experimentation before publishing, register this checkout instead:

```sh
/plugin marketplace add /Users/k/projects/free-discord-ai-agent
```

## Local Skill Fallback

If plugin installation is not available, install the skill directly.

For Codex:

```sh
mkdir -p ~/.agents/skills && rsync -a --delete ./skills/free-discord-ai-agent/ ~/.agents/skills/free-discord-ai-agent/
```

Restart Codex after local skill installation.

## Use

Ask for a free self-hosted Discord AI bot on Cloudflare Workers, or explicitly invoke the skill as `free-discord-ai-agent` when your agent supports direct skill selection.

The generated project should avoid public debug endpoints by default, avoid domain-specific demo tools, and keep secrets out of source control.

## Distribution Notes

This package is marketplace-ready for repo-hosted Codex distribution. It is not an OpenAI-curated or Anthropic-official marketplace listing by default.
