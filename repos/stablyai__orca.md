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
| ⭐ **Stars** | 179.4k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [12.7k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.309](https://github.com/stablyai/orca/releases/tag/v1.4.309) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4879.1 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [android-v0.0.78](https://github.com/stablyai/orca/releases/tag/android-v0.0.78) — Orca Mobile Android android-v0.0.78 _(pre-release)_
<sub>2026-12-13 · today</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.78 builds on 0.0.77. For the big picture, read the [0.0.77 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.77). This release adds:
> - **Easier-to-read chats:** Chat text uses one comfortable 17pt reading size with icons lined up in one column, wrapped code blocks lay out cleanly, and background updates are grouped so the conversation stays easy to follow.
> - **Bot items and side chats:** Each Needs you item gets its own card, the item title and status stay pinned while you scroll, and step arrows sit under the comment box. A bot's Items list shows right away when you come back, and side chats list every open chat and only enabled agents.
> - **Smoother typing and scrolling:** Android terminal typing lands in order and right away, taps in the terminal respond reliably, image thumbnails in the composer show before you send, and the queued messages panel and browser tabs scroll smoothly.
> …

### [v1.4.309](https://github.com/stablyai/orca/releases/tag/v1.4.309)
<sub>2026-12-13 · today</sub>

> **Bigger, easier-to-read phone chat, plus code navigation and Vim mode in the editor 📱**
> Antigravity now recognizes agy 1.5 sign-ins and shows when chats bill a Gemini API key instead of your Google plan. Phone chat is decluttered and better organized, with larger text and a long-press menu for your own messages. Update Orca on your desktop and reopen the phone app to get it; a few Home screen touches come with the next App Store / Google Play update. The editor now has Go to Definition, Find References and hover info with no setup, plus an optional Vim mode. Orca also starts faster and runs lighter.
> > **Discord connector beta:** we're looking for beta testers. Tag us in the #beta-features channel to join.
> > Don't see GPT-6.3 Astra in Orca's chat? Run `codex update` in your terminal.
> > Windows ARM64 stays on version 1.4.308 in this release.
> **New in this release**
> …

### [v1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308)
<sub>2026-12-12 · yesterday</sub>

> **A cleaner phone chat, MCP Apps in chat and a better Linux desktop 📱**
> This release brings everything from [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307), which shipped earlier today, plus a Windows title bar fix. The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. MCP Apps open right inside Claude and Codex chats, Orca's browser can bring over a single site's login from another browser, and Orca feels more at home on Linux with a system tray and an unread badge on the dock. Plus `/plan` with a prompt, today's spend for API-key logins and easier disk cleanup.
> **New since v1.4.306**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

### [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307)
<sub>2026-12-12 · yesterday</sub>

> **A cleaner, easier-to-read phone chat, plus Orca on Linux and MCP Apps in chat 📱**
> The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. On the desktop, Orca feels more at home on Linux, with a system tray, an unread badge on the dock and window buttons that follow your desktop's layout. MCP Apps now open right inside Claude and Codex chats, and Orca's browser can bring over a single site's login from another browser when you reach its sign-in page. Plus `/plan` with a prompt, today's spend for API-key logins, easier disk cleanup, and many fixes across terminals, chat, bots, Windows and WSL.
> **New in this release**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma, and the window buttons follow the side and layout your desktop uses. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64648, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

### [v1.4.306](https://github.com/stablyai/orca/releases/tag/v1.4.306)
<sub>2026-12-11 · yesterday</sub>

> **New Codex models show up on their own 🔄**
> A quick fix on top of [v1.4.305](https://github.com/stablyai/orca/releases/tag/v1.4.305). Orca used to take up to 6 hours to show a new model like 6.3-Astra. This version refreshes the model catalog more often, so newly released Codex and OpenCode models appear in the model picker within minutes.
> You don't need this release to use 6.3-Astra. On any version, open Codex in a terminal and pick the model in its model picker; that also refreshes the model list in the chat UI.
> **Bug fixes**
> - 🔄 **New Codex models appear in the model picker:** Orca used to take up to 6 hours to pick up a new model like 6.3-Astra. It now refreshes the Codex model list every 15 minutes when you open the picker, so a newly released model shows up without running codex in a terminal or pressing Refresh. (#64564)
> - 🔄 **OpenCode model lists stay current:** OpenCode model lists older than 15 minutes now refresh on demand, so models a provider adds appear without changing any config. (#64135)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [fix(orcad): align remote updater eligibility, staging, pin error, and…](https://github.com/stablyai/orca/commit/512909789b81f60c0c2118368a72f9ab42182772) | brennanb2025 |
| 2026-12-13 | [fix(lark): stop re-arming the WS liveness deadline on every ping (#67…](https://github.com/stablyai/orca/commit/12036be585feae1780e7c2175ee988e6818ca7d2) | nwparker |
| 2026-12-13 | [fix(terminal-links): open Verilog simulator and gfortran runtime link…](https://github.com/stablyai/orca/commit/f291c9b33b37ce762011a97e0d24663865361c6a) | Pr1p |
| 2026-12-13 | [fix(kimi): adopt Kimi Web sessions from wm_ folders (#67367)](https://github.com/stablyai/orca/commit/c89ae5fb9504645f188478a089df47731432d9d1) | liuweifeng |
| 2026-12-13 | [fix(i18n): roll old relative times up to months and years (#67385)](https://github.com/stablyai/orca/commit/c26b6b4ff3a98efb7571a547738f705a9a5758fd) | daikaginza |
| 2026-12-13 | [fix(antigravity): let busy chats finish on API key or auth changes (#…](https://github.com/stablyai/orca/commit/e5ae7021100783509a61695e166044a0bd5fe6f6) | Jinwoo-H |
| 2026-12-13 | [fix(a11y): name the git graph search field (#67389)](https://github.com/stablyai/orca/commit/a8ed220b56ddf3f31481c946c86a99e51bfaddfc) | Pr1p |
| 2026-12-13 | [fix(ui): name the duplicate-issue and base-branch search boxes for sc…](https://github.com/stablyai/orca/commit/51f6d8b0398b00066f844e88cb888451f5441a93) | Pr1p |
| 2026-12-13 | [fix(editor): highlight Bazel and Starlark files with the Python gramm…](https://github.com/stablyai/orca/commit/6a63ec9980ea1bb626ab8f465a705c83ee60f1c1) | daikaginza |
| 2026-12-13 | [fix(editor): resolve Rust grouped self and self-as-alias imports (#67…](https://github.com/stablyai/orca/commit/b1b2f3c6f8bfa93380234985555ae347ff3846e6) | xiaoyuCR7 |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
