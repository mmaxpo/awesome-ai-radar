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
| ⭐ **Stars** | 166.0k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [12.1k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.299](https://github.com/stablyai/orca/releases/tag/v1.4.299) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4498.4 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [android-v0.0.74](https://github.com/stablyai/orca/releases/tag/android-v0.0.74) — Orca Mobile Android android-v0.0.74 _(pre-release)_
<sub>2026-12-08 · today</sub>

> **What's Changed**
> * fix(emulator): translate the toolbar connection status chip by @AlexRixten in https://github.com/stablyai/orca/pull/53976
> * Stop startup cleanup from deleting unrecorded worktree trash folders by @brennanb2025 in https://github.com/stablyai/orca/pull/54012
> * chore(fixtures): use generic placeholder host names in bot fixtures by @AmethystLiang in https://github.com/stablyai/orca/pull/54027
> * fix(tab-bar): match + menu options by text typed in non-Latin and accented languages by @dbsghdz1 in https://github.com/stablyai/orca/pull/53982
> * fix(provider-exec): spare macOS apps a chat tool opened with open -a at teardown by @nwparker in https://github.com/stablyai/orca/pull/54034
> …

### [v1.4.299](https://github.com/stablyai/orca/releases/tag/v1.4.299)
<sub>2026-12-08 · today</sub>

> **Account usage at a glance, WSL project moves and Antigravity chats that keep up ✨**
> **We had 3 releases today**
> **[v1.4.299](https://github.com/stablyai/orca/releases/tag/v1.4.299) (this release)**
> - 📊 Account usage in Settings
> - 🐧 One-click WSL project moves
> - 🌀 Antigravity messages go through mid-reply
> …

### [v1.4.298](https://github.com/stablyai/orca/releases/tag/v1.4.298)
<sub>2026-12-08 · today</sub>

> **Cleaner left sidebar & right side panel and phone app feed loading issue affecting some users**
> This is a small update to [v1.4.297](https://github.com/stablyai/orca/releases/tag/v1.4.297) with a cleaner left sidebar and right side panel, a tidier agent picker and a fix for a phone app feed loading issue affecting some users.
> - 🗂️ **Group by Host fixes:** We fixed issues with the sidebar's Group by Host view.
> - 🔔 **Calmer sidebar header:** Moving the pointer near the activity bell no longer reveals the other header icons.
> - 🔍 **Tidier file explorer search:** The file explorer search box now stays tucked behind a search icon in the toolbar. Click the icon or just start typing in the file explorer to search.
> - 🤖 **Cleaner agent picker:** The new-agent picker now lists only agents that are enabled and ready to use, keeps the effort setting beside the model list and adds an Open in switch. Pressing Enter in search picks the top match.
> …

### [v1.4.297](https://github.com/stablyai/orca/releases/tag/v1.4.297)
<sub>2026-12-08 · today</sub>

> **Smarter account switching, browser extension, history and cookie import, a better-placed activity bell and background uploads ✨**
> Automatic account switching now keeps usage-limited chats going, Orca's browser can import your Chrome extensions, browsing history and cookies, the activity bell sits beside the new workspace button when you don't use the app rail, and files upload to a paired host in the background while you keep chatting. Plus a choice of browser for sign-in, finished bot replies in group rooms, steadier Workspace Cleanup and a round of WSL fixes.
> **In case you missed it:** [v1.4.296](https://github.com/stablyai/orca/releases/tag/v1.4.296) brought a cleaner left side panel, Pi chats that survive restarts, trackpad swipe navigation and bots linked to projects.
> **New in this release**
> - 🔄 **Smarter automatic account switching:** Turning on automatic account switching now also continues chats when a limit resets, the usage-limit notice lets you pick between switching and waiting, Orca never switches to a signed-out Claude or Codex account, and a stopped chat says why it couldn't switch.
> - 🧩 **Import extensions, history and cookies into the browser:** Orca can now import extensions from Chrome and other Chromium browsers, and browsing history from Chrome, Brave, Edge, Arc, Vivaldi, Firefox, Safari and more. History keeps up to 1,000 entries while the address bar stays fast. Cookie import is more reliable too: Google sign-ins now come over, large imports finish in one go, and non-ASCII cookie values and more Linux setups work.
> …

### [v1.4.296](https://github.com/stablyai/orca/releases/tag/v1.4.296)
<sub>2026-12-07 · today</sub>

> **Cleaner left side panel, Pi chats that survive restarts and trackpad swipe navigation ✨**
> A cleaner left side panel that shows its controls only when you hover, Pi chats that keep going across restarts and updates, and swipe back and forward on a Mac trackpad. Plus bots linked to projects, Skills over MCP in Claude chats, phone chat upgrades, the Rust terminal host on by default and a big round of performance work.
> **In case you missed it:** [v1.4.295](https://github.com/stablyai/orca/releases/tag/v1.4.295) brought isolated Antigravity chats, a calmer sidebar, Claude usage resets and faster cold starts on Windows and Linux.
> **New in this release**
> - 🧹 **Cleaner left side panel:** Section header controls like options, fold and collapse-all stay hidden until you hover near them, so the panel stays uncluttered. New and bot search stay visible.
> - 🥧 **Pi chats that survive restarts:** Restarting or updating Orca no longer stops your Pi chats. Idle chats, replies in progress and open extension dialogs reattach where they left off.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(slack): finish short disk writes and stop retrying disk failures …](https://github.com/stablyai/orca/commit/f225e887ba7da6d6eddcc43dc0e3964b6d540cc6) | Afloat16 |
| 2026-12-08 | [fix(file-explorer): Delete key trashes the selected rows, not the foc…](https://github.com/stablyai/orca/commit/52548cd007faae23a39f05c1f49672177bae9126) | o-gojayev |
| 2026-12-08 | [fix(notifications): send approval-title waits as needs-input (#60760)](https://github.com/stablyai/orca/commit/474b60ae4fb9ffad853deb2903cb5dcf587229a5) | o-gojayev |
| 2026-12-08 | [fix(antigravity): stop forwarding agy's own HTTP MCP servers from 1.5…](https://github.com/stablyai/orca/commit/32cbb9a160e7b3114bfba483a467c9ac333d8776) | mancunianez |
| 2026-12-08 | [fix(computer): mark macOS provider request handled before its write (…](https://github.com/stablyai/orca/commit/12b43ba696ddb1ad66b13d953f219f0937061e1a) | xiaoyuCR7 |
| 2026-12-08 | [fix(terminal): open plain-text path links with #L10 at that line (#60…](https://github.com/stablyai/orca/commit/09cbc985302cd9cef3a4788a631ec4b3026a6c63) | o-gojayev |
| 2026-12-08 | [fix(startup): restart instead of reloading when the app bundle was re…](https://github.com/stablyai/orca/commit/282c74ca50550ba2046cbe2cd1fff984c307c00d) | indh-x |
| 2026-12-08 | [fix(appearance): serve theme video byte ranges and stop blacklisting …](https://github.com/stablyai/orca/commit/3b49fca16c4c69292ceb87097df6de311ecc4a66) | Tmauc |
| 2026-12-08 | [fix(concurrency): run the queued rerun when a SerialRerun run fails (…](https://github.com/stablyai/orca/commit/6474340e6b604697e91abeeb3081a14fbdf08115) | xiaoyuCR7 |
| 2026-12-08 | [fix(bots): remove leftover skill links when a bot skill folder is del…](https://github.com/stablyai/orca/commit/1fffe216394c1ba77d9a9bcdef0519b736bf418d) | nwparker |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
