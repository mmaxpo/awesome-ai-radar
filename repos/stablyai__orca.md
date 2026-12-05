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
| ⭐ **Stars** | 157.6k |
| 🍴 **Forks** | 10.1k |
| 🐞 **Open issues + PRs** | [11.0k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.291](https://github.com/stablyai/orca/releases/tag/v1.4.291) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4320.4 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.291](https://github.com/stablyai/orca/releases/tag/v1.4.291)
<sub>2026-12-05 · today</sub>

> **Better performance, replies to chat messages, and smarter agent pickers ✨**
> This release improves performance across terminals, daemons and worktrees, adds replies to specific chat messages, redesigns the agent pickers, and gives bots item reassignment and quieter Home chats.
> - 💬 **Reply to a message and bigger chat text:** Reply to one specific message in a chat, set chat text up to 28 px with a configurable line height, and keep typing while a new worktree is still being created.
> - ✨ **Smarter agent pickers:** Agents sit in a left rail with one shared model row and search bar, effort is a slider with Fast on the same row, and queued messages keep the agent and options you picked for them.
> - 🤖 **Bots that hand off and stay quiet:** Reassign a bot item to another bot or to yourself, bots leave an item open while its pull request or worker is still active, and Home Chat folds background updates so what needs you stands out.
> - 📱 **Phone improvements:** Open Word, PowerPoint and Excel files in Quick Look or the system viewer, open browser tabs in the Floating Workspace, see Needs You on the app icon badge, and reconnect on your local network first after a drop.
> …

### [v1.4.290](https://github.com/stablyai/orca/releases/tag/v1.4.290)
<sub>2026-12-04 · yesterday</sub>

> **GitHub Copilot in native chat, Bots & connector improvements, and DeepSeek balances ✨**
> This release brings GitHub Copilot into native chat, lets you send a whole message queue at once, adds DeepSeek balance tracking and Reasonix, and polishes bots, phones and pull request matching across forges.
> - 🧠 **GitHub Copilot in native chat:** Continue a Copilot CLI terminal session in chat, switch between Build and Plan modes, and pick Approve for me. Copilot AI credits show in the status bar and Accounts.
> - 💬 **Send all for queued messages:** Send every queued message together on desktop and paired phones. Right after Send, the spinner shows which agent you're waiting on, and sent questions and handoffs appear in agent chats.
> - 💰 **DeepSeek balances and Reasonix:** Add DeepSeek API accounts to track your prepaid balance, run Reasonix as a supported terminal agent, and reorder saved accounts within each provider.
> - 🤖 **Bots and connectors:** Bot offers can name a paired server and be accepted right from the card. Gmail, Calendar, Docs, Sheets and Drive handle many more formatting and account details.
> …

### [v1.4.288](https://github.com/stablyai/orca/releases/tag/v1.4.288)
<sub>2026-12-04 · yesterday</sub>

> **A new minimal worktree card, Antigravity and DeepSeek in native chat & standalone servers ✨**
> This release brings a new minimal worktree card, richer Antigravity and DeepSeek chats, a smarter Activity inbox, easier standalone servers, and a long list of mobile and browser improvements.
> - 🗂️ **A new minimal worktree card:** Workspace cards get a fresh minimal design alongside the PR focused style. Switch anytime with Card style, next to the Projects header. Deleting several workspaces is faster, and finished dedicated bot worktrees clean themselves up by default.
> - 🌈 **Antigravity and DeepSeek in native chat:** Antigravity chats now show subagents, swarm workers and background commands as cards, offer Approve for me, support /new and steering while a turn runs, and track usage by default with a Usage menu switcher. Native DeepSeek Harness support arrives too.
> - 💬 **Steadier native chats:** Find searches a chat's whole stored history, Codex, Claude, ACP and bot chats keep running across restarts on Windows, chats no longer spin after an update, and the model button shows just the agent icon, model and effort.
> - 📥 **Activity inbox:** Review every Needs you from all your bots in one place. The Activity inbox keeps read rows with Unreads, select and clear, and stays in sync across paired devices. Turn it on in Settings → Experimental → Activity Center.
> …

### [v1.4.287](https://github.com/stablyai/orca/releases/tag/v1.4.287)
<sub>2026-12-02 · 3d ago</sub>

> **Restored opt-in Antigravity usage meter, faster startup & mobile polish ✨**
> This release builds on [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286) with the restored opt-in Antigravity usage meter, faster cold startup on Windows, more reliable native chat rewinds and session reopens, upgraded mobile screens, and smarter Orca Bots across your workspaces.
> - 📊 **Opt-in Antigravity usage meter:** Restored the Antigravity usage meter behind an explicit toggle (off by default). Turn it on anytime from the usage popover or Settings → Accounts → Antigravity, and turn it off in one click. Antigravity account switching and auto account switching are coming next.
> - ⚡ **Faster startup and large workspace performance:** Eliminated post-paint module loading stalls on Windows, trimmed chat history loading overhead, and kept probes and background sync light across large workspaces.
> - 💬 **Smoother native chats:** Reopening native chats after updating completes immediately, per-chat rewind locks stay isolated to their own conversation, and you can open changed HTML and Markdown files straight from chat and diffs.
> - 🤖 **Smarter bots & worker coordination:** Bot item popovers open directly to what needs you, running session chips expand cleanly, attached images display on item comments, and bots resume smoothly across restarts and usage-limit resets.
> …

### [v1.4.286](https://github.com/stablyai/orca/releases/tag/v1.4.286)
<sub>2026-12-01 · 3d ago</sub>

> **Fixed workspace sidebar shifting on hover, smarter bots & mobile polish ✨**
> This release builds on [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285) with a fix for the workspace sidebar shifting on hover, clearer group chat bot controls, smoother mobile messaging, and localization fixes across connectors and agent tools.
> - 🗂️ **Fixed workspace sidebar shifting on hover:** Kept the worktree sidebar scrollbar visible when overflowing with a thin rounded thumb, stopping rows from shifting when hovering over the sidebar.
> - 🤖 **Better bot routing & group chats:** Open bot item chips directly in the group's Items panel, enforce room boundaries for group requests, accept lowercase RRULE schedule keywords, and keep CJK ask reasons cleanly formatted.
> - 💬 **Cleaner session details & tabs:** Show a single resume button for native chats in AI Vault session details and stop generated tab titles cleanly at full-width sentence punctuation.
> - 📱 **Smoother mobile experience:** Acknowledge saved chat sends promptly before a slow agent starts, keep underscores intact inside words in mobile Markdown notes, and prevent push alerts from splitting emojis.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix(checkpoints): preserve live-index .gitattributes LFS fallback dur…](https://github.com/stablyai/orca/commit/40d35c0a6bf25f3f474af1b691b324a2a051fdd2) | AmoabaKelvin |
| 2026-12-05 | [fix(mobile): keep the terminal input focused after an agent send when…](https://github.com/stablyai/orca/commit/b891c33e8650516c016ce4ebad5afae812a162b0) | nwparker |
| 2026-12-05 | [fix(agent-sessions): pin the sign-in terminal to the chat's account h…](https://github.com/stablyai/orca/commit/7ea5734d99fd2a73bcc3a450b8b4c53d3d54249d) | nwparker |
| 2026-12-05 | [fix(bot-groups): bind workers started in a self-woken turn to the mem…](https://github.com/stablyai/orca/commit/1a469561db9337b07fda3ac8852055ecf81c1b21) | LyleLiu666 |
| 2026-12-05 | [fix(linear): accept the issue UUID that list and search results retur…](https://github.com/stablyai/orca/commit/db1a2481c119a3cb925e02847ec716b3325a803c) | j33pia |
| 2026-12-05 | [fix(orchestration): count a teammate's chat list in worker custody so…](https://github.com/stablyai/orca/commit/9c07bcdc24476c972ac49c1d6ecc4ab4d28d97fe) | nwparker |
| 2026-12-05 | [fix(relay-edge): director answers HEAD /v1/regions (#57706)](https://github.com/stablyai/orca/commit/ae83986e3a29132904d6a1e3771670a22c573f43) | nwparker |
| 2026-12-05 | [fix(native-chat): retire pending sends Claude Code merged into one pr…](https://github.com/stablyai/orca/commit/12a0020de4fa6c280a615df9a9598552b8609277) | radut |
| 2026-12-05 | [fix(checkpoints): preserve live-LFS untracked files across .gitattrib…](https://github.com/stablyai/orca/commit/82d8fe849c21819f5d6bd7a9d809f08481862083) | AmoabaKelvin |
| 2026-12-05 | [fix(connector-cloud): tell the agent when a Slack follow-up @mentione…](https://github.com/stablyai/orca/commit/98736cb5b829696b936841d1fd9293068c37fbe5) | nwparker |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
