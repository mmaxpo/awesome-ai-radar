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
| ⭐ **Stars** | 35.3k |
| 🍴 **Forks** | 4.5k |
| 🐞 **Open issues + PRs** | [974](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 363.7 MB |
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
| 2026-12-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/343c3cfbc3fa563d72765388dfc94c24dae64ba8) | github-actions[bot] |
| 2026-12-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/efc6eff0db78a07514c0927481b7a4231185a381) | github-actions[bot] |
| 2026-12-29 | [Add GivAgent development skill (#1897)](https://github.com/davila7/claude-code-templates/commit/a1f42784d9eef04e50266c8045aecf283d49be41) | seankwon816 |
| 2026-12-29 | [Add ovenlight skill (web-development) as an external skill (#1899)](https://github.com/davila7/claude-code-templates/commit/d59b4e779e0f031f78ea49beb8ee7bad1530a922) | dimitricole |
| 2026-12-29 | [Add node9 MCP (devtools) (#1900)](https://github.com/davila7/claude-code-templates/commit/66c2de823f0d285da76183c55f8b8779b2aff24f) | node9ai |
| 2026-12-29 | [Add CraftCamp Web Intelligence hosted Apify MCP server (web-data) (#1…](https://github.com/davila7/claude-code-templates/commit/ea7a8dccc71349395efceb2f2a40d929672bdd37) | CraftCamp1 |
| 2026-12-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/bb7d41f668b3ba6311e3c9dcb20bb727964b72c6) | github-actions[bot] |
| 2026-12-29 | [smstunnel MCP: pin 1.2.0 (scheduled texts) (#1902)](https://github.com/davila7/claude-code-templates/commit/84e1ac3a1391d59a41ac1c9d64af66050f0fa89a) | narcisbodea |
| 2026-12-29 | [feat(skills): add security/mcp-config-guard skill (#1904)](https://github.com/davila7/claude-code-templates/commit/9efc6dbf9a2f86a518df9e65bd0fb1245ce824da) | CraftCamp1 |
| 2026-12-29 | [Update ysskrishna thinking skills to 2026.11.15 (#1906)](https://github.com/davila7/claude-code-templates/commit/5fe882a8fa5d1fba414ffbe37dcc0719d367cb0c) | ysskrishna |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
