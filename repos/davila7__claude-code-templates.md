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
| ⭐ **Stars** | 34.8k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [679](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 11% · JavaScript 10% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 326.0 MB |
| 🌐 **Website** | https://www.aitmpl.com |

## 📦 Recent releases

### [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7)
<sub>2026-10-09 · 1mo ago</sub>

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
<sub>2026-09-09 · 2mo ago</sub>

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
| 2026-12-06 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/28ca40e4858b33fd711d7765e0ea174e3d1e6f7c) | github-actions[bot] |
| 2026-12-05 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/7e8723b14339c1462537593afcc66073127eaad1) | github-actions[bot] |
| 2026-12-05 | [feat(settings): add environment/force-terminal-images (#1910)](https://github.com/davila7/claude-code-templates/commit/9f3547e2bfb659c477d134b1377d1ca38b99f9a7) | davila7 |
| 2026-12-05 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/d783d513a3d7d5005b96d55258634e68594d97f5) | github-actions[bot] |
| 2026-12-05 | [fix(mods): ui/gallery pictures load in sessions without a scratchpad …](https://github.com/davila7/claude-code-templates/commit/0a75211e0a17dfeaf776536a40af0b6a24a96c0a) | davila7 |
| 2026-12-05 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/1a80e91ff29e9992ea1e82ad24c5b134ceda3682) | github-actions[bot] |
| 2026-12-05 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/25fb0cdd1ee5cf802b1fb64941b25db7424a688e) | github-actions[bot] |
| 2026-12-05 | [Add GivAgent remote MCP server (devtools) (#1898)](https://github.com/davila7/claude-code-templates/commit/637a077e5fec534c049bc9929aefb3ade8e5bc1e) | seankwon816 |
| 2026-12-05 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/1322c31946168e061d0d40c2bb362d5e7f7f1d72) | github-actions[bot] |
| 2026-12-05 | [feat(mcps): add chile-kit MCP server for Chilean data and formatting …](https://github.com/davila7/claude-code-templates/commit/50ad9bc70cbfa92d290ad017cb889b9e2baa59b3) | gvelasquez760 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
