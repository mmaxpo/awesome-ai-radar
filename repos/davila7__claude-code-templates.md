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
| 🐞 **Open issues + PRs** | [828](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 346.8 MB |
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
| 2026-12-16 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/1a5e039970db62f018b841bc62cfc0e377ac02a9) | github-actions[bot] |
| 2026-12-15 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/445968c7cba5ac5517dee4991b05f5a477c26e8a) | github-actions[bot] |
| 2026-12-15 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/a0950eefe1ca764522d3fb4ded00f093ba54374a) | github-actions[bot] |
| 2026-12-15 | [Replace datacircle MCP with infracircle (devtools) (#2022)](https://github.com/davila7/claude-code-templates/commit/9ced08e2d8e66b9a208ea67184440fe94e8e3a14) | waynehamadi |
| 2026-12-15 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/b6a760082939ea4fcac10c6a5d642082c0a1c640) | github-actions[bot] |
| 2026-12-15 | [Add AllRatesToday remote MCP component (web-data) (#1941)](https://github.com/davila7/claude-code-templates/commit/f9b98c650b66ad3600d0446243c93130795c692d) | cahthuranag |
| 2026-12-15 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/31db20bd45b06c4a4e3acd858dfbca6b994967e2) | github-actions[bot] |
| 2026-12-15 | [Add MemoryWard MCP to devtools (#2094)](https://github.com/davila7/claude-code-templates/commit/3cf9746257fdd5fa85ad09267074104836a4a18d) | mohedwa1234-rgb |
| 2026-12-15 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/fba7229ac1a1131c90424d89f59a03891858ecbb) | github-actions[bot] |
| 2026-12-15 | [feat(hooks): subagent-report-verify warns when a subagent's changed-f…](https://github.com/davila7/claude-code-templates/commit/8cda726510312487f44dd25a0c8a892d7376861e) | armanberkcan |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
