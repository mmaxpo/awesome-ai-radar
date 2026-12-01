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
| ⭐ **Stars** | 149.4k |
| 🍴 **Forks** | 9.6k |
| 🐞 **Open issues + PRs** | [10.3k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4027.6 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286)
<sub>2026-12-01 · today</sub>

> **Fixed workspace sidebar shifting on hover, smarter bots & mobile polish ✨**
> This release builds on [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285) with a fix for the workspace sidebar shifting on hover, clearer group chat bot controls, smoother mobile messaging, and localization fixes across connectors and agent tools.
> - 🗂️ **Fixed workspace sidebar shifting on hover:** Kept the worktree sidebar scrollbar visible when overflowing with a thin rounded thumb, stopping rows from shifting when hovering over the sidebar.
> - 🤖 **Better bot routing & group chats:** Open bot item chips directly in the group's Items panel, enforce room boundaries for group requests, accept lowercase RRULE schedule keywords, and keep CJK ask reasons cleanly formatted.
> - 💬 **Cleaner session details & tabs:** Show a single resume button for native chats in AI Vault session details and stop generated tab titles cleanly at full-width sentence punctuation.
> - 📱 **Smoother mobile experience:** Acknowledge saved chat sends promptly before a slow agent starts, keep underscores intact inside words in mobile Markdown notes, and prevent push alerts from splitting emojis.
> …

### [android-v0.0.73](https://github.com/stablyai/orca/releases/tag/android-v0.0.73) — Orca Mobile Android android-v0.0.73 _(pre-release)_
<sub>2026-12-01 · today</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.73 builds on 0.0.72. For the big picture, read the [0.0.72 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.72). This release adds:
> - **A redesigned phone app:** Every list, bar, sheet and chat now uses one set of text sizes, spacing and motion. Agent questions and approvals share one answer card, and the terminal uses the chat composer's input.
> - **Faster:** Terminal output, chat, the remote browser and encrypted connections are faster, and hidden screens do less work.
> - **Updating your computer:** When something needs a newer Orca on your computer, the phone names it and offers Update in place. You can also update the servers a computer reaches from Edit computer.
> …

### [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285)
<sub>2026-12-01 · today</sub>

> **Native file watcher, MCP support & bot workflow polish ✨**
> This release builds on [v1.4.284](https://github.com/stablyai/orca/releases/tag/v1.4.284) with a native Rust file watcher turned on by default, MCP server support across Orca, faster chat switching, and improvements across bots, browser tabs, and mobile.
> - ⚡ **Native Rust file watcher by default:** Orca now uses the native `orca-sidecar` file watcher across platforms for lower overhead and smoother watch recovery.
> - 🧠 **MCP servers & shared Codex persistence:** Add MCP servers directly in Orca, keep shared Codex servers across restarts, and view agent tools immediately while slow connections recover.
> - 💬 **Faster chat switching & cleaner cards:** Previously visited chats stay loaded for faster reopening, usage-limit notices share one compact dock card, and image carousels render inline across surfaces.
> - 🌐 **Remote browser annotations & tab polish:** Use the Annotate, Grab, and Draw palette on remote browser pages, with cleaner extension loading and held-prompt status indicators.
> …

### [v1.4.284](https://github.com/stablyai/orca/releases/tag/v1.4.284)
<sub>2026-11-30 · yesterday</sub>

> **Mobile project setup, unified status-bar pill & lighter performance**
> This is our second release today. See [v1.4.283](https://github.com/stablyai/orca/releases/tag/v1.4.283) for earlier updates, including lower desktop memory and background work, improved mobile terminal input, a cleaner pull request review view, and steadier bot chats.
> - 📱 **Create projects from your phone.** Add, clone, or create projects and folder workspaces from New workspace.
> - 🧾 **One status-bar pill for resumes and updates.** Agents ready to resume and pending updates share one compact pill.
> - ⚡ **Lighter memory and storage.** Orca lazy-loads usage stores, compacts databases in place, and removes chats with deleted workspaces.
> - 🧠 **Fresher logins & Antigravity usage note.** Logins stay in sync automatically, and the usage menu includes an explainer note that Antigravity's quota isn't shown; we'll bring Antigravity quota back with user opt-in.
> …

### [v1.4.283](https://github.com/stablyai/orca/releases/tag/v1.4.283)
<sub>2026-11-30 · yesterday</sub>

> **Faster Orca, a clearer pull request view and steadier bot chats**
> **Note about the recent release.** We removed Antigravity usage checking based on the Antigravity team’s guidance.
> - ⚡ **Reduce background work on desktop.** Orca loads more components when needed and uses less memory for terminal scrollback, caches and inactive worktrees.
> - ⌨️ **Improved terminal input on mobile.** Update your paired computer to Orca v1.4.283 to receive the improvement on your phone through an over-the-air update.
> - 🔀 **Review pull requests with more room for the diff.** The pull request page has a compact header, a files toolbar and a status strip.
> - 💬 **Keep your bot chats ready to use.** Chats retain their tools across an Orca restart or update, and Needs you items group the question and answers in one panel.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(daemon): hold Rust orca-terminal-host default-on rollout on macOS…](https://github.com/stablyai/orca/commit/70ea3e3e9a602926fac2c203abec77f52584fca6) | nwparker |
| 2026-12-01 | [feat(settings): align About Servers row and flatten Channel switcher …](https://github.com/stablyai/orca/commit/567b70426d75304c4d270e4e5a6436f6e9ba4191) | orca-remote-automation[bot] |
| 2026-12-01 | [Unify live worker badges in dock, tray and mail (#54398)](https://github.com/stablyai/orca/commit/f6873f0cae0701af2cc9eb62f5b83bbacc6e0df8) | brennanb2025 |
| 2026-12-01 | [fix(settings): hide sign-ins a paired server with nothing set up cann…](https://github.com/stablyai/orca/commit/d810a1a7d491f551e73e79797e054e45d2ad53e8) | Jinwoo-H |
| 2026-12-01 | [perf(native-chat): append streamed text deltas (#53973)](https://github.com/stablyai/orca/commit/c65255ccac7a1e2fee57adab6efec85073c292ff) | brennanb2025 |
| 2026-12-01 | [Tell a bot request's sender once when its chat's agent never started …](https://github.com/stablyai/orca/commit/216f7c1d736ea2707769decf5a016edffe65748c) | AmethystLiang |
| 2026-12-01 | [feat(profiles): support OS-managed sign-in policy (#54397)](https://github.com/stablyai/orca/commit/0cc6ccd5055f966442b95ed348e4813afb92ba0e) | nwparker |
| 2026-12-01 | [fix(daemon): make Unix live handover export+retire atomic and never k…](https://github.com/stablyai/orca/commit/b3fe973b7bfd2290fae59143d0797b7f903af6af) | nwparker |
| 2026-12-01 | [perf(agent-session): scope pane conversation scans to affected worksp…](https://github.com/stablyai/orca/commit/8eabca2c52727201921b2cce630b046879068b49) | brennanb2025 |
| 2026-12-01 | [feat(antigravity): enable usage tracking by default (#54408)](https://github.com/stablyai/orca/commit/8ab71e14123a14ad22f23ef282af796ef3a1eaa3) | AmoabaKelvin |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
