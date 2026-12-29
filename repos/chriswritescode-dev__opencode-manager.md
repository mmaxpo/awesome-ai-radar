# chriswritescode-dev/opencode-manager

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/chriswritescode-dev/opencode-manager)

> A self-hosted command center for OpenCode. Sessions, git, terminal, and schedules in one web app, from your phone or desktop. 

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | OpenCode sessions, git and terminal in one web app |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 1.1k |
| 🍴 **Forks** | 137 |
| 🐞 **Open issues + PRs** | [25](https://github.com/chriswritescode-dev/opencode-manager/issues) |
| 💻 **Languages** | TypeScript 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent` `web` `mobile` `ai-agents` `ai-coding` `coding-agent` `developer-tools` `docker` `llm` `opencode` `pwa` `react` `remote-development` `self-hosted` `terminal` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2025-11-24 |
| 📦 **Latest release** | [v1.2.1](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.1) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 40.3 MB |
| 🌐 **Website** | https://opencodemanager.app |

## 📦 Recent releases

### [v1.2.1](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.1) — OpenCode Manager v1.2.1
<sub>2026-12-26 · 3d ago</sub>

> **Highlights**
> - **Background session popups** on desktop and mobile when another session needs permission, asks a question, or finishes. Includes inline replies, dictation, queued popups with a “more” badge, muted and automated session filtering, and mobile bottom sheets.
> - **Runtime requirement:** OpenCode Manager now requires **Bun >= 1.4.0** to avoid a fetch abort memory leak.
> **What's Changed**
> **Features**
> - **feat: unified background session popups on desktop and mobile (#534)**
> …

### [v1.2.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.0) — OpenCode Manager v1.2.0
<sub>2026-12-22 · 7d ago</sub>

> **Highlights**
> - **Two-surface mobile/PWA experience**: swipe session drawer, morphing composer with inline permission and form docks, session details sheet, media/files/links browser, unified dictation/TTS, and iOS PWA fixes.
> - **Native OpenCode pairing**: Manager and linked-server pairing now align with OpenCode connect links and QR payloads, with re-pairing and automatic token renewal.
> - **Transcript verbosity levels**: TUI-style low/medium/high layouts, activity grouping, shortcut cycling, and TUI import mapping.
> - **Cross-server sessions and Catch Up**: cross-server pinning, recents, bulk discard, unread previews, and per-schedule inbox control.
> - **Read-only remote file browser** for linked OpenCode servers.
> …

### [v1.1.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.1.0) — OpenCode Manager v1.1.0
<sub>2026-10-26 · 2mo ago</sub>

> **Highlights**
> - **Linked OpenCode servers**: pair any machine running `opencode serve` with `ocm link` and a QR code, then run sessions, terminals, schedules, multi-runs, goals and permission modes on it from Manager. Linked servers' projects appear on the home page.
> - **Repository secrets and variables**: GitHub Actions–style global, repository and environment secrets and variables, mapped through `.ocm/project.json` into agent shells, terminals, project actions and sandboxed shells, with secret values masked in tool output.
> - **QR device pairing**: Settings → Account → Connect a device signs in a phone or browser with a QR code, each with its own session.
> - **Sandboxed schedules**: a schedule can run each run in its own microVM, with optional CPU and memory limits.
> - **Voice conversation mode**: hands-free talk with the agent from the composer, with replies read aloud (now also on iOS).
> …

### [v1.0.1](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.0.1) — OpenCode Manager v1.0.1
<sub>2026-10-16 · 2mo ago</sub>

> **Highlights**
> - **Active work**: one place to see which sessions need input, are running, or finished recently, across every repository. It appears as an Activity tool on the desktop tool rail, as an Active tab in the session picker, and at the top of the mobile More drawer.
> - **Per-session sandboxing**: each sandboxed session runs its agent shell in its own microVM, which mounts only that session's repository or worktree. You can toggle it per session from the composer and set CPU and memory per session.
> - **Agent-built change walkthroughs**: a separate walkthrough agent session reads the diff and builds an interactive HTML walkthrough. You can stop it, refine it, or open its session.
> - **HTML artifacts**: an agent can write a self-contained HTML page and show it inline in the chat with the `ocm` tool's `show_artifact` action.
> - **Session picker tabs**: switch between Active, Sessions and Projects with `Ctrl+S`.
> …

### [v1.0.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.0.0) — OpenCode Manager v1.0.0
<sub>2026-10-09 · 2mo ago</sub>

> **Highlights**
> - **Desktop tool panel**: Files, Source Control, Terminal, Walkthrough, Preview, MCP, Skills, Actions and Schedules dock in a right-side panel on desktop. Mobile keeps its drawers.
> - **Change walkthroughs**: an agent explains a session's changes stop by stop. You can walk through the session, uncommitted, staged, unstaged, branch or pull request changes, and an agent can open the walkthrough itself.
> - **Multi-run fusion**: combine two to five completed multi-run results into one fused session, from a new runs sheet.
> - **App-wide keyboard shortcuts**, with import of your OpenCode TUI keybinds.
> - **Model selection that matches the TUI**: chat, schedules, agents, the goal auditor and the walkthrough all share the TUI's model preferences, favorites and recents.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #538 from chriswritescode-dev/feat/usage-analytics…](https://github.com/chriswritescode-dev/opencode-manager/commit/f391fcd7279ad05699242a7408972b6c5b42bb1e) | chriswritescode-dev |
| 2026-12-28 | [Fix usage tooltip wrapping and headline type token found validating O…](https://github.com/chriswritescode-dev/opencode-manager/commit/2637bbea28e1a3748e35c6049c47adf6107f4617) | Forge Sandbox |
| 2026-12-28 | [Fix usage totals, hero card and bar tooltip found validating OM-270](https://github.com/chriswritescode-dev/opencode-manager/commit/983eff6acc07ae30c72ac1a59cb675c1ff44d130) | Forge Sandbox |
| 2026-12-28 | [Bound session usage requests and fix usage chart sizing](https://github.com/chriswritescode-dev/opencode-manager/commit/d9ee3df490d8410d0da4835b7c4ca15d25f3a28c) | chriswritescode-dev |
| 2026-12-28 | [End-to-end proof, full checks and proposals](https://github.com/chriswritescode-dev/opencode-manager/commit/4d44d607979ae6350e1616d0be19c440f36cbbf7) | chriswritescode-dev |
| 2026-12-28 | [Session usage summary](https://github.com/chriswritescode-dev/opencode-manager/commit/dc3f461a55eae49010dca79e8f282c63be35f053) | chriswritescode-dev |
| 2026-12-28 | [Global Usage dashboard](https://github.com/chriswritescode-dev/opencode-manager/commit/6777359664dec629b30d58b46b9ea13bf6b3d2c9) | chriswritescode-dev |
| 2026-12-28 | [Session usage API](https://github.com/chriswritescode-dev/opencode-manager/commit/95bec098011b8637d3cee60c01f327f5ac696cf2) | chriswritescode-dev |
| 2026-12-28 | [Usage report API](https://github.com/chriswritescode-dev/opencode-manager/commit/eab4fe9a8c093dfe2bdb19d494fe97cd711af8e9) | chriswritescode-dev |
| 2026-12-26 | [Merge pull request #535 from chriswritescode-dev/feat/customizable-po…](https://github.com/chriswritescode-dev/opencode-manager/commit/9d7b4d4cf6be43e43f58ca3d655eeda8f30c2473) | chriswritescode-dev |

[See all commits ↗](https://github.com/chriswritescode-dev/opencode-manager/commits)

## ⬇️ Get it

```bash
git clone https://github.com/chriswritescode-dev/opencode-manager.git
```
