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
| ⭐ **Stars** | 35.1k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [822](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 347.3 MB |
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
| 2026-12-17 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/f03154597224a79e3f1cc19b83858800702f60d2) | github-actions[bot] |
| 2026-12-17 | [agent-development skill: decide skill vs subagent before writing an a…](https://github.com/davila7/claude-code-templates/commit/34f528ac6f182edf86d4eccd0543355f1346e65a) | davila7 |
| 2026-12-17 | [Security page: add the CI/CD checks added since November (#2142)](https://github.com/davila7/claude-code-templates/commit/fa0f04e8bfe47de4b40b82af8c30e9ee69378f82) | davila7 |
| 2026-12-17 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/b279c9af97e79a027bc3db17de28153f3dc3c74f) | github-actions[bot] |
| 2026-12-16 | [feat(dashboard): add a first-use empty state for My Components (#1802)](https://github.com/davila7/claude-code-templates/commit/744d10fc89807f522da9a49f6f4c7a61f5f96afd) | el-frontend |
| 2026-12-16 | [fix(dashboard): add marketplace command copy button (#1800)](https://github.com/davila7/claude-code-templates/commit/130dba87f5223d117aff09704622a86429bb1f38) | el-frontend |
| 2026-12-16 | [fix(dashboard): standardize catalog filter control heights (#1798)](https://github.com/davila7/claude-code-templates/commit/ba7b4e09dda93b3fc657fa631f087224369c24ef) | el-frontend |
| 2026-12-16 | [fix(cli): --dry-run writes nothing for component installs (#1974)](https://github.com/davila7/claude-code-templates/commit/2fa819076c41a7cc813ac665f55e0ba15b644206) | imssurya |
| 2026-12-16 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/b68f4f764e1a84e32ab6d1f4b3fc53532b8fccec) | github-actions[bot] |
| 2026-12-16 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/74c72d4bcf5591565d5c3627c83ba772a07bfee5) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
