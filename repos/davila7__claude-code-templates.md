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
| ⭐ **Stars** | 35.2k |
| 🍴 **Forks** | 4.5k |
| 🐞 **Open issues + PRs** | [899](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 360.6 MB |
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
| 2026-12-23 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/43fe0c7e06d3d4fdc85615b780a78ff16c50b568) | github-actions[bot] |
| 2026-12-22 | [release: 1.35.0 with --ade (Rex plugins) (#2255)](https://github.com/davila7/claude-code-templates/commit/51690ba21b6836720b2943f916703c399cfc338e) | davila7 |
| 2026-12-22 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/70927355f27b692842e73e5acad9f19aeac882bf) | github-actions[bot] |
| 2026-12-22 | [ci(ade): validate and load community Rex plugins, with contributor do…](https://github.com/davila7/claude-code-templates/commit/98614fb1e69c4e478f2d58266ba5a49ac1bef8f0) | davila7 |
| 2026-12-22 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/c8477d4c291a78249630c301eae888e3b89d1fc5) | github-actions[bot] |
| 2026-12-22 | [feat(ade): 8 new Rex plugins, plus agent methods and settings (#2250)](https://github.com/davila7/claude-code-templates/commit/be3d65d4c23c23be02bfc31a3d1b0789d6eb7700) | davila7 |
| 2026-12-22 | [feat(dashboard): New badge moves to ADE plugins; off Companies, Leade…](https://github.com/davila7/claude-code-templates/commit/300c7c4a4ef15e2437d042807f10ac9ab5904747) | davila7 |
| 2026-12-22 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/bc7c3e1cda854f1da9ba5a9fa9c29b93c5207140) | github-actions[bot] |
| 2026-12-22 | [feat(ade): ADE plugins catalog type + Rex Agent Board and Command Cen…](https://github.com/davila7/claude-code-templates/commit/eb1a399b85c92ccd964e80c648a56b8641f8797b) | davila7 |
| 2026-12-22 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/ab51299514b05a9f85972951b98f197d4eecfbb8) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
