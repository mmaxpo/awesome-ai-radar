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
| ⭐ **Stars** | 159.5k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [12.4k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.5 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
<sub>2026-12-15 · today</sub>

> **What's changed**
> - Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image
> - Added keys to select text and open links in fullscreen mode: `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` opens the link under it
> - Added `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting
> - Added a warning on stderr when `claude -p` continues although a managed hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal)
> - Added a note field to permission prompts in screen reader mode. Select an option, then press Tab
> …

### [v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
<sub>2026-12-14 · yesterday</sub>

> **What's changed**
> - Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps
> - Added a prompt to allow an action that auto mode blocked, shown when Claude stops without it. For a command in the terminal, press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once
> - Added a prompt in VS Code and background sessions before a conversation continues on a different account or organization than it started on (rolling out)
> - Added a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder
> - Added `/desktop` and `claude --desktop` for people signed in with an API key or a Console account; `/desktop` asks before it copies your session to Claude Desktop
> …

### [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
<sub>2026-12-11 · 4d ago</sub>

> **What's changed**
> - Added `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project
> - Added a warning to `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted, with what to do next
> - Added `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default
> - Added `error.type`, request settings and tool names to OpenTelemetry spans. Failed turns now have the status error, so check dashboards and alerts that count it
> - Added `cc_entrypoint`, the name of the Claude Code app in use, to `metadata.user_id` in requests through an LLM gateway; `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out
> …

### [v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
<sub>2026-12-10 · 5d ago</sub>

> **What's changed**
> - Added a way to resume workflows that failed or that you stopped: press `p` in `/workflows`. Agents that had finished don't run again
> - Added Shift-click to select text in fullscreen mode without dragging. Click the start, then Shift-click the end. Works in terminals that pass Shift-clicks to Claude Code
> - Added a notice for subscribers that fast mode draws from usage credits: at startup when it's on, and in `/fast`
> - Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5
> - Added Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in to `/login`, for organizations managed in Anthropic's Enterprise Admin Console; it replaces gcloud or az
> …

### [v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341)
<sub>2026-12-09 · 6d ago</sub>

> **What's changed**
> - Added `customHeadersHelper`, a setting for a command that adds HTTP headers to model requests, for gateways that need a short-lived token
> - Fixed sessions starting in auto mode when `"defaultMode": "default"` is at the top level of your managed or user settings; they now start in manual mode
> - Fixed plugins and skills from your claude.ai account not syncing when `DISABLE_TELEMETRY` or `DO_NOT_TRACK` is set, or when your editor's telemetry is off in VS Code
> - Fixed remote MCP servers asking you to sign in again after several sessions used them at once, and your answer to a server's question sometimes being lost
> - Fixed images sometimes being dropped from the conversation
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6db6a63d593b8ec418e01b68639f16b63ca2f21c) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6bed66eec4443b6f9a10b2353724a0215890ee23) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/423b0af50385d0ad9dbe50a1bed290556f005a77) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/50b2f3fc0350a6bcf03f757e4475353e56102689) | actions-user |
| 2026-12-15 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/074abf576a58922e3430bad3def0553dec5e4ae6) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/7302287551f93f22cc394d029e6f01dbdff4a713) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ab1432d9f1eebfe7b9c805e96bd787d6292f1306) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f3986e5382a9d84473ed4cff4126afee5ee0de7c) | actions-user |
| 2026-12-14 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c18f9b61f3f70990fad9c5cbd159e1154c6add9e) | actions-user |
| 2026-12-14 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6377dadbc9c75fab843322b5d68d7fdaf26d0e6a) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
