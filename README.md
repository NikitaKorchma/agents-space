# AgentsSpace

A local control center for AI coding agents on the Mac. AgentsSpace runs the agent CLIs you
already use — Claude Code, Codex CLI and, with an API key, Gemini through Antigravity CLI — on
a task board: each task gets its own git working copy, agents plan, write, check and review
each other's work, and you approve, merge or open a pull request. Everything runs on your Mac:
the app has no server of its own and collects no telemetry. It is free.

## What it does

- **Subscriptions.** Several named sign-ins per provider: your own subscription through the
  provider's CLI, or an API key kept in the macOS Keychain. Limits are shown as they are used.
- **Tasks and working copies.** A kanban of tasks; every run works in its own git worktree, with
  changes, a guided tour of them, commits, pushes and pull requests.
- **Collaboration between models.** Author, checker and reviewer roles, a conductor that splits a
  task into subtasks, project checks before review, specialists one agent can ask.
- **Personal agents.** Read-only access to Gmail, Google Calendar, Slack, Linear, GitHub and
  Rollbar you connect, scheduled errands and side chats.
- **Workplace.** Files, terminals, a browser, PostgreSQL/MySQL/SQLite, Kubernetes, servers over
  SSH, iOS and Android devices for checking UI, an animated office, voice input and analytics.

## Install

1. Download [AgentsSpace.dmg](https://github.com/NikitaKorchma/agents-space/releases/latest/download/AgentsSpace.dmg)
   and drag AgentsSpace to Applications. The app is signed with Developer ID and notarized by
   Apple; it updates itself from [the releases](https://github.com/NikitaKorchma/agents-space/releases)
   of this repository (Settings → Application).
2. Install at least one agent CLI. On the first start the app shows what it found and how to
   install the rest:

   | Program | Needed for | Install |
   |---|---|---|
   | Claude Code | Claude agents | `npm install -g @anthropic-ai/claude-code` |
   | Codex CLI | Codex agents | `npm install -g @openai/codex` |
   | Git | working copies | `xcode-select --install` |
   | Node.js / npx | MCP servers | `brew install node` |
   | GitHub CLI (optional) | pull requests, link previews | `brew install gh` |
   | Antigravity CLI (optional) | Gemini agents | from Google |

3. Add a subscription in Settings → Subscriptions:
   - **Claude** and **Codex** — sign in with your own subscription (the CLI's own sign-in opens in
     Terminal) or with an API key;
   - **Gemini** — with an API key from Google AI Studio.

Requirements: macOS 12 or newer, Apple silicon or Intel.

Every agent runs under your own account with the provider, through the provider's unmodified
CLI; AgentsSpace never sees or stores the CLIs' credentials. Usage is billed by the provider to
you, under the provider's terms.

## Privacy

No telemetry, no accounts, no server of ours. The app talks to the internet only through the
agent CLIs, the integrations you connect, phone notifications through Apple, and two checks you
can turn off. The full list is in [PRIVACY.md](https://github.com/NikitaKorchma/agents-space/blob/main/PRIVACY.md).

## Security

Report vulnerabilities privately, as [SECURITY.md](https://github.com/NikitaKorchma/agents-space/blob/main/SECURITY.md)
describes; it also explains how updates are checked before they are installed.

## About this repository

It holds the app's releases and these documents only. The «Source code» archives GitHub attaches
to every release contain just these documents, not the app's code.

Claude and Claude Code are trademarks of Anthropic; Codex and ChatGPT of OpenAI; Gemini and
Antigravity of Google. AgentsSpace is an independent project, not affiliated with or endorsed by
them; it launches their command-line tools that you install.
