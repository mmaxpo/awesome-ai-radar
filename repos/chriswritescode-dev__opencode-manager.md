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
| 🐞 **Open issues + PRs** | [23](https://github.com/chriswritescode-dev/opencode-manager/issues) |
| 💻 **Languages** | TypeScript 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent` `web` `mobile` `ai-agents` `ai-coding` `coding-agent` `developer-tools` `docker` `llm` `opencode` `pwa` `react` `remote-development` `self-hosted` `terminal` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2025-11-24 |
| 📦 **Latest release** | [v1.2.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.0) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 39.8 MB |
| 🌐 **Website** | https://opencodemanager.app |

## 📦 Recent releases

### [v1.2.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.0) — OpenCode Manager v1.2.0
<sub>2026-12-22 · 3d ago</sub>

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

### [v0.21.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v0.21.0) — OpenCode Manager v0.21.0
<sub>2026-10-05 · 2mo ago</sub>

> **Highlights**
> - **One-line install** — `curl -fsSL https://opencodemanager.app/install | sh` sets up and starts OpenCode Manager with Docker. No clone and no `.env` required.
> - **Integrated terminal and project actions** — run shells, dev servers and watchers from the WebUI, including on mobile.
> - **Session automation** — per-session auto-accept, session goals that keep working until an objective is met, and multi-run across up to five models.
> - **Expanded source control** — worktrees from existing branches, merge or cherry-pick integration, stashes, conflict continue/abort, AI commit messages and git identities.
> - **Docs moved to [opencodemanager.app/docs](https://opencodemanager.app/docs)**.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Merge pull request #534 from chriswritescode-dev/feat/background-sess…](https://github.com/chriswritescode-dev/opencode-manager/commit/468ddb4095392b08e8117b6323ce3ab34a149851) | chriswritescode-dev |
| 2026-12-25 | [fix: harden popup token tracking, opt-out loading, and custom Escape](https://github.com/chriswritescode-dev/opencode-manager/commit/b80dd22dd2f34ed0a2f2e8b0d00a74bcd0824153) | chriswritescode-dev |
| 2026-12-25 | [feat: add popup dictation and exclude automated sessions](https://github.com/chriswritescode-dev/opencode-manager/commit/1bb6789636d0c9e0a3add1cce5ac9003f01bec60) | chriswritescode-dev |
| 2026-12-25 | [Fix background session popup defects found validating feat/background…](https://github.com/chriswritescode-dev/opencode-manager/commit/66a70d0e46f9fea5c2d320c549d41422c09e0886) | Forge Sandbox |
| 2026-12-25 | [feat: add background session popups for desktop and mobile](https://github.com/chriswritescode-dev/opencode-manager/commit/0e4a46b1f40eb24477c2c63e32cc00808ae3a0a7) | chriswritescode-dev |
| 2026-12-23 | [Merge pull request #532 from chriswritescode-dev/fix/require-bun-1-4](https://github.com/chriswritescode-dev/opencode-manager/commit/d24bcb5685abf3f7ddac6b1cdb5dd7f3140f11fa) | chriswritescode-dev |
| 2026-12-23 | [fix(docker): skip persisted Bun floor removal when BUN_MIN_VERSION is…](https://github.com/chriswritescode-dev/opencode-manager/commit/69dfec300aa359c4f94ea70f8ba4a69d1c5952f8) | chriswritescode-dev |
| 2026-12-23 | [fix(runtime): require Bun >= 1.4.0 to prevent fetch abort memory leak](https://github.com/chriswritescode-dev/opencode-manager/commit/946364e5f93918f3cf75e7f00310018d7673a1e6) | chriswritescode-dev |
| 2026-12-22 | [Merge pull request #529 from chriswritescode-dev/chore/release-1.2.0](https://github.com/chriswritescode-dev/opencode-manager/commit/3ffe7eba13abf3628a6e96c02dfdeb62fc2e02be) | chriswritescode-dev |
| 2026-12-22 | [test: make sandbox and TTS tests portable and deterministic](https://github.com/chriswritescode-dev/opencode-manager/commit/9630e8996c43787d8328f84206c24b873d426a02) | chriswritescode-dev |

[See all commits ↗](https://github.com/chriswritescode-dev/opencode-manager/commits)

## ⬇️ Get it

```bash
git clone https://github.com/chriswritescode-dev/opencode-manager.git
```
