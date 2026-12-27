# stablyai/orca

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Run a fleet of coding agents (Claude Code, Codex) in parallel |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 216.1k |
| 🍴 **Forks** | 14.1k |
| 🐞 **Open issues + PRs** | [14.3k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `openclaw` `runtime` `swarm` `ade` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.324](https://github.com/stablyai/orca/releases/tag/v1.4.324) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6423.7 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.324](https://github.com/stablyai/orca/releases/tag/v1.4.324)
<sub>2026-12-27 · today</sub>

> **GitHub tasks to bots, more obvious agent-controlled browser tabs, saving videos on Android**
> Kick off a bot to work on a GitHub issue or pull request straight from the **Tasks** page. You can also spot browser tabs an agent is driving at a glance and save workspace videos to your Android gallery.
> > 💡 **Tip — Speed up terminal typing on remote servers:** Open **Settings → Terminal → Terminal interaction** and set **Predict typing in remote terminals** to **Auto**.
> >
> > 💡 **Tip — Let an agent use Orca's browser:** In **Settings → Browser → Agent browser use**, install the **Browser Use skill**. Then ask an agent to open your local app in Orca's browser and test a flow.
> >
> …

### [android-v0.0.85](https://github.com/stablyai/orca/releases/tag/android-v0.0.85) — Orca Mobile Android android-v0.0.85 _(pre-release)_
<sub>2026-12-27 · today</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.85 builds on 0.0.84. For the big picture, read the [0.0.84 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.84). This release adds:
> - **Save workspace videos to your gallery:** On Android 10+, a workspace video's preview menu includes **Save video** to copy it to `Movies/Orca`. **Needs a mobile app update** (this release); not delivered over the air, and your computer needs the latest Orca too.
> - **Your computers and projects in your order:** Home keeps your most recently opened computers first and auto-connects them first, and **Sessions > Workspaces** follows each computer's manual desktop project order. **Needs a mobile app update** (this release); not delivered over the air.
> - **Smoother chats, scrolling, and worker banners:** Chats keep unsent answers and queued messages across tab switches and reconnects, hold your place when scrolling up past new messages, find new files in `@`, and show a clearer worker countdown banner. On narrower layouts, a bot's **Items** opens as a full page. Arrives over the air once your computer runs the latest Orca.
> …

### [mobile-ios-symbols-v0.0.84](https://github.com/stablyai/orca/releases/tag/mobile-ios-symbols-v0.0.84) — Orca Mobile iOS symbols mobile-ios-symbols-v0.0.84 _(pre-release)_
<sub>2026-12-25 · yesterday</sub>

> Source maps and debug symbols for Orca Mobile iOS crash reports. Install the app from the App Store or TestFlight.

### [android-v0.0.84](https://github.com/stablyai/orca/releases/tag/android-v0.0.84) — Orca Mobile Android android-v0.0.84 _(pre-release)_
<sub>2026-12-25 · yesterday</sub>

> **Pin bots on Home, Enter key in terminal, and live workflow progress**
> Keep favorite bots, group chats, and folders pinned at the top of Home, tap Enter directly from the phone terminal toolbar, and follow live workflow progress and agents right inside chat.
> **New in this release**
> - 📌 **Pin bots, group chats, and folders:** Pin your most-used bots, group chats, and folders to the top of Home, with collapsible Pinned sections for quick access.
> - ⌨️ **Enter in the terminal toolbar:** Replaces History with a dedicated **Enter** button right in the phone terminal toolbar for faster command entry.
> - ⚡ **Live workflow progress in chat:** Follow workflow phases, progress bars, and active agents directly in chat, and tap finished agents or workflows (`N done`) to open them anytime.
> …

### [v1.4.323](https://github.com/stablyai/orca/releases/tag/v1.4.323)
<sub>2026-12-25 · yesterday</sub>

> **Pinned bots, clearer “Needs You” badges, Claude subagent tracking**
> Pin your favorite bots, see which ones need you and track Claude subagents in ultramode. Codex chats with large images scroll more smoothly, and remote terminals open faster when the server is busy.
> > 💡 **Tip** — Press **⌘⇧T** on Mac or **Ctrl+Shift+T** on Windows and Linux to reopen a closed chat.
> >
> > **Missing Claude Opus 5.6?** Run `claude update` in a terminal.
> **New in this release**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(agent-sessions): keep each conversation's own saved launch settin…](https://github.com/stablyai/orca/commit/990ede1f44e71364088cdfbd205131121ea37bb6) | brennanb2025 |
| 2026-12-27 | [fix(agent-hooks): start WSL hook relays at startup for distros with l…](https://github.com/stablyai/orca/commit/e7841e5d5179d97f7df36f212070ea4da0eaabe8) | brennanb2025 |
| 2026-12-27 | [fix(ssh): stop retrying a server build that never starts on a host (#…](https://github.com/stablyai/orca/commit/b7cef53d024f1911aa07c356d5a609d3f9f711e1) | nwparker |
| 2026-12-27 | [fix(chat): keep work open while reading and smooth turn transitions (…](https://github.com/stablyai/orca/commit/f9ea96cc1e142b5b2a1dbeccf6afc85becf8e594) | nwparker |
| 2026-12-27 | [fix(daemon): keep waiting for a running macOS terminal host until the…](https://github.com/stablyai/orca/commit/aa1092ee419b6216166e42db663ab1b2c4fb9975) | innocarpe |
| 2026-12-27 | [fix(chat): avoid freezing on long replies that start with bold italic…](https://github.com/stablyai/orca/commit/06ed02959aa40888ead38db6961a06667a1de08c) | nwparker |
| 2026-12-27 | [fix(history): recover saved Claude messages behind title-only transcr…](https://github.com/stablyai/orca/commit/e2d224cefc7269441d4e53202308567052d615e9) | Quan-030 |
| 2026-12-27 | [fix(agent-hooks): let WSL hooks read rotated Windows endpoint.cmd aft…](https://github.com/stablyai/orca/commit/f27113748b24832988f9ecfbbc8f6afbade45285) | brennanb2025 |
| 2026-12-27 | [fix(editor): recover unsaved text when a paired desktop renames a loc…](https://github.com/stablyai/orca/commit/11d1b0e052666926cd41a08c4cc66831ff9fedb9) | Laxenade |
| 2026-12-27 | [fix(pdf): restore keyboard focus in Find (#86520)](https://github.com/stablyai/orca/commit/43b6fc393a639ace9fa24724944d0a036aa64fde) | kuldeeprajput-dev |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
