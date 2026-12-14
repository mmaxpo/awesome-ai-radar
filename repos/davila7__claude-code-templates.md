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
| ⭐ **Stars** | 35.0k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [804](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 11% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 337.8 MB |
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
| 2026-12-14 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/993c3263b171cf178c6a0bbabdac5203fc998293) | github-actions[bot] |
| 2026-12-14 | [fix(mcps): update TinyFish MCP description to search, fetch and brows…](https://github.com/davila7/claude-code-templates/commit/f3bcdc8c874ec0ebf83c368e173f0583af8235ff) | KeithZhai |
| 2026-12-14 | [feat(dashboard): labeled Firecrawl affiliate link on its company and …](https://github.com/davila7/claude-code-templates/commit/b1939d2282a46329a44961e5f23b553d7c8ac923) | davila7 |
| 2026-12-14 | [chore: Update star history chart](https://github.com/davila7/claude-code-templates/commit/8e02b47a7fa395e067f325b6355e45a93f7d04bf) | github-actions[bot] |
| 2026-12-14 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/6c7946f51d6bffea78c89e116ccfdaefcb7ee78a) | github-actions[bot] |
| 2026-12-13 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/933e6773f2ce01dd819c339fc3803e1479cf37ce) | github-actions[bot] |
| 2026-12-13 | [console-viewer 0.1.1: read up to 500 items per section, mark capped c…](https://github.com/davila7/claude-code-templates/commit/76e0b6fcb7031b1ad04075fedb897356849ace38) | davila7 |
| 2026-12-13 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/726c0659fd512b27ff0d0d7a8a64d4c309693de0) | github-actions[bot] |
| 2026-12-13 | [console-viewer: README, tests and two fixes (#2069)](https://github.com/davila7/claude-code-templates/commit/e8128b3c3d65d442918a39bf8681a3bb08852349) | davila7 |
| 2026-12-13 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/16df419f12888021370e0a8cf2b128be407ef1fc) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
