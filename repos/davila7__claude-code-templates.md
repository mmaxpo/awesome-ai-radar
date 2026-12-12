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
| 🐞 **Open issues + PRs** | [782](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 333.0 MB |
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
| 2026-12-12 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/0fbe245b4d00078d8cd0e794dbf284c960ef7789) | github-actions[bot] |
| 2026-12-12 | [fix(mods/wrapped): worktrees as repos, lost months, real novels count…](https://github.com/davila7/claude-code-templates/commit/b6e020d358477f53fe8b1a74c8546480622ba32f) | davila7 |
| 2026-12-12 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/f9ad69008a2f5f81654d40968d884788fdef4608) | github-actions[bot] |
| 2026-12-12 | [feat(mods): add ui/wrapped, your year with Claude Code as animated sl…](https://github.com/davila7/claude-code-templates/commit/3b3a5229446ac78375ab423a627cc11bdd286615) | davila7 |
| 2026-12-12 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/358f57a886173611e4b32bcfb15f27328f20ec76) | github-actions[bot] |
| 2026-12-11 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/e0013f8d5b2527f66e2ca2cc7c279328b65fbd64) | github-actions[bot] |
| 2026-12-11 | [Remove the example account figures from cma-orphaned-resources (#2036)](https://github.com/davila7/claude-code-templates/commit/1cba7ad1ee65a41a6d485b14c80581a96d73402e) | davila7 |
| 2026-12-11 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/df43207a0f3e857d2f6b444ec45339270e6e4ed3) | github-actions[bot] |
| 2026-12-11 | [Add skill: development/cma-orphaned-resources (#2035)](https://github.com/davila7/claude-code-templates/commit/e319c798ffe54a0349d9b1bbcfa2720d5000347b) | davila7 |
| 2026-12-11 | [docs(readme): add RapidProxy sponsor block (#2019)](https://github.com/davila7/claude-code-templates/commit/8094477818a4537e2f002071eb273e49cecdec53) | davila7 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
