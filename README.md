# Free Discord AI Agent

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
skills/
└── free-discord-ai-agent/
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

## Install With Codex

This repo is structured like `obra/superpowers`: the repo root is the plugin package, and `.agents/plugins/marketplace.json` exposes it as a marketplace source.

From Codex CLI, add this repo as a marketplace source after publishing it to GitHub:

```sh
codex plugin marketplace add <github-owner>/free-discord-ai-agent
```

For local development before publishing, add the local repo root:

```sh
codex plugin marketplace add /Users/k/projects/free-discord-ai-agent
```

Then open Codex, run `/plugins`, choose the Free Discord AI Agent marketplace, and install `free-discord-ai-agent`.

## Install With Claude Code

Claude Code can use the `.claude-plugin/plugin.json` manifest. After publishing this repo, add it through Claude Code's plugin marketplace flow for GitHub-backed plugins, then install `free-discord-ai-agent`.

For local experimentation, copy the skill folder into your Claude skills directory:

```sh
mkdir -p ~/.claude/skills && rsync -a --delete ./skills/free-discord-ai-agent/ ~/.claude/skills/free-discord-ai-agent/
```

Restart Claude Code after local skill installation.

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
