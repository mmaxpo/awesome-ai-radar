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
| ⭐ **Stars** | 34.5k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [616](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 21% · HTML 11% · JavaScript 11% · TeX 7% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 313.6 MB |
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
| 2026-11-30 | [chore: Update star history chart](https://github.com/davila7/claude-code-templates/commit/0a0dadb81dcd0b27802f9695a9a80b2864066062) | github-actions[bot] |
| 2026-11-30 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/79ac4417518de96111f65a44f8a38618337d6eac) | github-actions[bot] |
| 2026-11-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/c3dd98608331359f94d86063475f0dafbced13e7) | github-actions[bot] |
| 2026-11-29 | [Companies section: /companies/ pages, home shelf and sidebar entry (#…](https://github.com/davila7/claude-code-templates/commit/6fe2eb9bb1fc6f333b4e0a23140216a44344d2ce) | davila7 |
| 2026-11-29 | [fix(dashboard): remove the home link to /stack/armar, which 404s (#1782)](https://github.com/davila7/claude-code-templates/commit/dca08f304ede261e10518e6891d775a79a392d37) | davila7 |
| 2026-11-29 | [Home page: storefront of the whole catalog (#1779)](https://github.com/davila7/claude-code-templates/commit/35565bc7550f92d89472033ecd983f03743c2e1d) | davila7 |
| 2026-11-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/f01074101cec70aef23b3d4afa76a5e60447cd1d) | github-actions[bot] |
| 2026-11-29 | [feat(skills): add SAP category with 4 external skills from dozimple-l…](https://github.com/davila7/claude-code-templates/commit/8271a6a2a0ea54ebc4ed09578749a7fe7f396683) | roviedoCL |
| 2026-11-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/7fc602b68d696d3d0e8e88f8837d8782fc2b14c7) | github-actions[bot] |
| 2026-11-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/52037315ffc5a671242f1e920ac2d3df5f7c5569) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
