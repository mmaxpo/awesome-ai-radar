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
| 🍴 **Forks** | 135 |
| 🐞 **Open issues + PRs** | [20](https://github.com/chriswritescode-dev/opencode-manager/issues) |
| 💻 **Languages** | TypeScript 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent` `web` `mobile` `ai-agents` `ai-coding` `coding-agent` `developer-tools` `docker` `llm` `opencode` `pwa` `react` `remote-development` `self-hosted` `terminal` |
| 🕒 **Last activity** | 2026-12-12 (2d ago) |
| 📅 **Created** | 2025-11-24 |
| 📦 **Latest release** | [v1.1.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.1.0) — 2026-10-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 39.5 MB |
| 🌐 **Website** | https://opencodemanager.app |

## 📦 Recent releases

### [v1.1.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.1.0) — OpenCode Manager v1.1.0
<sub>2026-10-26 · 1mo ago</sub>

> **Highlights**
> - **Linked OpenCode servers**: pair any machine running `opencode serve` with `ocm link` and a QR code, then run sessions, terminals, schedules, multi-runs, goals and permission modes on it from Manager. Linked servers' projects appear on the home page.
> - **Repository secrets and variables**: GitHub Actions–style global, repository and environment secrets and variables, mapped through `.ocm/project.json` into agent shells, terminals, project actions and sandboxed shells, with secret values masked in tool output.
> - **QR device pairing**: Settings → Account → Connect a device signs in a phone or browser with a QR code, each with its own session.
> - **Sandboxed schedules**: a schedule can run each run in its own microVM, with optional CPU and memory limits.
> - **Voice conversation mode**: hands-free talk with the agent from the composer, with replies read aloud (now also on iOS).
> …

### [v1.0.1](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.0.1) — OpenCode Manager v1.0.1
<sub>2026-10-16 · 1mo ago</sub>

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

### [v0.20.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v0.20.0) — OpenCode Manager v0.20.0
<sub>2026-10-03 · 2mo ago</sub>

> **What's Changed**
> **Features**
> - **feat(themes): apply OpenCode color themes app-wide with a settings picker (#364)** — Vendors the 36 OpenCode theme palettes into the shared package (synced via `pnpm themes:sync`), adds a `colorTheme` preference, and applies the theme across messages, repos, sessions, settings, agent colors, git status, and diff viewers through a ThemeProvider. Adds a theme picker to General settings; model quick-select follows the active theme (fixes #355).
> - **feat(themes): drive code block syntax highlighting from active theme** — Code blocks now use the active theme's syntax colors.
> - **feat(files): fullscreen preview, relative markdown links, and preinstalled Chromium (#369)** — Desktop file preview gains a fullscreen toggle with a minimal close control. Relative and absolute markdown links resolve against the previewed file and open in the file browser, while external links open in a new tab. Playwright and Chromium are preinstalled in the Manager image so agents can run browser automation without a project-local install.
> - **feat(opencode-config): redact secrets and add MCP listing to the internal config API (#366)**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [Merge pull request #513 from chriswritescode-dev/feat/opencode-pairing](https://github.com/chriswritescode-dev/opencode-manager/commit/105ed93521986393648758c4839b31358597623a) | chriswritescode-dev |
| 2026-12-12 | [Scope unauthorized session refresh to Manager 401s and avoid empty ca…](https://github.com/chriswritescode-dev/opencode-manager/commit/930b51dd5dd4f2893caaacd4038ed2fab0296950) | chriswritescode-dev |
| 2026-12-12 | [Address PR review findings, support pairing usernames, and refine PWA…](https://github.com/chriswritescode-dev/opencode-manager/commit/8449f0cb15bf51e7b5c569d12a922b7adac2499f) | chriswritescode-dev |
| 2026-12-12 | [Merge pull request #510 from chriswritescode-dev/docs/refresh-readme-…](https://github.com/chriswritescode-dev/opencode-manager/commit/e5d3b2d637eae45ec939a625891dcfe89e0bce6b) | chriswritescode-dev |
| 2026-12-12 | [Merge pull request #515 from chriswritescode-dev/fix/catchup-session-…](https://github.com/chriswritescode-dev/opencode-manager/commit/57f3bc19f3035244c4d9fa7bf4c02e645f4be76f) | chriswritescode-dev |
| 2026-12-12 | [Merge pull request #512 from chriswritescode-dev/fix/pwa-left-edge-swipe](https://github.com/chriswritescode-dev/opencode-manager/commit/e4bb73767bd2209ffdfa5f06b18c59d4a50cfec6) | chriswritescode-dev |
| 2026-12-12 | [Open permission commands in the mobile dock and add swipe-down tool s…](https://github.com/chriswritescode-dev/opencode-manager/commit/0c92571843504bdabc4e4c2b9e6859ec9715703d) | chriswritescode-dev |
| 2026-12-12 | [Preview unread sessions in Catch Up and render tool images inline](https://github.com/chriswritescode-dev/opencode-manager/commit/bca2685c0d5df259c720408b59fea001d20b833a) | chriswritescode-dev |
| 2026-12-12 | [Merge pull request #514 from chriswritescode-dev/fix/auto-scroll-bottom](https://github.com/chriswritescode-dev/opencode-manager/commit/e702f794666264c69699de3e669f7663e9711153) | chriswritescode-dev |
| 2026-12-12 | [Address review findings for click expansion, timeline jumps, and scro…](https://github.com/chriswritescode-dev/opencode-manager/commit/c7a1c0263cf47eb436f249763d4e5f06b4c44447) | chriswritescode-dev |

[See all commits ↗](https://github.com/chriswritescode-dev/opencode-manager/commits)

## ⬇️ Get it

```bash
git clone https://github.com/chriswritescode-dev/opencode-manager.git
```
