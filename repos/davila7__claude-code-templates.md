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
| ⭐ **Stars** | 34.9k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [710](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 12% · JavaScript 10% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 332.8 MB |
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
| 2026-12-08 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/ac80012c31537c54408833f907c9aa034d9dab38) | github-actions[bot] |
| 2026-12-08 | [blog: add Sentry issue to green PR workflow article (#1945)](https://github.com/davila7/claude-code-templates/commit/c490133920bf0175ccdd5396dadf674e1723e3d5) | davila7 |
| 2026-12-07 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/b0fc9e2358eda206570a01f4e016e0ead277233e) | github-actions[bot] |
| 2026-12-07 | [Add skill: productivity/fontego (external) (#1937)](https://github.com/davila7/claude-code-templates/commit/adfce23f6efc0019960732f96711c8a970154189) | joelkm |
| 2026-12-07 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/46474f2690d94d8cac43de13e6c22dc0b98c0935) | github-actions[bot] |
| 2026-12-07 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/adc9bc1a23a134d5acbe3be20a05782ed1df895f) | github-actions[bot] |
| 2026-12-07 | [Add Proofscene remote MCP component (devtools) (#1919)](https://github.com/davila7/claude-code-templates/commit/10c5525ef66ba4c62f56f72ca0175b69dcb7851b) | cstudygh |
| 2026-12-07 | [Add FeedMCP remote MCP component (#1903)](https://github.com/davila7/claude-code-templates/commit/3ad10018c0d8c76a52e552f2b5bc0a306d459e1d) | xiaoming-student |
| 2026-12-07 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/c32802dc95923c5862b12a462c96e61b5dc0ecd4) | github-actions[bot] |
| 2026-12-07 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/8c387862271f9b9a7d54b1a81496c135eccf5a99) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
