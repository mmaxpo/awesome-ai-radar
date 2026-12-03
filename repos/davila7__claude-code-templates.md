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
| ⭐ **Stars** | 34.7k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [633](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 323.8 MB |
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
| 2026-12-03 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/5b57a764fbbe0314fadfc33834c4e4df62b764a4) | github-actions[bot] |
| 2026-12-02 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/26a999b59e82b07c191652b4c2b782c841976fff) | github-actions[bot] |
| 2026-12-02 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/c261550c1f2d93aca00f5e9c17447c69083643c2) | github-actions[bot] |
| 2026-12-02 | [Add Bull Estate MCP (real-estate video) (#1834)](https://github.com/davila7/claude-code-templates/commit/831dfe9c1de1ba40b410313bd5884dc85d3fd5e3) | itaydressler |
| 2026-12-02 | [Add the O++ Claude Code plugin to Productivity (#1832)](https://github.com/davila7/claude-code-templates/commit/d535ae3d394b0fb04c582a8a5dc76dc5eda4ceb7) | syntropi |
| 2026-12-02 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/5c177c99a52d180371299a0eac1b2bb87b2ca160) | github-actions[bot] |
| 2026-12-02 | [Add Agro GPS MCP (agriculture) (#1828)](https://github.com/davila7/claude-code-templates/commit/fad5e707619013d895dbbeeeab94932b9990bbec) | DanielRomanMartinez |
| 2026-12-02 | [Add Viewlify MCP (marketing) (#1823)](https://github.com/davila7/claude-code-templates/commit/1fa63f895b0686bd5cd806831a40419d04f6a396) | benjaminb10 |
| 2026-12-02 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/3e02837a654025c57efb375ff6be05a55d5eb1b1) | github-actions[bot] |
| 2026-12-02 | [blog: simplify and link the Supabase migrations article (#1829)](https://github.com/davila7/claude-code-templates/commit/ada07b853ad13a1af7593809c94833bfac32a03c) | davila7 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
