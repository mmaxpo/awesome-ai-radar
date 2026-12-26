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
| 🐞 **Open issues + PRs** | [950](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 356.7 MB |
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
| 2026-12-26 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/cb08c023d4c199525594e5953866ed242fe9a165) | github-actions[bot] |
| 2026-12-25 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/1c7e268428bedd77ebac16662747a78780ea95f3) | github-actions[bot] |
| 2026-12-24 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/2d26f609423074c07bcc5efa5c67e76a331f93de) | github-actions[bot] |
| 2026-12-24 | [Add AgentDrives MCP to devtools (#2158)](https://github.com/davila7/claude-code-templates/commit/ff3d812a54bd0df883172fa12423ca2d43fd5ccf) | agentdrives-bot |
| 2026-12-24 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/19aabd03dbfbd9f1e4f79ce58fd140dca7338dfa) | github-actions[bot] |
| 2026-12-24 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/3f5570b1741196ba9bf8b82dc824a3097a6a7d70) | github-actions[bot] |
| 2026-12-24 | [Add skill: analytics/gtm-setup (external) (#2262)](https://github.com/davila7/claude-code-templates/commit/e06edc5cd4ba070bf120563da0c0497ff49d65f6) | In-Motion-Marketing |
| 2026-12-24 | [Add plugin: observability/traceroot-observability (external) (#2237)](https://github.com/davila7/claude-code-templates/commit/7f86995e7b9e886638469204adfe32ee2e9fdbb5) | TanZeyu |
| 2026-12-24 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/edaf2cefa9898c8fba559b3edf0d7a0f7e080d73) | github-actions[bot] |
| 2026-12-24 | [feat: add ArabyHost hosting and domain plugins (#2260)](https://github.com/davila7/claude-code-templates/commit/661e93e7a05676c85767d7be23002412c5d09497) | arabyhost |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
