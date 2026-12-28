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
| 🐞 **Open issues + PRs** | [983](https://github.com/davila7/claude-code-templates/issues) |
| 💻 **Languages** | Python 38% · TypeScript 22% · HTML 12% · JavaScript 11% · TeX 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `anthropic` `anthropic-claude` `claude` `claude-code` `agent-skills` `ai-agents` `claude-code-plugins` `cli` `mcp` `registry` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-07-04 |
| 📦 **Latest release** | [v1.29.7](https://github.com/davila7/claude-code-templates/releases/tag/v1.29.7) — 2026-10-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 359.3 MB |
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
| 2026-12-28 | [chore: Update star history chart](https://github.com/davila7/claude-code-templates/commit/2f747ab552bd4e5e3f8ff1c9759b7d70c7c1d130) | github-actions[bot] |
| 2026-12-28 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/65d117bf7911250e068f3232c5aec997721c6dbe) | github-actions[bot] |
| 2026-12-27 | [Hide component share-card downloads under 100 and lift the stats row …](https://github.com/davila7/claude-code-templates/commit/50d0f4d4e49cb0fafac41a5246d27612c6403138) | davila7 |
| 2026-12-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/0645e61d3031d4fcfae5474626a34ee7ccbff841) | github-actions[bot] |
| 2026-12-27 | [feat(skills): add move-my-stack-to-cloudflare, a Cloudflare migration…](https://github.com/davila7/claude-code-templates/commit/7e6af71ff3e3eb9f567839d7be44f525bfc2e919) | davila7 |
| 2026-12-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/f840c3981da4ed9cfc5acb2067cecfd32144fb1f) | github-actions[bot] |
| 2026-12-27 | [chore: Update component content](https://github.com/davila7/claude-code-templates/commit/2dd3ed981d5462fc4ac2937b654efea6757ad3ed) | github-actions[bot] |
| 2026-12-27 | [Add skill: marketing/get-quoted (external) (#2263)](https://github.com/davila7/claude-code-templates/commit/c2788592b8440a01164c271dbc940ee149c0ab4b) | In-Motion-Marketing |
| 2026-12-27 | [feat(mcps): add supaseo-mcp GEO/SEO technical audit server (#2226)](https://github.com/davila7/claude-code-templates/commit/89f717a251b4e23873edc02847f20a19b998a8bd) | Learnmore-smart |
| 2026-12-27 | [chore: Update components and trending data](https://github.com/davila7/claude-code-templates/commit/c6aefc6bf6b91f0d0719ec07fddc8f9443566109) | github-actions[bot] |

[See all commits ↗](https://github.com/davila7/claude-code-templates/commits)

## ⬇️ Get it

```bash
git clone https://github.com/davila7/claude-code-templates.git
```
