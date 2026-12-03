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
| ⭐ **Stars** | 152.3k |
| 🍴 **Forks** | 9.8k |
| 🐞 **Open issues + PRs** | [10.5k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.287](https://github.com/stablyai/orca/releases/tag/v1.4.287) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4121.6 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.287](https://github.com/stablyai/orca/releases/tag/v1.4.287)
<sub>2026-12-02 · today</sub>

> **Restored opt-in Antigravity usage meter, faster startup & mobile polish ✨**
> This release builds on [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286) with the restored opt-in Antigravity usage meter, faster cold startup on Windows, more reliable native chat rewinds and session reopens, upgraded mobile screens, and smarter Orca Bots across your workspaces.
> - 📊 **Opt-in Antigravity usage meter:** Restored the Antigravity usage meter behind an explicit toggle (off by default). Turn it on anytime from the usage popover or Settings → Accounts → Antigravity, and turn it off in one click. Antigravity account switching and auto account switching are coming next.
> - ⚡ **Faster startup and large workspace performance:** Eliminated post-paint module loading stalls on Windows, trimmed chat history loading overhead, and kept probes and background sync light across large workspaces.
> - 💬 **Smoother native chats:** Reopening native chats after updating completes immediately, per-chat rewind locks stay isolated to their own conversation, and you can open changed HTML and Markdown files straight from chat and diffs.
> - 🤖 **Smarter bots & worker coordination:** Bot item popovers open directly to what needs you, running session chips expand cleanly, attached images display on item comments, and bots resume smoothly across restarts and usage-limit resets.
> …

### [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286)
<sub>2026-12-01 · yesterday</sub>

> **Fixed workspace sidebar shifting on hover, smarter bots & mobile polish ✨**
> This release builds on [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285) with a fix for the workspace sidebar shifting on hover, clearer group chat bot controls, smoother mobile messaging, and localization fixes across connectors and agent tools.
> - 🗂️ **Fixed workspace sidebar shifting on hover:** Kept the worktree sidebar scrollbar visible when overflowing with a thin rounded thumb, stopping rows from shifting when hovering over the sidebar.
> - 🤖 **Better bot routing & group chats:** Open bot item chips directly in the group's Items panel, enforce room boundaries for group requests, accept lowercase RRULE schedule keywords, and keep CJK ask reasons cleanly formatted.
> - 💬 **Cleaner session details & tabs:** Show a single resume button for native chats in AI Vault session details and stop generated tab titles cleanly at full-width sentence punctuation.
> - 📱 **Smoother mobile experience:** Acknowledge saved chat sends promptly before a slow agent starts, keep underscores intact inside words in mobile Markdown notes, and prevent push alerts from splitting emojis.
> …

### [android-v0.0.73](https://github.com/stablyai/orca/releases/tag/android-v0.0.73) — Orca Mobile Android android-v0.0.73 _(pre-release)_
<sub>2026-12-01 · yesterday</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.73 builds on 0.0.72. For the big picture, read the [0.0.72 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.72). This release adds:
> - **A redesigned phone app:** Every list, bar, sheet and chat now uses one set of text sizes, spacing and motion. Agent questions and approvals share one answer card, and the terminal uses the chat composer's input.
> - **Faster:** Terminal output, chat, the remote browser and encrypted connections are faster, and hidden screens do less work.
> - **Updating your computer:** When something needs a newer Orca on your computer, the phone names it and offers Update in place. You can also update the servers a computer reaches from Edit computer.
> …

### [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285)
<sub>2026-12-01 · yesterday</sub>

> **Native file watcher, MCP support & bot workflow polish ✨**
> This release builds on [v1.4.284](https://github.com/stablyai/orca/releases/tag/v1.4.284) with a native Rust file watcher turned on by default, MCP server support across Orca, faster chat switching, and improvements across bots, browser tabs, and mobile.
> - ⚡ **Native Rust file watcher by default:** Orca now uses the native `orca-sidecar` file watcher across platforms for lower overhead and smoother watch recovery.
> - 🧠 **MCP servers & shared Codex persistence:** Add MCP servers directly in Orca, keep shared Codex servers across restarts, and view agent tools immediately while slow connections recover.
> - 💬 **Faster chat switching & cleaner cards:** Previously visited chats stay loaded for faster reopening, usage-limit notices share one compact dock card, and image carousels render inline across surfaces.
> - 🌐 **Remote browser annotations & tab polish:** Use the Annotate, Grab, and Draw palette on remote browser pages, with cleaner extension loading and held-prompt status indicators.
> …

### [v1.4.284](https://github.com/stablyai/orca/releases/tag/v1.4.284)
<sub>2026-11-30 · 2d ago</sub>

> **Mobile project setup, unified status-bar pill & lighter performance**
> This is our second release today. See [v1.4.283](https://github.com/stablyai/orca/releases/tag/v1.4.283) for earlier updates, including lower desktop memory and background work, improved mobile terminal input, a cleaner pull request review view, and steadier bot chats.
> - 📱 **Create projects from your phone.** Add, clone, or create projects and folder workspaces from New workspace.
> - 🧾 **One status-bar pill for resumes and updates.** Agents ready to resume and pending updates share one compact pill.
> - ⚡ **Lighter memory and storage.** Orca lazy-loads usage stores, compacts databases in place, and removes chats with deleted workspaces.
> - 🧠 **Fresher logins & Antigravity usage note.** Logins stay in sync automatically, and the usage menu includes an explainer note that Antigravity's quota isn't shown; we'll bring Antigravity quota back with user opt-in.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(browser): move a reparented extension menu item after its new sib…](https://github.com/stablyai/orca/commit/0d12fe625ba83e56e99d3cc59598a6e71f9385a9) | dbsghdz1 |
| 2026-12-03 | [fix(docs): preserve backslash escapes in Markdown appends (#55521)](https://github.com/stablyai/orca/commit/14b9a9f2cf4c9777595e9ebed94f3a384e1259f0) | nwparker |
| 2026-12-03 | [fix(sheets): reject repeated input keys before upsert writes (#55516)](https://github.com/stablyai/orca/commit/3b82cee2f4481433974df2b2e466822eb5a629ec) | nwparker |
| 2026-12-03 | [fix(terminal): trim : ! ? * and backticks after a PR URL before detec…](https://github.com/stablyai/orca/commit/3a8b411f4d40a1e4d3922b70dd44461efd9f5b6e) | dbsghdz1 |
| 2026-12-03 | [fix(drive): honor Unicode byte order marks when reading text (#55497)](https://github.com/stablyai/orca/commit/296c042a9e5fef1d45db05d852f077b1fbef4987) | nwparker |
| 2026-12-03 | [fix(google): link a Markdown link with a quoted title in docs append …](https://github.com/stablyai/orca/commit/5e7f28d794250dfad7e691a337c3cb6c337de109) | dbsghdz1 |
| 2026-12-03 | [fix(bots): render Activity when reopening a cached item (#55464)](https://github.com/stablyai/orca/commit/a577519369a6a8c00b780925acc909d8502a7f9b) | LyleLiu666 |
| 2026-12-03 | [fix(orchestration): explain missing Dispatch on worker reports (#55456)](https://github.com/stablyai/orca/commit/4738f4672736fb2d83ac23bf603b7d8224ead034) | LyleLiu666 |
| 2026-12-03 | [fix(docs): keep exact text matches within inline object boundaries (#…](https://github.com/stablyai/orca/commit/516ed355f0862f2f67f94a0f5a753359ea60720e) | nwparker |
| 2026-12-03 | [fix(calendar): move default time windows with future starts (#55481)](https://github.com/stablyai/orca/commit/e3d42997a563393ba5394fc87e76c146ffdc331f) | nwparker |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
