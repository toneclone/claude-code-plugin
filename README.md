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
```

For other platforms and install options, see [toneclone.ai/cli](https://toneclone.ai/cli/).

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

## Data and privacy

The plugin itself runs no local code. It adds one skill, one `/write` command, and a connection to ToneClone's hosted MCP server at `https://mcp.toneclone.ai/mcp`, which you sign in to with OAuth through `/mcp`.

When Claude calls a ToneClone tool, it sends that server only the inputs for that call (for example your brief, the message you're replying to, or the text to rewrite, plus the persona to use), and the server returns drafts in your voice. ToneClone doesn't receive your conversation history. Generating a draft doesn't save it: ToneClone saves personas, writing samples, Knowledge Cards, recipes or drafts to your ToneClone account only when you ask Claude to, and keeps them until you delete them or your account. To write, ToneClone sends the request to AI model providers that work on its behalf and don't train on it, and it keeps request logs for 90 days for debugging and support. It doesn't send, post or publish anything on your behalf. See the [privacy policy](https://toneclone.ai/privacy/) for details on retention and deletion.

The plugin sends nothing anywhere else. The optional CLI mentioned above is a separate install that you run yourself.

## Links

- [toneclone.ai](https://toneclone.ai) — Create account, manage personas
- [app.toneclone.ai](https://app.toneclone.ai) — Full web interface
- [toneclone.ai/mcp](https://toneclone.ai/mcp/) — MCP setup for other clients
- [github.com/toneclone/cli](https://github.com/toneclone/cli) — CLI source and manual install
