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
| ⭐ **Stars** | 158.0k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [16.1k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.1 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
<sub>2026-12-03 · today</sub>

> **What's changed**
> - Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console
> - Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections in organizations managed in Anthropic's Enterprise Admin Console
> - Added identity provider sign-in for an Amazon Bedrock proxy in Enterprise Admin Console organizations: run `/login`, once an admin has registered the `/gateway-sign-in/callback` address
> - Added rows to `/status` for organizations managed in Anthropic's Enterprise Admin Console: the AWS profile they chose, and how their sign-in relates to your own `ANTHROPIC_BASE_URL`
> - Added answering an in-process agent teammate's permission prompt from Remote Control
> …

### [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
<sub>2026-12-03 · yesterday</sub>

> **What's changed**
> - Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans
> - Added Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color` arguments; in these and the `/plugin` and `/config` menus, Enter runs what you typed unless you arrow to a row
> - Added click to view: in fullscreen outside VS Code, in a git repository and a window 110 columns or wider, click a file path in a reply or tool row to see the file beside the chat, at the line named
> - Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands
> - Added a way to finish signing in to your organization's gateway through its identity provider from `/login`, over SSH or on Linux with no display
> …

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
<sub>2026-12-01 · 2d ago</sub>

> **What's changed**
> - Added a search box to `/model` when the list has more than 25 models, matching names and model IDs; press ↓ for `s` and number keys (anthropics/claude-code#99239) (anthropics/claude-code#107237)
> - Windows: Added `/desktop` and `claude --desktop` on Arm computers
> - Added an Auto-compact window row to `/config` to see and change the size that `/autocompact` sets
> - Self-hosted runner: Added `--health-host 127.0.0.1` to the orchestrator, for its health and metrics pages
> - Added `placement: "full"` and `Client` `autoFocus` so a mod's pane can fill the terminal in fullscreen mode until you press Esc, with its `Client` taking keys from the start
> …

### [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)
<sub>2026-11-30 · 3d ago</sub>

> **What's changed**
> - Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch
> - Added the ability for Claude to stop one running agent of a workflow while the others continue
> - Gateway: Added `error.details.error_code: spend_limit_reached` to the 429 for a user's reached spend limit
> - Added `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1` to stop a slow PowerShell parser before its retry starts, so the two don't run together
> - Added a notice when a held message from another session expires unanswered
> …

### [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332)
<sub>2026-11-25 · 9d ago</sub>

> **What's changed**
> - Added skills from MCP servers (beta). They show as `server:skill` in the `/` menu; other skills keep their names
> - Added a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell commands as it loads; on 2.1.331 and older, a settings file naming it opens a dialog at start
> - Added "Always deliver" to the prompt for held messages from other sessions
> - Added a footer line that stays while a flagged message has your session on a different model, until you pick one with `/model`
> - Added an OpenTelemetry `assistant_response` event for text Claude sends through SendUserMessage or Cowork's message tool, when response logging is on
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/310ef75bcc816862fb61543c309ac7a5ebdb15eb) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/291c1fc012bc8f9bc4845ce408e401bff8b05dbf) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/5ea104661c71a65e71c94a8f9b7bb99d23d7157d) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/031b99127653fc5d0d5b1922c0c960af7d6a401c) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b4a9b2329255fd47b453ef89cae5ac868869ba99) | actions-user |
| 2026-12-03 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/d0f20d0b76d8bf6deb20e466812da7cc7190ab27) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/849153ff2bcbb688142c5a78815f05a7cfbe4ea0) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ca1f73d610fbbe20ed4f8daea60423f2f219367e) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/5e9fcfbca4d01a8926895cd9c4173b3e3eaa9bab) | actions-user |
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7fe0b3367144a0b02429ac7240d2afd557b265a5) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
