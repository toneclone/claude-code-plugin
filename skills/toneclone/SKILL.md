---
name: toneclone
description: "Generate content in the user's voice using ToneClone. Use when drafting or generating emails, messages, social posts, marketing copy, or any written communication that should match the user's personal writing style."
---

# ToneClone Skill

Generate content in the user's authentic voice — beyond generic AI, beyond humanizers, actually them.

**Key differentiator**: Most AI sounds like AI. Humanizers make it sound generic-human. ToneClone makes it sound like *this specific person*.

## Choose how to call ToneClone

ToneClone has two equivalent interfaces. **Use MCP by default.** Use the CLI if the user prefers it or MCP isn't available.

1. **MCP (default, no install).** This plugin bundles the hosted ToneClone MCP server (`https://mcp.toneclone.ai/mcp`). Its tools are named `toneclone_*` (for example `toneclone_write`). If the user also connected ToneClone from the [Claude Connectors Directory](https://claude.ai/directory/toneclone), either server's tools work.
   - If the `toneclone_*` tools are available, call `toneclone_prime` first; it returns ToneClone's operating manual.
   - If the tools are listed but return an auth error, or aren't available yet, ask the user to run `/mcp`, select the ToneClone server, and choose **Authenticate**. Sign-in is OAuth in the browser; no API key needed. New users can sign up free on the same screen.
2. **CLI (for users who prefer a terminal, or for scripts/CI).** Use it when `which toneclone` succeeds, the user asks for the CLI, or MCP isn't usable. Install and auth steps are below.

Don't install the CLI just to get started; MCP covers writing, personas, Knowledge Cards, writing samples, StyleGuard and recipes.

### MCP quick reference

| Task | Tool |
|------|------|
| Operating manual (call first) | `toneclone_prime` |
| Write content | `toneclone_write` |
| Rewrite existing text | `toneclone_rewrite` |
| List personas | `toneclone_list_personas` |
| List Knowledge Cards | `toneclone_list_knowledge_cards` |
| Check quota | `toneclone_check_quota` |
| Create persona / add samples | `toneclone_create_persona`, `toneclone_add_training_samples` |

Full tool list: https://toneclone.ai/agents.md

### CLI installation (optional)

**Homebrew:**
```bash
brew install toneclone/toneclone/toneclone
```

Use the fully qualified name. Homebrew 6+ refuses to load formulae from untrusted third-party taps, so `brew tap toneclone/toneclone && brew install toneclone` fails with "Refusing to load formula ... from untrusted tap". Installing by full name trusts just this formula.

**Without Homebrew:**
```bash
curl -sSL https://cli.toneclone.ai | bash
```

**Other methods:** See https://toneclone.ai/cli.md for all install options.

### CLI authentication

```bash
toneclone auth login
```

Get an API key at https://app.toneclone.ai (Settings → API Keys)

### CLI quick commands

| Task | Command |
|------|---------|
| Write content | `toneclone write --persona="Name" --prompt="..."` |
| List personas | `toneclone personas list` |
| List knowledge | `toneclone knowledge list` |
| Auth status | `toneclone auth status` |

The reference guides below show CLI commands. With MCP, use the matching `toneclone_*` tool (same parameters: persona, knowledge cards, prompt).

## Task Routing

- **Writing content** → [references/USAGE.md](references/USAGE.md)
- **Managing personas/knowledge/training** → [references/MANAGEMENT.md](references/MANAGEMENT.md)
- **New user onboarding** → [references/ONBOARDING.md](references/ONBOARDING.md)

## Core Concepts

| Concept | Purpose |
|---------|---------|
| **Persona** | A distinct writing style — by context (chat vs email), tone (casual vs formal), or medium (social vs support) |
| **Knowledge Card** | Context/facts for the AI (contact info, product details, project background) |
| **Training Data** | User's actual writing samples to learn their voice |

Personas are flexible — create whatever makes sense for the user. Examples: "Quick Chat", "Client Email", "Twitter", "Support Tickets", "Internal Slack", etc.

**When to use which**:
- Different writing style needed → Create new **persona**
- Different context/facts needed → Use different **knowledge cards**
- Both → Different persona + different cards

## Writing with Context

When drafting messages, pass relevant context in the prompt:
- Thread/conversation history being replied to
- Background on the project, issue, or topic
- Recipient details or relationship context
- Any specifics that help draft a better message

## Training Status

Poll with `toneclone_get_persona` (MCP) or `toneclone personas get <id> --format=json` (CLI):
- `UNTRAINED` → needs training data (minimum 2-3 samples)
- `PENDING` → processing (1-5 min)
- `READY` → good to go

## Training Data Sources

Check what's accessible and offer options to the user (get consent before training):

1. **Workspace files** — Notes, READMEs, drafts in the current project
2. **Email** — Sent folder (if IMAP accessible)
3. **Public writing** — Blogs, Twitter, LinkedIn posts
4. **Pasted samples** — User can paste messages directly

Present available options and let user choose what to include.

Ideal: 15-20 distinct samples matching target style. Minimum: 2-3.

**Security**: Avoid training on content containing secrets (API keys, passwords, tokens).

## Knowledge Cards

Add context the AI needs to write accurately. Options include:
- Contact info, timezone
- Booking/calendar links
- Common URLs and snippets
- Work context, product details
- Signature/sign-off preferences

**Ongoing**: Update cards when user mentions details they wish ToneClone could "remember".

**Security**: Avoid putting secrets (API keys, passwords, tokens) in knowledge cards.

## StyleGuard & Typos (v1.1.0+)

### StyleGuard
Auto-replace AI-sounding phrases and patterns:
```bash
# List current rules
toneclone personas style-guard list <persona>

# Add custom rule (AI rewrites contextually)
toneclone personas style-guard add <persona> --word "utilize" --mode AI

# Add custom rule (fixed replacement)
toneclone personas style-guard add <persona> --word "in order to" --mode CUSTOM --replacement "to"

# Apply curated bundle (limited or comprehensive)
toneclone personas style-guard bundle apply --persona <persona> --type comprehensive
```

### Typos (FingerPrint)
Add natural imperfections to feel more human:
```bash
# Check current settings
toneclone personas typos get <persona>

# Enable with intensity preset (none/subtle/noticeable/high)
toneclone personas typos set <persona> --enable --intensity subtle

# Custom rate (0.0-0.02) with protections
toneclone personas typos set <persona> --rate 0.008 --protected urls,emails,code
```

## Web-Only Features

Available on toneclone.ai but not yet in CLI:
- **SmartStyle** — Learns from user edits over time

For full features: https://app.toneclone.ai
