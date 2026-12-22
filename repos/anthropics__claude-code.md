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
| ⭐ **Stars** | 160.1k |
| 🍴 **Forks** | 24.8k |
| 🐞 **Open issues + PRs** | [12.8k](https://github.com/anthropics/claude-code/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | — |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-02-22 |
| 📦 **Latest release** | [v2.1.355](https://github.com/anthropics/claude-code/releases/tag/v2.1.355) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 43.9 MB |
| 🌐 **Website** | https://code.claude.com/docs/en/overview |

## 📦 Recent releases

### [v2.1.355](https://github.com/anthropics/claude-code/releases/tag/v2.1.355)
<sub>2026-12-22 · today</sub>

> **What's changed**
> - Bug fixes and reliability improvements

### [v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
<sub>2026-12-21 · today</sub>

> **What's changed**
> - Added Claude Opus 5.6 (`claude-opus-5-6`), now the default Opus model on most plans and providers — 1M context, $4/$20 per Mtok
> - Added Claude Sonnet 5.6 (`claude-sonnet-5-6`), now the default Sonnet model on most plans and providers — 1M context, $2/$10 per Mtok
> - Changed Opus 5.5 and Sonnet 5.5 picks saved to your account to move to 5.6 (on Enterprise, once an admin allows it); model IDs in settings stay. To go back, use `/model claude-opus-5-5`
> - Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over. Set it again with `/effort` or `/autocompact`
> - On Enterprise plans, Opus 5.6 and Sonnet 5.6 are off at first, and an admin can turn them on. `opus`, `sonnet` and saved 5.5 picks then use them; the default stays on Opus 5.5 for now
> …

### [v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
<sub>2026-12-18 · 3d ago</sub>

> **What's changed**
> - Skills from MCP servers are now generally available
> - Added `earlier_results` to `claude -p --output-format json`: the answers of earlier turns, when background work starts another turn
> - Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt
> - Added image thumbnails to the fullscreen transcript in Ghostty and kitty, except on third-party providers; click to enlarge, or set `CLAUDE_CODE_IMAGE_THUMBNAILS=0` to turn them off
> - Added tooltips that show a link's address on hover in fullscreen, except on third-party providers
> …

### [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
<sub>2026-12-17 · 4d ago</sub>

> **What's changed**
> - Added `/code-review --stack` to review a branch and those it is stacked on in one run, with findings grouped by branch. With `--comment`, each finding goes to its own branch's pull request
> - Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`
> - Added `pluginRedirects` managed setting: organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options
> - Added tabs to `/diff` for your session's repositories, such as one added with `/add-dir`, and `/diff` support for sessions started in a folder that holds several repositories
> - Added `sandbox.network.allowLocalPorts` to let sandboxed commands on macOS connect to specific localhost ports
> …

### [v2.1.351](https://github.com/anthropics/claude-code/releases/tag/v2.1.351)
<sub>2026-12-16 · 5d ago</sub>

> **What's changed**
> - Bug fixes and reliability improvements

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/efbf289785ba5cb8c5fbfd199d41d5cab0948f4a) | actions-user |
| 2026-12-22 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/50820811acfa1bac3853e9931903fe4904eba719) | actions-user |
| 2026-12-21 | [chore: Update CHANGELOG.md and feed.xml](https://github.com/anthropics/claude-code/commit/5871ec6ea95113fc2d9de352db98b91eb6a48862) | actions-user |
| 2026-12-21 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/c22ae02580ac53822a0d3b0e16373426fb5b72d8) | actions-user |
| 2026-12-21 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/1f121d9cf2ba4c044b5376c8e062e8bc9fa6ac74) | actions-user |
| 2026-12-21 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/ed1b62be9208bcbf0977e1274925a839a9483f02) | actions-user |
| 2026-12-21 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/94450993de0715d9ead473228421382d225ab1af) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/2e0468c387578a14e6f5facb759beb661cccb7cb) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/a24ca3c792688417179a09293b08acc3720a322f) | actions-user |
| 2026-12-19 | [chore: Update mods/](https://github.com/anthropics/claude-code/commit/b7a22f4655e45b0b2b721452ffe933f77649a982) | actions-user |

[See all commits ↗](https://github.com/anthropics/claude-code/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anthropics/claude-code.git
```
