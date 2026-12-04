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
| ⭐ **Stars** | 154.9k |
| 🍴 **Forks** | 9.9k |
| 🐞 **Open issues + PRs** | [10.7k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.288](https://github.com/stablyai/orca/releases/tag/v1.4.288) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4179.5 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.288](https://github.com/stablyai/orca/releases/tag/v1.4.288)
<sub>2026-12-04 · today</sub>

> **A new minimal worktree card, Antigravity and DeepSeek in native chat & standalone servers ✨**
> This release brings a new minimal worktree card, richer Antigravity and DeepSeek chats, a smarter Activity inbox, easier standalone servers, and a long list of mobile and browser improvements.
> - 🗂️ **A new minimal worktree card:** Workspace cards get a fresh minimal design alongside the PR focused style. Switch anytime with Card style, next to the Projects header. Deleting several workspaces is faster, and finished dedicated bot worktrees clean themselves up by default.
> - 🌈 **Antigravity and DeepSeek in native chat:** Antigravity chats now show subagents, swarm workers and background commands as cards, offer Approve for me, support /new and steering while a turn runs, and track usage by default with a Usage menu switcher. Native DeepSeek Harness support arrives too.
> - 💬 **Steadier native chats:** Find searches a chat's whole stored history, Codex, Claude, ACP and bot chats keep running across restarts on Windows, chats no longer spin after an update, and the model button shows just the agent icon, model and effort.
> - 📥 **Activity inbox:** Review every Needs you from all your bots in one place. The Activity inbox keeps read rows with Unreads, select and clear, and stays in sync across paired devices. Turn it on in Settings → Experimental → Activity Center.
> …

### [v1.4.287](https://github.com/stablyai/orca/releases/tag/v1.4.287)
<sub>2026-12-02 · yesterday</sub>

> **Restored opt-in Antigravity usage meter, faster startup & mobile polish ✨**
> This release builds on [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286) with the restored opt-in Antigravity usage meter, faster cold startup on Windows, more reliable native chat rewinds and session reopens, upgraded mobile screens, and smarter Orca Bots across your workspaces.
> - 📊 **Opt-in Antigravity usage meter:** Restored the Antigravity usage meter behind an explicit toggle (off by default). Turn it on anytime from the usage popover or Settings → Accounts → Antigravity, and turn it off in one click. Antigravity account switching and auto account switching are coming next.
> - ⚡ **Faster startup and large workspace performance:** Eliminated post-paint module loading stalls on Windows, trimmed chat history loading overhead, and kept probes and background sync light across large workspaces.
> - 💬 **Smoother native chats:** Reopening native chats after updating completes immediately, per-chat rewind locks stay isolated to their own conversation, and you can open changed HTML and Markdown files straight from chat and diffs.
> - 🤖 **Smarter bots & worker coordination:** Bot item popovers open directly to what needs you, running session chips expand cleanly, attached images display on item comments, and bots resume smoothly across restarts and usage-limit resets.
> …

### [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286)
<sub>2026-12-01 · 2d ago</sub>

> **Fixed workspace sidebar shifting on hover, smarter bots & mobile polish ✨**
> This release builds on [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285) with a fix for the workspace sidebar shifting on hover, clearer group chat bot controls, smoother mobile messaging, and localization fixes across connectors and agent tools.
> - 🗂️ **Fixed workspace sidebar shifting on hover:** Kept the worktree sidebar scrollbar visible when overflowing with a thin rounded thumb, stopping rows from shifting when hovering over the sidebar.
> - 🤖 **Better bot routing & group chats:** Open bot item chips directly in the group's Items panel, enforce room boundaries for group requests, accept lowercase RRULE schedule keywords, and keep CJK ask reasons cleanly formatted.
> - 💬 **Cleaner session details & tabs:** Show a single resume button for native chats in AI Vault session details and stop generated tab titles cleanly at full-width sentence punctuation.
> - 📱 **Smoother mobile experience:** Acknowledge saved chat sends promptly before a slow agent starts, keep underscores intact inside words in mobile Markdown notes, and prevent push alerts from splitting emojis.
> …

### [android-v0.0.73](https://github.com/stablyai/orca/releases/tag/android-v0.0.73) — Orca Mobile Android android-v0.0.73 _(pre-release)_
<sub>2026-12-01 · 2d ago</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.73 builds on 0.0.72. For the big picture, read the [0.0.72 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.72). This release adds:
> - **A redesigned phone app:** Every list, bar, sheet and chat now uses one set of text sizes, spacing and motion. Agent questions and approvals share one answer card, and the terminal uses the chat composer's input.
> - **Faster:** Terminal output, chat, the remote browser and encrypted connections are faster, and hidden screens do less work.
> - **Updating your computer:** When something needs a newer Orca on your computer, the phone names it and offers Update in place. You can also update the servers a computer reaches from Edit computer.
> …

### [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285)
<sub>2026-12-01 · 2d ago</sub>

> **Native file watcher, MCP support & bot workflow polish ✨**
> This release builds on [v1.4.284](https://github.com/stablyai/orca/releases/tag/v1.4.284) with a native Rust file watcher turned on by default, MCP server support across Orca, faster chat switching, and improvements across bots, browser tabs, and mobile.
> - ⚡ **Native Rust file watcher by default:** Orca now uses the native `orca-sidecar` file watcher across platforms for lower overhead and smoother watch recovery.
> - 🧠 **MCP servers & shared Codex persistence:** Add MCP servers directly in Orca, keep shared Codex servers across restarts, and view agent tools immediately while slow connections recover.
> - 💬 **Faster chat switching & cleaner cards:** Previously visited chats stay loaded for faster reopening, usage-limit notices share one compact dock card, and image carousels render inline across surfaces.
> - 🌐 **Remote browser annotations & tab polish:** Use the Annotate, Grab, and Draw palette on remote browser pages, with cleaner extension loading and held-prompt status indicators.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(jira): keep the issue type and typed fields when an unrelated set…](https://github.com/stablyai/orca/commit/0d04db82dd59ef1d975c617d8603e5e9753918dc) | og-orca |
| 2026-12-04 | [Guard automatic Antigravity account switching (#55784)](https://github.com/stablyai/orca/commit/a494f96c3a55ed5391bfa216ce65457c125fdc56) | brennanb2025 |
| 2026-12-04 | [Explain a missing Codex home on shared startup (#52918)](https://github.com/stablyai/orca/commit/640939271c31700c4a287c2f5bd67fa91b0cd75f) | brennanb2025 |
| 2026-12-04 | [fix(settings): keep a custom issue command typed while the saved one …](https://github.com/stablyai/orca/commit/bcdb59b83b7b0ef844df891f3a131405d3cef1ee) | og-orca |
| 2026-12-04 | [fix(browser): close a blank popup whose only load became a download (…](https://github.com/stablyai/orca/commit/e2e972fba5e7e450568c07f0ff6cc5dd0e2a0e58) | nwparker |
| 2026-12-04 | [fix(i18n): clarify mobile browser permission and action copy (#54517)](https://github.com/stablyai/orca/commit/d7fae3b4eec0260e456bcbf0582b2918b72b81f2) | AmethystLiang |
| 2026-12-04 | [fix(editor): keep the end-of-line caret flush with code before inline…](https://github.com/stablyai/orca/commit/e80a72267574e4ad599799e89491ed7b56e85e10) | LyleLiu666 |
| 2026-12-04 | [feat(bots): add bot-item reassignment to another bot or owner (#56247)](https://github.com/stablyai/orca/commit/117597b0609da963a122b303155b9cca5aa16b74) | brennanb2025 |
| 2026-12-04 | [fix(plugins): skip unchanged catalog clones, reuse cached images, and…](https://github.com/stablyai/orca/commit/4965a9eb2c544510934bab64ed1555edd95be37c) | nwparker |
| 2026-12-04 | [fix(mobile): support nested bold and italic in rich markdown editor (…](https://github.com/stablyai/orca/commit/bd7308f1af240c01de383275e323d23b84145f5d) | AmoabaKelvin |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
