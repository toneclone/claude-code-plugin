# ToneClone Claude Code Plugin

Generate content in your authentic voice — directly from Claude Code, trained on your actual writing style.

## Install

```
/plugin marketplace add toneclone/claude-code-plugin
/plugin install toneclone@toneclone
```

## What It Does

ToneClone trains on your writing samples and generates content that sounds like *you* — not generic AI. Use it for:

- Drafting emails and messages
- Writing social posts
- Creating marketing copy
- Any written communication in your voice

## Prerequisites

A ToneClone account is required. Sign up free at [toneclone.ai](https://toneclone.ai), or sign up while connecting (below).

## Connect

The plugin bundles the hosted ToneClone MCP server, so there's nothing else to install. After installing the plugin, run `/mcp`, select **toneclone**, and choose **Authenticate** to sign in through your browser. Claude will prompt you to do this the first time you ask it to write.

Already connected ToneClone from the [Claude Connectors Directory](https://claude.ai/directory/toneclone)? That works too.

Prefer a CLI? The skill also works with the [ToneClone CLI](https://toneclone.ai/cli/):

```
brew install toneclone/toneclone/toneclone
# or
curl -sSL https://cli.toneclone.ai | bash
```

## Usage

Once installed, just ask Claude to write something:

> "Draft a follow-up email to my client about the project timeline"

> "Write a tweet announcing our new feature"

> "Reply to this message in my casual style: [paste message]"

Or use the `/write` command directly.

Claude will automatically use your ToneClone personas and knowledge cards to generate content in your voice.

### First Time Setup

If you haven't set up ToneClone yet, Claude will walk you through:

1. Signing in to ToneClone (via `/mcp`, or the CLI if you prefer)
2. Creating your first persona
3. Adding training samples from your writing
4. Setting up knowledge cards with your context

## Links

- [toneclone.ai](https://toneclone.ai) — Create account, manage personas
- [app.toneclone.ai](https://app.toneclone.ai) — Full web interface
- [toneclone.ai/mcp](https://toneclone.ai/mcp/) — MCP setup for other clients
- [github.com/toneclone/cli](https://github.com/toneclone/cli) — CLI source and manual install
