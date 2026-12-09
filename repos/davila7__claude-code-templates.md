# davila7/claude-code-templates

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/davila7/claude-code-templates)

> Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Ready-made Claude Code templates: agents, commands, settings |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 34.9k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [723](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 12% · JavaScript 10% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 331.1 MB |
| 🌐 **Website** | https://www.aitmpl.com |

## 📦 Recent releases

### [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7)
<sub>2026-10-09 · 2mo ago</sub>

> **Security**
> - **Fix command injection in the analytics Console Bridge** (port 3334) —
>   GHSA-4jm9-m3fr-9jpx, reported by @manus-pi. Affected 1.11.0 through
>   1.29.6. Terminal input is spawned with argv and passed through the
>   environment instead of interpolated into `expect`/`osascript` source, the
>   macOS `do script` fallback is removed, and the WebSocket handshake now
> …

### [v1.29.6](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.6) — v1.29.6 — Claude Mods: --mod installs Anthropic-layout plugins, 24 mods
<sub>2026-09-17 · 2mo ago</sub>

> Function Hooks become **Claude Mods**. Anthropic renamed the feature, shipped it
> behind an early-access flag in Claude Code >= 2.1.259, and published the source of
> its three built-in mods plus the full TypeScript declarations
> ([anthropics/claude-code#91870](https://github.com/anthropics/claude-code/issues/91870),
> [`mods/`](https://github.com/anthropics/claude-code/tree/main/mods)). This release
> aligns the CLI, the catalog and the site with what actually ships.
> …

### [v1.29.5](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.5) — v1.29.5 — Function Hooks: install TypeScript hooks from the catalog
<sub>2026-09-09 · 3mo ago</sub>

> Function Hooks land in the CLI. This release ships the `--function-hook` flag,
> which installs any of the 10 function hooks from the catalog as a local Claude
> Code plugin.
> Function hooks are Claude Code's proposed fifth hook type
> ([anthropics/claude-code#91870](https://github.com/anthropics/claude-code/issues/91870)):
> instead of a shell command that can only allow, deny or inject text, you write a
> …

### [v1.28.3](https://github.com/davila7/claude-code-templates/releases/tag/v1.28.3) — v1.28.3 - Plugin Skills Support in Skills Manager
<sub>2025-11-15 · 1y ago</sub>

> **🎯 Skills Manager: Plugin Skills Support**
> The Skills Manager Dashboard now detects and displays skills installed from Claude Code plugins!
> **✨ New Features**
> - **3-Source Skill Detection**: Skills Manager now scans three locations:
>   - 📁 **Personal**: `~/.claude/skills/` - Manually installed skills
>   - 📂 **Project**: `.claude/skills/` - Project-specific skills
> …

### [v1.27.0](https://github.com/davila7/claude-code-templates/releases/tag/v1.27.0) — v1.27.0 - Docker Sandbox Provider
<sub>2025-11-02 · 1y ago</sub>

> **🐳 Docker Sandbox Provider - Version 1.27.0**
> Execute Claude Code in isolated local Docker containers with complete control over your development environment.
> **✨ New Features**
> **Docker Sandbox Provider**
> - **Fully Local Execution**: Run Claude Code in isolated Docker containers
> - **Claude Agent SDK Integration**: Correct async generator implementation for reliable code generation
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/db3b367dd961e4e52f0febbd788ba32661a6c8f8) | github-actions[bot] |
| 2026-12-09 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/5f3cc4693f3d7a46c99a8130d2071ac25111b50f) | github-actions[bot] |
| 2026-12-09 | [feat(mcps): add gmv-mcp remote Streamable HTTP MCP server (marketing)…](https://github.com/davila7/claude-code-templates/commit/76a021d2448a94a967ceec7f9f7226aad84ee6e5) | 0xDrummer |
| 2026-12-09 | [Add Devplan (devplan.com) remote MCP (productivity) (#1952)](https://github.com/davila7/claude-code-templates/commit/9520044fa9d102992c3f9876f50fe398306bb10f) | nikolovv861 |
| 2026-12-09 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/ac52035dc8e0532d195b4a2a4b8b5b6e0c3cff35) | github-actions[bot] |
| 2026-12-08 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/4784cedb187af4b81530262e4eef49761afa390e) | github-actions[bot] |
| 2026-12-08 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/257e29b653e0486deb931cee80f331364763c5d5) | github-actions[bot] |
| 2026-12-08 | [feat(mcps): add ecommerce-toolkit-mcp offline OCI Docker MCP server (…](https://github.com/davila7/claude-code-templates/commit/5b3e3c52e64283311df0fcb1e295d2d2f2068e16) | 0xDrummer |
| 2026-12-08 | [feat(mcps): add RepoForAI remote MCP server (devtools) (#1946)](https://github.com/davila7/claude-code-templates/commit/64738cec1dcd93709ab5e9b4d92db994957a864a) | brysoooooon |
| 2026-12-08 | [fix(mcps): correct Levea caption template count (#1681)](https://github.com/davila7/claude-code-templates/commit/81f11e1fdcec52cd8a1dec05d5d4f7700ddf7532) | brajendrak00068 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
