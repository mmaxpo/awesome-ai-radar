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
| ⭐ **Stars** | 158.5k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [14.3k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 37.6 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
<sub>2026-12-07 · today</sub>

> **What's changed**
> - Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
> - Added a prompt in the terminal before a conversation continues on a different account or organization than it started on, with options to exit, change login or continue in a copy
> - Added a "don't ask again" choice to the "This session belongs to another account" dialog, and `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the dialog off (anthropics/claude-code#113656)
> - Added Remote Control, `/background` and `/fork` to Code Mode
> - Added View live output to running commands in Remote Control sessions
> …

### [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
<sub>2026-12-04 · 3d ago</sub>

> **What's changed**
> - Added `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, and clickable file paths in a mod's Markdown
> - Added `/plugin install <git address>` in the terminal: type or paste a `git@`, `https://` or `owner/repo` address to install a plugin and use it right away
> - Added picture cards for mods: in the terminal, a `Button` can hold `Box` and `Image` elements as one control
> - Added `built_in` to the MCP server details that hooks receive: Claude Desktop sets it on its own servers, some of which run commands or control the computer
> - Added "Run in background" for a running skill in Desktop, cloud and Remote Control sessions, except on third-party providers; `background: false` in its frontmatter keeps it in the conversation
> …

### [v2.1.336](https://github.com/anthropics/claude-code/releases/tag/v2.1.336)
<sub>2026-12-03 · 4d ago</sub>

> **What's changed**
> - Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console
> - Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections in organizations managed in Anthropic's Enterprise Admin Console
> - Added identity provider sign-in for an Amazon Bedrock proxy in Enterprise Admin Console organizations: run `/login`, once an admin has registered the `/gateway-sign-in/callback` address
> - Added rows to `/status` for organizations managed in Anthropic's Enterprise Admin Console: the AWS profile they chose, and how their sign-in relates to your own `ANTHROPIC_BASE_URL`
> - Added answering an in-process agent teammate's permission prompt from Remote Control
> …

### [v2.1.335](https://github.com/anthropics/claude-code/releases/tag/v2.1.335)
<sub>2026-12-03 · 5d ago</sub>

> **What's changed**
> - Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans
> - Added Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color` arguments; in these and the `/plugin` and `/config` menus, Enter runs what you typed unless you arrow to a row
> - Added click to view: in fullscreen outside VS Code, in a git repository and a window 110 columns or wider, click a file path in a reply or tool row to see the file beside the chat, at the line named
> - Added support for cloud sessions loading the plugins and mods in a repository's `.claude/skills`; a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands
> - Added a way to finish signing in to your organization's gateway through its identity provider from `/login`, over SSH or on Linux with no display
> …

### [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
<sub>2026-12-01 · 6d ago</sub>

> **What's changed**
> - Added a search box to `/model` when the list has more than 25 models, matching names and model IDs; press ↓ for `s` and number keys (anthropics/claude-code#99239) (anthropics/claude-code#107237)
> - Windows: Added `/desktop` and `claude --desktop` on Arm computers
> - Added an Auto-compact window row to `/config` to see and change the size that `/autocompact` sets
> - Self-hosted runner: Added `--health-host 127.0.0.1` to the orchestrator, for its health and metrics pages
> - Added `placement: "full"` and `Client` `autoFocus` so a mod's pane can fill the terminal in fullscreen mode until you press Esc, with its `Client` taking keys from the start
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/63f4f77c15cfb649db61d7fce58e387974aa3722) | actions-user |
| 2026-12-08 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b4b6968d147621ec414aabd73675d910913dd1ae) | actions-user |
| 2026-12-07 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/a87145758369a27161875c49ae76b2d2d0aeaae4) | actions-user |
| 2026-12-07 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/ce0c995554f96f4fd51aff66778db7c720d946e3) | actions-user |
| 2026-12-07 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/cf4609ea088d62d0e7c6b8bf1a5123218a8a3c4a) | actions-user |
| 2026-12-06 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/2bc9f90a9b120b87be901fc32c371b59728655ce) | actions-user |
| 2026-12-06 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ba74865dbbc07cf86270891e2948e3808f86bd54) | actions-user |
| 2026-12-05 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/15465719b28a46abe60949848124e1455292cdc3) | actions-user |
| 2026-12-05 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/318221e6e5690e083d52afca7f3f08708e1973d1) | actions-user |
| 2026-12-05 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/389a15de8a5fb5b2ad4fbe6ec4f365e36839535f) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
