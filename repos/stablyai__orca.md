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
| ⭐ **Stars** | 177.6k |
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [12.4k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4781.3 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308)
<sub>2026-12-12 · today</sub>

> **A cleaner phone chat, MCP Apps in chat and a better Linux desktop 📱**
> This release brings everything from [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307), which shipped earlier today, plus a Windows title bar fix. The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. MCP Apps open right inside Claude and Codex chats, Orca's browser can bring over a single site's login from another browser, and Orca feels more at home on Linux with a system tray and an unread badge on the dock. Plus `/plan` with a prompt, today's spend for API-key logins and easier disk cleanup.
> **New since v1.4.306**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

### [v1.4.307](https://github.com/stablyai/orca/releases/tag/v1.4.307)
<sub>2026-12-12 · today</sub>

> **A cleaner, easier-to-read phone chat, plus Orca on Linux and MCP Apps in chat 📱**
> The phone app's chat now reads at one comfortable text size with a tidier layout, and it reaches your phone as an over-the-air update, so just reopen the app. On the desktop, Orca feels more at home on Linux, with a system tray, an unread badge on the dock and window buttons that follow your desktop's layout. MCP Apps now open right inside Claude and Codex chats, and Orca's browser can bring over a single site's login from another browser when you reach its sign-in page. Plus `/plan` with a prompt, today's spend for API-key logins, easier disk cleanup, and many fixes across terminals, chat, bots, Windows and WSL.
> **New in this release**
> - 📱 **A cleaner phone chat:** Chat text reads at one comfortable size with icons lined up in one column, routine background updates group into one summary, and questions and activity rows line up neatly. Each Needs you item sits on its own card with the question and a picture, answered questions and older activity fold away, and the item title stays at the top as you scroll. Home also lists agents on relayed paired servers, and you can pair a phone from Orca in a browser on a headless server. These arrive as an over-the-air update to the phone app, so there is nothing to install from the store: reopen the app to get them. (#63875, #64926, #63782, #63178, #63176, #63788, #64952, #63211, #63445)
> - 🐧 **A better Linux desktop:** Turn on Minimize to Tray on Close in Settings > Appearance to keep Orca running in the system tray. The dock shows your unread count on Ubuntu Dock and KDE Plasma, and the window buttons follow the side and layout your desktop uses. AppImage updates keep your desktop launchers working, Orca no longer registers itself as the default app for Markdown and other documents, copy works through the focused Wayland window, and `--disable-gpu` and `ORCA_DISABLE_GPU=1` are honored. (#64641, #64642, #64648, #64048, #64013, #64639, #64026)
> - 🧩 **MCP Apps in chat:** When Claude or Codex runs a tool that comes with its own app, such as an Excalidraw diagram, the app appears under the tool call and you can use it right there. Apps can send a message into the chat, tell the agent what is happening, save a file and go full screen. (#61171, #61172, #61173, #61174, #61175)
> …

### [v1.4.306](https://github.com/stablyai/orca/releases/tag/v1.4.306)
<sub>2026-12-11 · today</sub>

> **New Codex models show up on their own 🔄**
> A quick fix on top of [v1.4.305](https://github.com/stablyai/orca/releases/tag/v1.4.305). Orca used to take up to 6 hours to show a new model like 6.3-Astra. This version refreshes the model catalog more often, so newly released Codex and OpenCode models appear in the model picker within minutes.
> You don't need this release to use 6.3-Astra. On any version, open Codex in a terminal and pick the model in its model picker; that also refreshes the model list in the chat UI.
> **Bug fixes**
> - 🔄 **New Codex models appear in the model picker:** Orca used to take up to 6 hours to pick up a new model like 6.3-Astra. It now refreshes the Codex model list every 15 minutes when you open the picker, so a newly released model shows up without running codex in a terminal or pressing Refresh. (#64564)
> - 🔄 **OpenCode model lists stay current:** OpenCode model lists older than 15 minutes now refresh on demand, so models a provider adds appear without changing any config. (#64135)
> …

### [v1.4.305](https://github.com/stablyai/orca/releases/tag/v1.4.305)
<sub>2026-12-11 · yesterday</sub>

> **Faster app, predictive typing for remote terminals, and notes on video frames ✨**
> Orca is faster across chat lists, history and large workspaces, typing in a remote terminal on a slow link can now show up right away, and chat replies with video take notes on the exact frame you mean. The phone app also gains GitLab merge requests. Plus agents that can run in WSL while the project stays on C:\, Antigravity upgrades, and many fixes across WSL, bots and the Explorer.
> **New in this release**
> - ⌨️ **Predictive typing for remote terminals:** Turn on Remote predictive local echo in Settings > Terminal (Auto or Always) to see what you type right away on slow SSH and remote hosts. Set it for every remote host or just the slow ones, and pick how predicted text looks (Underline, Dim or None). It stays off until you turn it on.
> - 🎬 **Notes on video frames:** Open a video linked in a chat reply, pause on the moment you mean, drop a numbered pin or drag a box, and write what is wrong. Each noted moment goes to the agent as its own picture of that frame, named with its time.
> - ⚡ **Performance improvements:** Chat lists, history catch-up, bot chat lists and workspace lookups do less work, new windows load faster, and large workspaces feel quicker.
> …

### [android-v0.0.77](https://github.com/stablyai/orca/releases/tag/android-v0.0.77) — Orca Mobile Android android-v0.0.77 _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.77 builds on 0.0.76. For the big picture, read the [0.0.76 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.76). This release adds:
> - **Pairing from your computer:** Pair the phone with a remote server from desktop Settings, or from a browser that is already paired with your computer. Agents on relayed paired servers now show on Home.
> - **GitLab merge requests:** The PR panel shows GitLab merge requests with their details, merge state, comments, job logs and reviewers, and you can act on them from the phone.
> - **Steadier connections:** While on Relay, the phone also tries your computer's LAN or Tailscale path and moves to the faster one, and it reconnects sooner after a network change.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(omp): press Enter again while a freshly launched OMP still holds …](https://github.com/stablyai/orca/commit/cebc616ece1ce17e3dd56722191ece41df6c5fa6) | siwookim97 |
| 2026-12-12 | [fix(task-page): match Linear team and Jira project picker names regar…](https://github.com/stablyai/orca/commit/014e8d3ef8dd22f8ce43a4aa6924a34c603381c4) | Pr1p |
| 2026-12-12 | [fix(source-control): wrap fetch and create-PR errors that quote a lon…](https://github.com/stablyai/orca/commit/561abe7751c93c5d2cef7637274dd3b2fe612d79) | daikaginza |
| 2026-12-12 | [fix(editor): reload a symlinked file's tab when its in-workspace targ…](https://github.com/stablyai/orca/commit/3253f5ab017ba570b8986a8f2c3d550fbb2f42fb) | uphy |
| 2026-12-12 | [fix(workspace-space): show 1.0m instead of 1000k for item counts just…](https://github.com/stablyai/orca/commit/cf4da00319e9b2b2566d1a5887dd2c1fb93acb70) | Pr1p |
| 2026-12-12 | [fix(orchestration): direct handoff replies to the sending chat (#65875)](https://github.com/stablyai/orca/commit/e02e1be94364755d1698e2192cc4f1e971005888) | AmethystLiang |
| 2026-12-12 | [fix(mobile): honor repeat notification taps for the same chat (#65820)](https://github.com/stablyai/orca/commit/1cfe008a24bd9da032ccd247097fa9978d44843f) | Arnobrizwan |
| 2026-12-12 | [fix(workspaces): omit the linked item’s own standalone number from ge…](https://github.com/stablyai/orca/commit/dc6d1febcd726b710049d0dbb420d9585d105f73) | AmethystLiang |
| 2026-12-12 | [fix(computer): run the macOS computer sidecar where the native provid…](https://github.com/stablyai/orca/commit/39fddf89cfeb0f2cbeec70340c2c63247feade49) | sibrash4 |
| 2026-12-12 | [fix(agent-send): refuse /clear and block Claude stream-json session r…](https://github.com/stablyai/orca/commit/755025b5cbd65d8c8ce3986b5954e62ea89ecff0) | Pr1p |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
