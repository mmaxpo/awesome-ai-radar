# anthropics/claude-code

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/anthropics/claude-code)

> Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Anthropic's official agentic coding tool for the terminal |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 158.6k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [14.1k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 37.4 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
<sub>2026-12-08 · today</sub>

> **What's changed**
> - Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization
> - Added Google sign-in in `/login` for organizations that use Vertex AI and are managed in Anthropic's Enterprise Admin Console; it's used instead of your own gcloud credentials
> - Added warnings when a plugin that your organization set up can't be installed, and when `claude -p` can't save its transcript
> - Gateway: Added `managed.require_loaded_settings`, which refuses requests from people whose Claude Code hasn't loaded your organization's settings
> - Gateway: Added sign-ins, and each request's IP address and user agent, to the audit events
> …

### [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
<sub>2026-12-07 · yesterday</sub>

> **What's changed**
> - Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
> - Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
> - Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
> - Added Remote Control, `/background` and `/fork` to Code Mode
> - Added View live output to running commands in Remote Control sessions
> …

### [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
<sub>2026-12-04 · 4d ago</sub>

> **What's changed**
> - Added `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, and clickable file paths in a mod's Markdown
> - Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away
> - Added picture cards for mods: in the terminal, a `Button` can hold `Box` and `Image` elements as one control
> - Added `built_in` to the MCP server details that hooks receive: Claude Desktop sets it on its own servers, some of which run commands or control the computer
> - Added "Run in background" for a running skill in Desktop, cloud and Remote Control sessions, except on third-party providers; `background: false` in its frontmatter keeps it in the conversation
> …

### [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
<sub>2026-12-03 · 5d ago</sub>

> **What's changed**
> - Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console
> - Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections in organizations managed in Anthropic's Enterprise Admin Console
> - Added identity provider sign-in for an Amazon Bedrock proxy in Enterprise Admin Console organizations: run `/login`, once an admin has registered the `/gateway-sign-in/callback` address
> - Added rows to `/status` for organizations managed in Anthropic's Enterprise Admin Console: the AWS profile they chose, and how their sign-in relates to your own `ANTHROPIC_BASE_URL`
> - Added answering an in-process agent teammate's permission prompt from Remote Control
> …

### [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
<sub>2026-12-03 · 6d ago</sub>

> **What's changed**
> - Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans
> - Added Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color` arguments; in these and the `/plugin` and `/config` menus, Enter runs what you typed unless you arrow to a row
> - Added click to view: in fullscreen outside VS Code, in a git repository and a window 110 columns or wider, click a file path in a reply or tool row to see the file beside the chat, at the line named
> - Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands
> - Added a way to finish signing in to your organization's gateway through its identity provider from `/login`, over SSH or on Linux with no display
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/664ec216622319a56608898207b7e778390cef76) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/72f95d427cd64a04c77af2901a5ebc2329829c29) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/9e8930e722c3388d197f11016153eb404158ad40) | actions-user |
| 2026-12-09 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c068eb9daee2cfc131507abe755b05bfddd334d1) | actions-user |
| 2026-12-08 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/336c0d37e88fcd77e846340cb8bd67ab2c50405f) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ecf4236509e8f62f6fdd50bcd2faf6c967a7117f) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ca994f50bd144775a0b8c7d746843336f0503537) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/44369866a3df2e46e0643fa13d5394020ea797b0) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f536f3fbc677a337131b7cb174a858070bf26a96) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/5f59c0a50011b3ed2534803f12266e8a62fef97b) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
