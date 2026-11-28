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
| ⭐ **Stars** | 34.2k |
| 🍴 **Forks** | 4.1k |
| 🐞 **Open issues + PRs** | [595](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 21% · HTML 12% · JavaScript 11% · TeX 7% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 312.4 MB |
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
| 2026-11-28 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/0f656c8787b3e60862e8f054d268d060871aa0b4) | github-actions[bot] |
| 2026-11-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/f895228e66280e2ce70f55730d189475514f34da) | github-actions[bot] |
| 2026-11-27 | [feat(mcps): declare and show what an MCP server provides, and publish…](https://github.com/davila7/claude-code-templates/commit/52f63830b530ac7206602a6181cebbfdbb806ae3) | davila7 |
| 2026-11-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/452f1d6795319fa16e960d45d05edd8e8f2fce92) | github-actions[bot] |
| 2026-11-27 | [Add official Kling regional MCP plugins (#1644)](https://github.com/davila7/claude-code-templates/commit/51f945839eba463749940e84176d8b711e4cbdc4) | Wlain |
| 2026-11-27 | [feat(mcps): add ArchLang remote MCP server (#1739)](https://github.com/davila7/claude-code-templates/commit/5fd7c4db4abd3ba26996052887d41a92d12d424f) | ChanMeng666 |
| 2026-11-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/5aff687f0120bb09030b91010275f971ec8e1278) | github-actions[bot] |
| 2026-11-27 | [Add setting: claude-lean-slim (turn off background requests) (#1638)](https://github.com/davila7/claude-code-templates/commit/0316dce6640d169e4e9b0abed01d5277c9d7c17e) | JacobTheJacobs |
| 2026-11-27 | [Add MailGate MCP server (devtools) (#1729)](https://github.com/davila7/claude-code-templates/commit/97f03335ebd0b3075820e9ec9d7422b41fadff37) | Dicka18 |
| 2026-11-27 | [Add nimply external skill (business-marketing) (#1738)](https://github.com/davila7/claude-code-templates/commit/9e6377941801ac958f3785cc7382a54014077321) | farmanafridi786 |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
