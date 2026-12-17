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
| 🍴 **Forks** | 24.8k |
| 🐞 **Open issues + PRs** | [12.4k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 40.4 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
<sub>2026-12-16 · today</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)
<sub>2026-12-16 · today</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)
<sub>2026-12-16 · today</sub>

> **What's changed**
> - Added subscribing to events from MCP servers (opt-in beta on Pro, Max and Ultra). See https://code.claude.com/docs/en/mcp, and share feedback at https://github.com/anthropics/claude-code/issues
> - Added Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`
> - Added a sign-in prompt when an MCP server or a claude.ai connector asks for authentication during a tool call
> - Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results
> - Fixed Bash commands over 10,000 characters being blocked or asked about because a quoted heredoc, such as a commit message, mentions a command in your `deny` or `ask` rules (regression in 2.1.347)
> …

### [v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
<sub>2026-12-15 · yesterday</sub>

> **What's changed**
> - Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image
> - Added keys to select text and open links in fullscreen mode: `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` opens the link under it
> - Added `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting
> - Added a warning on stderr when `claude -p` continues although a managed hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal)
> - Added a note field to permission prompts in screen reader mode. Select an option, then press Tab
> …

### [v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
<sub>2026-12-14 · 2d ago</sub>

> **What's changed**
> - Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps
> - Added a prompt to allow an action that auto mode blocked, shown when Claude stops without it. For a command in the terminal, press `ctrl+x y` to always allow it or `ctrl+x o` to allow it once
> - Added a prompt in VS Code and background sessions before a conversation continues on a different account or organization than it started on (rolling out)
> - Added a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder
> - Added `/desktop` and `claude --desktop` for people signed in with an API key or a Console account; `/desktop` asks before it copies your session to Claude Desktop
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6ddcb4a94cd8e65f335fa2f595f687e28b5d2922) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/4e11374d322080f8fbfd0122bfa3c18eb44742b6) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ffdfe9fa9d4611a6faddfbbfc16d3bdfaac3bf4c) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/769a94213cb7c859e86c0a40726b22856602d7e3) | actions-user |
| 2026-12-16 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/f137c10a150190fd550ee3c79f04e5e9dbbb3976) | actions-user |
| 2026-12-16 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/ead3b679b2f31d4f5387f7fb054571ed2e4c9d66) | actions-user |
| 2026-12-16 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/dfc8d8828fe365700ffd4bda3100dfdd5d38d4b9) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6db6a63d593b8ec418e01b68639f16b63ca2f21c) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/6bed66eec4443b6f9a10b2353724a0215890ee23) | actions-user |
| 2026-12-15 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/423b0af50385d0ad9dbe50a1bed290556f005a77) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
