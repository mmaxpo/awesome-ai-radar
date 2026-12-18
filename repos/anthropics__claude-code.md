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
| ⭐ **Stars** | 159.6k |
| 🍴 **Forks** | 24.8k |
| 🐞 **Open issues + PRs** | [12.5k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 38.1 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
<sub>2026-12-17 · today</sub>

> **What's changed**
> - Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request
> - Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`
> - Added `pluginRedirects` managed setting: organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options
> - Added tabs to `/diff` for your session's repositories, such as one added with `/add-dir`, and `/diff` support for sessions started in a folder that holds several repositories
> - Added `sandbox.network.allowLocalPorts` to let sandboxed commands on macOS connect to specific localhost ports
> …

### [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
<sub>2026-12-16 · yesterday</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)
<sub>2026-12-16 · yesterday</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)
<sub>2026-12-16 · yesterday</sub>

> **What's changed**
> - Added subscribing to events from MCP servers (opt-in beta on Pro, Max and Ultra). See https://code.claude.com/docs/en/mcp, and share feedback at https://github.com/anthropics/claude-code/issues
> - Added Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`
> - Added a sign-in prompt when an MCP server or a claude.ai connector asks for authentication during a tool call
> - Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results
> - Fixed Bash commands over 10,000 characters being blocked or asked about because a quoted heredoc, such as a commit message, mentions a command in your `deny` or `ask` rules (regression in 2.1.347)
> …

### [v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
<sub>2026-12-15 · 2d ago</sub>

> **What's changed**
> - Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image
> - Added keys to select text and open links in fullscreen mode: `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` opens the link under it
> - Added `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting
> - Added a warning on stderr when `claude -p` continues although a managed hook couldn't run, timed out or returned invalid JSON (on Windows, only with text output in a terminal)
> - Added a note field to permission prompts in screen reader mode. Select an option, then press Tab
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/d50da5cb704866d144f0eec5319d479153b1cb91) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/dc2e70de4650595249c843864e907b77c6a63682) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/49f8eaf333ee4a9e84d1468528b6fddc58e17912) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f5300869cdb582adbe3f5560ff27ce25c99fc965) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c2c06d30cd43839023443220061d837f3a7c451f) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c1620c866d3cc4c4e7d695d6125f55baa620afd8) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/f6c1e04a19949bef0ca2124887561455a82d8ed8) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/41aef5c7da2d1109f3c090eefa4b94fb7d68a685) | actions-user |
| 2026-12-17 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/d7e930fd347c22433e4408ac1922c162be0bfa16) | actions-user |
| 2026-12-17 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/1004355b661cbaec0886432e4f2587f0e7d93850) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
