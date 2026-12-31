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
| ⭐ **Stars** | 35.4k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [1.0k](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 368.2 MB |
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
| 2026-12-31 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/7f8e0814e365b64a069e79fd6000921231fc6a50) | github-actions[bot] |
| 2026-12-31 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/8714b2272fbf4bad4745a284207b7016c864065b) | github-actions[bot] |
| 2026-12-31 | [post-quantum-cryptography-check: follow the 2026-12-30 USG statement …](https://github.com/davila7/claude-code-templates/commit/486751fe01ca6105cd1e0eea702454054b16a6a1) | davila7 |
| 2026-12-30 | [docs: add Exa to the README supporters row and the site footer (#2426)](https://github.com/davila7/claude-code-templates/commit/b104e8613c7c83b972bfe633c0d3ec016e68d379) | davila7 |
| 2026-12-30 | [docs: list Exa as a sponsor in the README and on /supporters (#2425)](https://github.com/davila7/claude-code-templates/commit/385a1a16be681ff19df7548e93536428bf0fe4e3) | davila7 |
| 2026-12-30 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/eddb3e287e83e2bf26e9675e9cc7d918b1475003) | github-actions[bot] |
| 2026-12-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/fba3ae8cc8ea7f928c7cf916f996f1137fec4f02) | github-actions[bot] |
| 2026-12-29 | [fix(ade): Deploys & CI logs of runs that need approval, repo names in…](https://github.com/davila7/claude-code-templates/commit/d97ca6a3f22f4f2771dd925279af290383ae195a) | davila7 |
| 2026-12-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/20dbaacd8eb6ea6ea99b8e456a2b6675ba554fff) | github-actions[bot] |
| 2026-12-29 | [fix(ade): agents start with the user's PATH, logs and catalog keys wo…](https://github.com/davila7/claude-code-templates/commit/941db1d8d7c2428d59a212a90c25a8b5fb0a3948) | davila7 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
