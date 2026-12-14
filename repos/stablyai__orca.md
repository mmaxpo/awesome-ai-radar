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
| ⭐ **Stars** | 182.8k |
| 🍴 **Forks** | 11.8k |
| 🐞 **Open issues + PRs** | [13.3k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 97% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.310](https://github.com/stablyai/orca/releases/tag/v1.4.310) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4956.1 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.310](https://github.com/stablyai/orca/releases/tag/v1.4.310)
<sub>2026-12-14 · today</sub>

> **Multi-window is here 🪟! Plus Antigravity's new sign-in support, Telegram connector and performance improvements**
> Orca now runs in multiple windows, so you can spread your work across your screens. Also in this release:
> - Antigravity's new sign-in works right inside Orca
> - The agent CLI update notice no longer keeps coming back
> - Telegram connector is available now
> - Orca stays fast with many agents and workspaces
> …

### [android-v0.0.78](https://github.com/stablyai/orca/releases/tag/android-v0.0.78) — Orca Mobile Android android-v0.0.78 _(pre-release)_
<sub>2026-12-13 · yesterday</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.78 builds on 0.0.77. For the big picture, read the [0.0.77 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.77). This release adds:
> - **Easier-to-read chats:** Chat text uses one comfortable 17pt reading size with icons lined up in one column, wrapped code blocks lay out cleanly, and background updates are grouped so the conversation stays easy to follow.
> - **Bot items and side chats:** Each Needs you item gets its own card, the item title and status stay pinned while you scroll, and step arrows sit under the comment box. A bot's Items list shows right away when you come back, and side chats list every open chat and only enabled agents.
> - **Smoother typing and scrolling:** Android terminal typing lands in order and right away, taps in the terminal respond reliably, image thumbnails in the composer show before you send, and the queued messages panel and browser tabs scroll smoothly.
> …

### [v1.4.309](https://github.com/stablyai/orca/releases/tag/v1.4.309)
<sub>2026-12-13 · yesterday</sub>

> **Bigger, easier-to-read phone chat, plus code navigation and Vim mode in the editor 📱**
> Antigravity now recognizes agy 1.5 sign-ins and shows when chats bill a Gemini API key instead of your Google plan. Phone chat is decluttered and better organized, with larger text and a long-press menu for your own messages. Update Orca on your desktop and reopen the phone app to get it; a few Home screen touches come with the next App Store / Google Play update. The editor now has Go to Definition, Find References and hover info with no setup, plus an optional Vim mode. Orca also starts faster and runs lighter.
> > **Discord connector beta:** we're looking for beta testers. Tag us in the #beta-features channel to join.
> > Don't see GPT-6.3 Astra in Orca's chat? Run `codex update` in your terminal.
> > Windows ARM64 stays on version 1.4.308 in this release.
> **New in this release**
> …

### [v1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308)
<sub>2026-12-12 · 2d ago</sub>

> **A cleaner phone chat, MCP Apps in chat and a better Linux desktop 📱**
> This release brings everything from [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307), which shipped earlier today, plus a Windows title bar fix. The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. MCP Apps open right inside Claude and Codex chats, Orca's browser can bring over a single site's login from another browser, and Orca feels more at home on Linux with a system tray and an unread badge on the dock. Plus `/plan` with a prompt, today's spend for API-key logins and easier disk cleanup.
> **New since v1.4.306**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

### [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307)
<sub>2026-12-12 · 2d ago</sub>

> **A cleaner, easier-to-read phone chat, plus Orca on Linux and MCP Apps in chat 📱**
> The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. On the desktop, Orca feels more at home on Linux, with a system tray, an unread badge on the dock and window buttons that follow your desktop's layout. MCP Apps now open right inside Claude and Codex chats, and Orca's browser can bring over a single site's login from another browser when you reach its sign-in page. Plus `/plan` with a prompt, today's spend for API-key logins, easier disk cleanup, and many fixes across terminals, chat, bots, Windows and WSL.
> **New in this release**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma, and the window buttons follow the side and layout your desktop uses. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64648, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(browser): exclude non-profile Firefox folders from import picker …](https://github.com/stablyai/orca/commit/3650004f18af327eaa789099c620481d00debf15) | AmoabaKelvin |
| 2026-12-14 | [perf(web-client): send the browser client with gzip (#68296)](https://github.com/stablyai/orca/commit/114faa4dfddf06647f8c785504a41675a34f4fbe) | dbsghdz1 |
| 2026-12-14 | [Give Feishu/Lark, Telegram, and iMessage DMs their own chats and deli…](https://github.com/stablyai/orca/commit/0f367a8b219a49e4e7b94f37dcf9e5c6f932bd85) | Jinwoo-H |
| 2026-12-14 | [fix(cli): read set field from browser.cookie.set result (#68872)](https://github.com/stablyai/orca/commit/ba1072ba0a4ace42d1fe0cb50e062ee22cf32f6f) | og-response |
| 2026-12-14 | [fix(orchestration): keep a worker's ask open while its coordinator ho…](https://github.com/stablyai/orca/commit/087f507ef934cba744ddc15133c810cc00c89b4a) | yhdhaidong |
| 2026-12-14 | [fix(computer-use): accept owned Win32 dialogs and SplitButton actions…](https://github.com/stablyai/orca/commit/5d6beb8ab71a85975fd5f9219d6dead5aa83fc67) | yhdhaidong |
| 2026-12-14 | [fix(mobile): clear Viewed when a staged file is restaged with the sam…](https://github.com/stablyai/orca/commit/cb078cc3a06f0786226c3302d7ee21615478218d) | og-response |
| 2026-12-14 | [fix(bots): resolve bot deep links from cached catalog first and super…](https://github.com/stablyai/orca/commit/8ca4c2d6ac7c34a50fb2095fab695af0268da36f) | Jinwoo-H |
| 2026-12-14 | [fix(agent-hooks): keep the OpenCode TUI config when removing Orca's p…](https://github.com/stablyai/orca/commit/c1ad909d0bb9f4a310d34fc882c97a86259ab997) | Pr1p |
| 2026-12-14 | [fix(agents): keep background suggestion runs ephemeral in Codex and C…](https://github.com/stablyai/orca/commit/28afa58c41a811654ec06475b82952d90c78e61f) | Jinwoo-H |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
