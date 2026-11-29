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
| ⭐ **Stars** | 34.3k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [607](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 21% · HTML 12% · JavaScript 11% · TeX 7% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 313.7 MB |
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
| 2026-11-29 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/89e369060ff6558a46d4d267f24188b727c95f84) | github-actions[bot] |
| 2026-11-29 | [feat(skills): add dream-queue end-of-day review skill (#1771)](https://github.com/davila7/claude-code-templates/commit/48a2af19f817c0e6c5792cc21e3f1dc95c909fa2) | davila7 |
| 2026-11-29 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/ef3d5644fdffa0acad7674f2ba6a5b851444a2f6) | github-actions[bot] |
| 2026-11-28 | [docs: explain how to publish an MCP Server Card on your own server (#…](https://github.com/davila7/claude-code-templates/commit/d9d36d1d73e3ed807bc3713b3fbe9124f66ec1cc) | davila7 |
| 2026-11-28 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/ed04f4187ddc6c27fbea6fd75a1988c4abb5b638) | github-actions[bot] |
| 2026-11-28 | [feat(mcps): read remote MCP Server Cards and show a seal on the compo…](https://github.com/davila7/claude-code-templates/commit/6d8e098a749df834fe23cb654db86bd7b32882f4) | davila7 |
| 2026-11-28 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/3cfecfa6df0014f40035178a7fbbc5e66db47376) | github-actions[bot] |
| 2026-11-28 | [feat(mcps): add Straitly MCP server (devtools/straitly) (#1750)](https://github.com/davila7/claude-code-templates/commit/5d18268cd5becba905a9be48178ba91b0806e1aa) | HashimSyedUBC |
| 2026-11-28 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/e9161885286aa56c110c8bf6ffdc23f467e8128e) | github-actions[bot] |
| 2026-11-28 | [Add SerpApi plugin to the plugins list (#1741)](https://github.com/davila7/claude-code-templates/commit/1bc2fb523897df2cf3a8f9da9c618e0d492c3b32) | srujana-madd |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
