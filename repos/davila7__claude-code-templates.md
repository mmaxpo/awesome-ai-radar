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
| ⭐ **Stars** | 35.1k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [841](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 351.0 MB |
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
<sub>2026-09-17 · 3mo ago</sub>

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
| 2026-12-19 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/98fdb7011376923435410664bda4f85e8f7c3e6f) | github-actions[bot] |
| 2026-12-18 | [feat(dashboard): official "Continue with Claude" button in the Clerk …](https://github.com/davila7/claude-code-templates/commit/a9c0cda8aae4fde060f2dfd715767341eda1188f) | davila7 |
| 2026-12-18 | [feat(dashboard): add /terms and cover Sign in with Claude in /privacy…](https://github.com/davila7/claude-code-templates/commit/5d97e6b07caf9926959bf1426719816cf35b21a2) | davila7 |
| 2026-12-18 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/a3baae15cc4539992fa1ffc3cac0396cfdb9dc58) | github-actions[bot] |
| 2026-12-18 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/7fbd0394173946ac21ae12b2cf19fa58e63d913d) | github-actions[bot] |
| 2026-12-18 | [feat(plugins): add design/openclips external plugin (#2159)](https://github.com/davila7/claude-code-templates/commit/a53d4033687beac40ae967d9ee2095869c79e4c5) | danpetkovic |
| 2026-12-18 | [Add okdata MCP to web-data (#2161)](https://github.com/davila7/claude-code-templates/commit/d459a09c74a23f1033bcb56f132f43c70d98dc05) | Conn-Ho |
| 2026-12-18 | [Add DexTrading remote MCP server (on-chain copy-trading research) (#2…](https://github.com/davila7/claude-code-templates/commit/c0a66e57e056ae8e2a8e0e57f0d7365bda60e558) | harrywalkr |
| 2026-12-18 | [Update hushout plugin source to v0.5.2 (#2166)](https://github.com/davila7/claude-code-templates/commit/e382928453f45312489c1c19f22e2816dc4a09c9) | Nivethan1 |
| 2026-12-18 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/aa4f43b2fb211ada74327b1e205e56deb3d52c37) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
