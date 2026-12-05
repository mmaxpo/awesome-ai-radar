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
| ⭐ **Stars** | 34.8k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [669](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 39% · TypeScript 22% · HTML 11% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 326.5 MB |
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
| 2026-12-05 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/e7d2e4b27ed678da180fbd1f14d7452bb20750d4) | github-actions[bot] |
| 2026-12-04 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/6c4e8d621e509e2be982764886afd0fcfe4d1f0c) | github-actions[bot] |
| 2026-12-04 | [fix(mods): ui/gallery draws its pictures (check after mount, bytes fo…](https://github.com/davila7/claude-code-templates/commit/5771dfa6efdff6685a44f515f78e25672e10128b) | davila7 |
| 2026-12-04 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/dc5fc0d63d5cb15c2424e1c174a84b0587bbc428) | github-actions[bot] |
| 2026-12-04 | [feat(mods): ui/gallery, aitmpl picture cards (Claude Code 2.1.337) (#…](https://github.com/davila7/claude-code-templates/commit/30bedd2f18f2f4429022db3b163248eb2a98d1e1) | davila7 |
| 2026-12-04 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/b3f7377ed6802ba4c944b577562b3a8beb4cb8b0) | github-actions[bot] |
| 2026-12-04 | [fix(skills): pqc check review fixes (port 80, SPF all qualifier, unte…](https://github.com/davila7/claude-code-templates/commit/7a8005e0e4c8fb06a59aa4995a021ae6426c1be6) | davila7 |
| 2026-12-04 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/22109a58b67ac0be6558e74a0ae9a8770827f934) | github-actions[bot] |
| 2026-12-04 | [feat(skills): post-quantum-cryptography-check, a read-only PQC and TL…](https://github.com/davila7/claude-code-templates/commit/fdb1b33fb6bb276e74cbb634a10ea8f4a0a5fced) | davila7 |
| 2026-12-04 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/da46ea4eac4efe800211b7e824df6d93b20b292d) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
