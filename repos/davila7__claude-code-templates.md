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
| 💻 **Languages** | Python 39% · TypeScript 20% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 372.5 MB |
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
| 2027-01-02 | [fix(jobs): exclude Coupang's internal-transfer board (#2473)](https://github.com/davila7/claude-code-templates/commit/9b9b93cbbb188f046af18aa828929ad7bcb34d46) | davila7 |
| 2027-01-02 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/9eb5ea528df84a40c29aeb61388b38a0e5408d0b) | github-actions[bot] |
| 2027-01-02 | [feat: discover jobs and certifications with Exa, read courses from Cl…](https://github.com/davila7/claude-code-templates/commit/ef4bdfb6574be28d504e13ed01d5f4b683e74cdc) | davila7 |
| 2027-01-01 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/5f9af00cc8687559e405dcab2e6062e3f738b0fb) | github-actions[bot] |
| 2027-01-01 | [feat(skills): add audit-supabase-security (#2465)](https://github.com/davila7/claude-code-templates/commit/f502dc6c84412324cb5edbaac0401c14805e60dc) | davila7 |
| 2027-01-01 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/76a04bcc436142459417fab9fe91fb121df967eb) | github-actions[bot] |
| 2027-01-01 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/3e62155cdfbe5a55420b2a6dffaf83c9f6161604) | github-actions[bot] |
| 2026-12-31 | [1.35.3](https://github.com/davila7/claude-code-templates/commit/8fdceafc6772d135314bfebaa02d473261a6a0bc) | davila7 |
| 2026-12-31 | [fix(cli): install only names the catalog resolves; retire --chats](https://github.com/davila7/claude-code-templates/commit/7427bcebaa653d9126df2d7443fefa400dbefdcc) | claude |
| 2026-12-31 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/750ee5d6db9717f760212a88169580b12820dd5b) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
