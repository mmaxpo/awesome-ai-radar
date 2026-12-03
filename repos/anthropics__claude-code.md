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
| ⭐ **Stars** | 157.9k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [16.1k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 37.4 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
<sub>2026-12-03 · today</sub>

> **What's changed**
> - Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans
> - Added Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color` arguments; in these and the `/plugin` and `/config` menus, Enter runs what you typed unless you arrow to a row
> - Added click to view: in fullscreen outside VS Code, in a git repository and a window 110 columns or wider, click a file path in a reply or tool row to see the file beside the chat, at the line named
> - Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands
> - Added a way to finish signing in to your organization's gateway through its identity provider from `/login`, over SSH or on Linux with no display
> …

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
<sub>2026-12-01 · yesterday</sub>

> **What's changed**
> - Added a search box to `/model` when the list has more than 25 models, matching names and model IDs; press ↓ for `s` and number keys (anthropics/claude-code#99239) (anthropics/claude-code#107237)
> - Windows: Added `/desktop` and `claude --desktop` on Arm computers
> - Added an Auto-compact window row to `/config` to see and change the size that `/autocompact` sets
> - Self-hosted runner: Added `--health-host 127.0.0.1` to the orchestrator, for its health and metrics pages
> - Added `placement: "full"` and `Client` `autoFocus` so a mod's pane can fill the terminal in fullscreen mode until you press Esc, with its `Client` taking keys from the start
> …

### [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)
<sub>2026-11-30 · 2d ago</sub>

> **What's changed**
> - Added REVIEW.md support to `/code-review`: local reviews now follow the root REVIEW.md on your repository's default branch
> - Added the ability for Claude to stop one running agent of a workflow while the others continue
> - Gateway: Added `error.details.error_code: spend_limit_reached` to the 429 for a user's reached spend limit
> - Added `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1` to stop a slow PowerShell parser before its retry starts, so the two don't run together
> - Added a notice when a held message from another session expires unanswered
> …

### [v2.1.332](https://github.com/anthropics/claude-code/releases/tag/v2.1.332)
<sub>2026-11-25 · 8d ago</sub>

> **What's changed**
> - Added skills from MCP servers (beta). They show as `server:skill` in the `/` menu; other skills keep their names
> - Added a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell commands as it loads; on 2.1.331 and older, a settings file naming it opens a dialog at start
> - Added "Always deliver" to the prompt for held messages from other sessions
> - Added a footer line that stays while a flagged message has your session on a different model, until you pick one with `/model`
> - Added an OpenTelemetry `assistant_response` event for text Claude sends through SendUserMessage or Cowork's message tool, when response logging is on
> …

### [v2.1.331](https://github.com/anthropics/claude-code/releases/tag/v2.1.331)
<sub>2026-11-23 · 9d ago</sub>

> **What's changed**
> - Added Code Mode support in terminal sessions on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS
> - Added `oidc.groups_jsonpath` to the Claude apps gateway, to read groups from the matching entries of a list of objects with a small subset of JSONPath (RFC 9535)
> - Added an API connectivity section to `claude doctor` that reports whether the API can be reached, with the HTTP status or the error, or says why it wasn't tested
> - Added a notice when tap-mode voice dictation stops by itself, after 15 seconds without recognized speech or at its 2-minute limit
> - Added `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION` to ask for uncompressed model responses behind a proxy that cuts compressed ones off; not advised yet for self-hosted runners or Remote Control
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/90f2d5e40df33e2280dce0f5324c66e3ca368f9d) | actions-user |
| 2026-12-03 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/82f1e0093d89ad6ab5f999f42b2f9c4d682ccd50) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/aa3e3c9a1edd23b610a7604fe041a6d437743560) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/0e654682873a3b5cccc673d20ada395dacaa1d40) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7624b610fa6e1595aca73b238f2080b1cc18c343) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/d42c200a1230ec2ab76b07e58582685918fdde8a) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/8b7a684b2558bedb28a4bf537e56ce3ab5a54c4a) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/cd0d917542f2e5047352fc0bd7a1a488605d039a) | actions-user |
| 2026-12-02 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f31d55866e586995895e76da84a1c9bb450a14f9) | actions-user |
| 2026-12-01 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/9af047933f7e2bfa59a66fcee2ba85822ab9906e) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
