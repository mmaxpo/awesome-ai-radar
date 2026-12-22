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
| ⭐ **Stars** | 203.9k |
| 🍴 **Forks** | 13.2k |
| 🐞 **Open issues + PRs** | [15.6k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `openclaw` `runtime` `swarm` `ade` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.319](https://github.com/stablyai/orca/releases/tag/v1.4.319) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 5550.0 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.319](https://github.com/stablyai/orca/releases/tag/v1.4.319)
<sub>2026-12-22 · today</sub>

> **Agent auto updates, experimental threads**
> Orca now keeps Claude Code up to date for you where it can, and reminds you when other agents have updates, so you get new models sooner. Threads, still experimental, give you quick agent conversations right from the left sidebar, with no project or bot to set up.
> 🔑 **DeepSeek Harness (DSH) permission fix:** saved DSH chats set to **Full access** open and keep working, including chats switched between Ask and Full access.
> Plus: bot picture previews, keyboard navigation in Items search, and fixes across chat, settings and mobile.
> > Windows ARM64 stays on version 1.4.317 in this release.
> **New in this release**
> …

### [v1.4.318](https://github.com/stablyai/orca/releases/tag/v1.4.318)
<sub>2026-12-22 · today</sub>

> **Redesigned mobile chat 📱, queued bot messages on quota resets**
> Chats on your phone are easier to read: one clear type scale, fewer boxes, and a card at the end of each turn listing the files it changed. It arrives over the air, nothing to install. Also in this release:
> - Bots send your queued messages as soon as your quota resets
> - Pick a repository in a task folder to get its branch, files and commit box
> - Find in Files regex supports look-around and backreferences
> Plus: shared Codex servers on Windows, Shift+Enter in PowerShell, new chat tools for Telegram and Feishu/Lark bots, and many fixes.
> …

### [mobile-ios-symbols-v0.0.82](https://github.com/stablyai/orca/releases/tag/mobile-ios-symbols-v0.0.82) — Orca Mobile iOS symbols mobile-ios-symbols-v0.0.82 _(pre-release)_
<sub>2026-12-21 · today</sub>

> Source maps and debug symbols for Orca Mobile iOS crash reports. Install the app from the App Store or TestFlight.

### [v1.4.317](https://github.com/stablyai/orca/releases/tag/v1.4.317)
<sub>2026-12-21 · today</sub>

> **Answer your bots right from Items 💬, plus Checks for Bitbucket, Azure DevOps and Gitea**
> Hover a **Needs you** item in the Items panel to answer your bot right in its card, and press Cmd+F / Ctrl+F to search your items. Also in this release:
> - See Bitbucket, Azure DevOps and Gitea pull requests in the Checks tab
> - Stopped WSL distros stay asleep until you open a project or press Refresh
> - The chat history rail is easier to scroll, search and jump back from
> Plus: Codex Sign in again, a Mistral Vibe budget meter, Feishu/Lark through your own gateway and many fixes.
> …

### [mobile-ios-symbols-v0.0.81](https://github.com/stablyai/orca/releases/tag/mobile-ios-symbols-v0.0.81) — Orca Mobile iOS symbols mobile-ios-symbols-v0.0.81 _(pre-release)_
<sub>2026-12-20 · 2d ago</sub>

> Source maps and debug symbols for Orca Mobile iOS crash reports. Install the app from the App Store or TestFlight.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [feat(darwin): replace node-pty libproc reader with out-of-process orc…](https://github.com/stablyai/orca/commit/4fe3b356d0d2f98a3375ccf652ded061158546c5) | nwparker |
| 2026-12-22 | [fix(ai-vault-search): index Antigravity renames that leave the transc…](https://github.com/stablyai/orca/commit/9c11bb40c523ccc1ce22df73a2a0241c17fb1f8f) | agjycxysow |
| 2026-12-22 | [Set up CLI hooks on new profiles only after a choice (#74447)](https://github.com/stablyai/orca/commit/fc41088c62bc9dc387693ae758c74ea58fbf1798) | brennanb2025 |
| 2026-12-22 | [chore(runtime): ramp Bun AOT rollout to 50% on macOS and Linux (#77407)](https://github.com/stablyai/orca/commit/ad05c76f8c4c96192ee4bc992ed132304581d867) | nwparker |
| 2026-12-22 | [test(bots): load the runtime graph before exercising quit vetoes (#77…](https://github.com/stablyai/orca/commit/bbf84844e3244620ffd7c3028a5fa74465ec68be) | nwparker |
| 2026-12-22 | [fix(lark): show known sender names in bot prompts (#77236)](https://github.com/stablyai/orca/commit/80e6767234a0fdd71979ccc9619177964794c099) | A1phaCat |
| 2026-12-22 | [fix(i18n): correct Japanese mistranslations, concatenations, and poli…](https://github.com/stablyai/orca/commit/c4b4f19c94dc5d9e4675f0827184b55944671cdf) | yohangwak |
| 2026-12-22 | [fix(i18n): correct Japanese mistranslations and policy defects in Tas…](https://github.com/stablyai/orca/commit/b661452d05bf11e4a273c77e1f07bcc233f09518) | yohangwak |
| 2026-12-22 | [fix(i18n): correct Japanese mistranslations and terminology in Sideba…](https://github.com/stablyai/orca/commit/a8cee194a2e0eb36c55a415951503d11e4427b39) | yohangwak |
| 2026-12-22 | [fix(i18n): correct Japanese mistranslations, counters, and bot/note w…](https://github.com/stablyai/orca/commit/98805d9bbd6d5c5187323f92c6c91a0f51fadf26) | yohangwak |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
