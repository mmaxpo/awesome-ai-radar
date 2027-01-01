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
| 🐞 **Open issues + PRs** | [22](https://github.com/chriswritescode-dev/opencode-manager/issues) |
| 💻 **Languages** | TypeScript 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent` `web` `mobile` `ai-agents` `ai-coding` `coding-agent` `developer-tools` `docker` `llm` `opencode` `pwa` `react` `remote-development` `self-hosted` `terminal` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2025-11-24 |
| 📦 **Latest release** | [v1.3.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.3.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 40.4 MB |
| 🌐 **Website** | https://opencodemanager.app |

## 📦 Recent releases

### [v1.3.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.3.0) — OpenCode Manager v1.3.0
<sub>2026-12-30 · yesterday</sub>

> **Highlights**
> - **Usage analytics in Web/PWA (PR #538):** a new **Usage** dashboard with Cost/Tokens toggle, 24h/7d/30d/90d ranges, provider/model breakdowns, filters, cache-savings totals, and all-servers aggregation, plus a per-session usage summary and new Manager usage API endpoints.
> - **Sentence-level text-to-speech overlay (PR #539):** a single read-aloud speaker control in the session header and readable sheets, dialogs and tool panels, with sentence highlighting, a player bar, and improved TTS coordination.
> - **Composer and queue fixes (PR #541):** busy sends now default to steering, queued messages can be steered or cancelled directly from the transcript, and active-session bash mode routes through the shell endpoint.
> - **UX fixes:** toasts now appear at the top-center and reuse Sonner for custom notices, including dismissing the update toast when the app shell unmounts (#536); project search focus and draft-prompt fixes (#537).
> **What's Changed**
> …

### [v1.2.1](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.1) — OpenCode Manager v1.2.1
<sub>2026-12-26 · 6d ago</sub>

> **Highlights**
> - **Background session popups** on desktop and mobile when another session needs permission, asks a question, or finishes. Includes inline replies, dictation, queued popups with a “more” badge, muted and automated session filtering, and mobile bottom sheets.
> - **Runtime requirement:** OpenCode Manager now requires **Bun >= 1.4.0** to avoid a fetch abort memory leak.
> **What's Changed**
> **Features**
> - **feat: unified background session popups on desktop and mobile (#534)**
> …

### [v1.2.0](https://github.com/chriswritescode-dev/opencode-manager/releases/tag/v1.2.0) — OpenCode Manager v1.2.0
<sub>2026-12-22 · 10d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore(release): bump manager to 1.3.0](https://github.com/chriswritescode-dev/opencode-manager/commit/b3df694f9268f85b09aa527ec8c1196a13dcf120) | chriswritescode-dev |
| 2026-12-30 | [Merge pull request #541 from chriswritescode-dev/fix/steer-delivery-a…](https://github.com/chriswritescode-dev/opencode-manager/commit/aa86cfe9043fae8a4a59d5811f7553fad931e60e) | chriswritescode-dev |
| 2026-12-30 | [Merge remote-tracking branch 'origin/main' into fix/steer-delivery-an…](https://github.com/chriswritescode-dev/opencode-manager/commit/f6e4d88cd8b51d3c8c51a16065e3766d143bd6d3) | chriswritescode-dev |
| 2026-12-30 | [Merge pull request #540 from chriswritescode-dev/merge/prs-536-537-539](https://github.com/chriswritescode-dev/opencode-manager/commit/813cc5f545c9e106ca7a8762209633e9f1ffc663) | chriswritescode-dev |
| 2026-12-29 | [test(composer): expect shell endpoint for bash mode while active](https://github.com/chriswritescode-dev/opencode-manager/commit/a771956da83c7c5df990473eab448a104f4aff21) | chriswritescode-dev |
| 2026-12-29 | [fix(composer): route active-session bash mode through shell endpoint](https://github.com/chriswritescode-dev/opencode-manager/commit/433c8784fbfc31bf1bf0832036961ec2e7e16a04) | chriswritescode-dev |
| 2026-12-29 | [fix(composer): default busy sends to steer and add queued message act…](https://github.com/chriswritescode-dev/opencode-manager/commit/cc04fe597ad4dc4f2ebe66f6b216138530a136e7) | chriswritescode-dev |
| 2026-12-29 | [Merge PR #539: feat(tts): single overlay speaker icon with sentence-l…](https://github.com/chriswritescode-dev/opencode-manager/commit/564a9422da591afd541b5da49f6d2c35ca93c653) | chriswritescode-dev |
| 2026-12-29 | [Merge PR #537: fix(session): focus project search and draft prompt](https://github.com/chriswritescode-dev/opencode-manager/commit/7609bc533a38e6b4ccda2b794390b9fee8325e1c) | chriswritescode-dev |
| 2026-12-29 | [Merge PR #536: fix(ui): show all toasts at the top and reuse Sonner f…](https://github.com/chriswritescode-dev/opencode-manager/commit/428abd0977941f25f85cbcee35fab42c688fb723) | chriswritescode-dev |

[See all commits ↗](https://github.com/chriswritescode-dev/opencode-manager/commits)

## ⬇️ Get it

```bash
git clone https://github.com/chriswritescode-dev/opencode-manager.git
```
