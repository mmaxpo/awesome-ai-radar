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
| ⭐ **Stars** | 159.8k |
| 🍴 **Forks** | 24.8k |
| 🐞 **Open issues + PRs** | [12.6k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 41.5 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
<sub>2026-12-18 · yesterday</sub>

> **What's changed**
> - Skills from MCP servers are now generally available
> - Added `earlier_results` to `claude -p --output-format json`: the answers of earlier turns, when background work starts another turn
> - Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt
> - Added image thumbnails to the fullscreen transcript in Ghostty and kitty, except on third-party providers; click to enlarge, or set `CLAUDE_CODE_IMAGE_THUMBNAILS=0` to turn them off
> - Added tooltips that show a link's address on hover in fullscreen, except on third-party providers
> …

### [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
<sub>2026-12-17 · 2d ago</sub>

> **What's changed**
> - Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request
> - Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`
> - Added `pluginRedirects` managed setting: organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options
> - Added tabs to `/diff` for your session's repositories, such as one added with `/add-dir`, and `/diff` support for sessions started in a folder that holds several repositories
> - Added `sandbox.network.allowLocalPorts` to let sandboxed commands on macOS connect to specific localhost ports
> …

### [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
<sub>2026-12-16 · 3d ago</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350)
<sub>2026-12-16 · 3d ago</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)
<sub>2026-12-16 · 3d ago</sub>

> **What's changed**
> - Added subscribing to events from MCP servers (opt-in beta on Pro, Max and Ultra). See https://code.claude.com/docs/en/mcp, and share feedback at https://github.com/anthropics/claude-code/issues
> - Added Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`
> - Added a sign-in prompt when an MCP server or a claude.ai connector asks for authentication during a tool call
> - Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results
> - Fixed Bash commands over 10,000 characters being blocked or asked about because a quoted heredoc, such as a commit message, mentions a command in your `deny` or `ask` rules (regression in 2.1.347)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/2e0468c387578a14e6f5facb759beb661cccb7cb) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/a24ca3c792688417179a09293b08acc3720a322f) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b7a22f4655e45b0b2b721452ffe933f77649a982) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/a0d4501604c1c3a4b79bbc6646425a555537e65a) | actions-user |
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/d06060c312d29167abc8e243f977f23f70ef21dd) | actions-user |
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/22df4292409bfcac8c933db88a6ca945e3866e21) | actions-user |
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/a9176b5d1479120e17eec1cbe586cb97c51d75bb) | actions-user |
| 2026-12-18 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/fbe9d926ef1009f0e584ff97c4c9126771349f2c) | actions-user |
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b8451f6802d909388562865b750d0fc6f01fa72e) | actions-user |
| 2026-12-18 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/118e07afbbbcae49230f66349acb1962012b151e) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
