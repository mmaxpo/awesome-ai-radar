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
| ⭐ **Stars** | 175.6k |
| 🍴 **Forks** | 11.3k |
| 🐞 **Open issues + PRs** | [12.5k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.306](https://github.com/stablyai/orca/releases/tag/v1.4.306) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4717.7 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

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
<sub>2026-12-11 · today</sub>

> **Faster app, predictive typing for remote terminals, and notes on video frames ✨**
> Orca is faster across chat lists, history and large workspaces, typing in a remote terminal on a slow link can now show up right away, and chat replies with video take notes on the exact frame you mean. The phone app also gains GitLab merge requests. Plus agents that can run in WSL while the project stays on C:\, Antigravity upgrades, and many fixes across WSL, bots and the Explorer.
> **New in this release**
> - ⌨️ **Predictive typing for remote terminals:** Turn on Remote predictive local echo in Settings > Terminal (Auto or Always) to see what you type right away on slow SSH and remote hosts. Set it for every remote host or just the slow ones, and pick how predicted text looks (Underline, Dim or None). It stays off until you turn it on.
> - 🎬 **Notes on video frames:** Open a video linked in a chat reply, pause on the moment you mean, drop a numbered pin or drag a box, and write what is wrong. Each noted moment goes to the agent as its own picture of that frame, named with its time.
> - ⚡ **Performance improvements:** Chat lists, history catch-up, bot chat lists and workspace lookups do less work, new windows load faster, and large workspaces feel quicker.
> …

### [android-v0.0.77](https://github.com/stablyai/orca/releases/tag/android-v0.0.77) — Orca Mobile Android android-v0.0.77 _(pre-release)_
<sub>2026-12-11 · today</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.77 builds on 0.0.76. For the big picture, read the [0.0.76 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.76). This release adds:
> - **Pairing from your computer:** Pair the phone with a remote server from desktop Settings, or from a browser that is already paired with your computer. Agents on relayed paired servers now show on Home.
> - **GitLab merge requests:** The PR panel shows GitLab merge requests with their details, merge state, comments, job logs and reviewers, and you can act on them from the phone.
> - **Steadier connections:** While on Relay, the phone also tries your computer's LAN or Tailscale path and moves to the faster one, and it reconnects sooner after a network change.
> …

### [v1.4.304](https://github.com/stablyai/orca/releases/tag/v1.4.304)
<sub>2026-12-10 · yesterday</sub>

> **Automatic account switching for Codex and Antigravity terminals, bots on their own model, and default hosts for worktrees ✨**
> 🔀 **Big one from [v1.4.302](https://github.com/stablyai/orca/releases/tag/v1.4.302), earlier today: switch agents in the middle of a chat.** Move a conversation from Claude to Codex, Antigravity or any installed agent and keep going.
> New here: automatic account switching for Codex and Antigravity terminals, a model and effort for every bot, and a default host for new worktrees.
> **New in this release**
> - 🔄 **Automatic account switching now covers Codex and Antigravity terminals:** Claude terminals already switched accounts on a usage limit since v1.4.302. Now Codex and Antigravity terminals and terminal workers that hit their limit start the switch on their own too: idle ones move to the next account right away, busy ones move when their turn ends, and each picks up where it left off.
> - 🤖 **Choose each bot's model and effort:** Every bot can now run on its own model and effort instead of its agent's default. Set them in Bot Settings with the same agent and model picker as chat, change them from the terminal with orca bot set, and when a bot proposes a new bot it can suggest a model and effort for you to accept. Chats on the bot's defaults pick up the change on their next turn. Open bot chat tabs also never close on their own now, ask cards with several questions let you skip one, and linked Waiting rows show what they wait on in their hover card.
> …

### [v1.4.302](https://github.com/stablyai/orca/releases/tag/v1.4.302)
<sub>2026-12-09 · 2d ago</sub>

> **Switch agents mid-chat and keep terminals going through usage limits ✨**
> Change which agent you are talking to without leaving the chat, and let automatic account switching pick up Claude terminals and workers the moment they hit a usage limit. Plus quiet bot side chats that tidy themselves up, MCP sign-in on remote hosts, clearer WSL move prompts and a long list of fixes and speedups.
> **New in this release**
> - 🔀 **Switch agents in the middle of a chat:** The composer's agent picker lets you move a conversation to another installed agent. A switch you make while an agent is still replying waits its turn, queued cards show which agent they will go to, the chat keeps its approval setting across the switch, and agents a remote host is too old to run stay visible with an update hint.
> - 🔄 **Automatic account switching for terminals:** A Claude terminal or terminal worker that hits its usage limit now starts the switch within seconds and picks up where it left off on the new account. Idle Claude and Antigravity terminals move over in place, busy ones move as soon as their turn ends, and Orca switches onward if the next account turns out to be signed out.
> - 🤖 **Bots that keep side chats tidy:** Bot side chats that sit quiet in the background for 7 days close on their own (history stays), while chats open in anyone's tabs stay put. Deleting a bot now also cleans up its chats, group homes and worktrees.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(antigravity): follow agy's keyring fallback window on Linux (#64631)](https://github.com/stablyai/orca/commit/99199dc8eb1e005858b10a5dd570fc16f055d752) | nwparker |
| 2026-12-11 | [fix(linux): route AppImage serve through CLI before Chromium starts (…](https://github.com/stablyai/orca/commit/68789a587236b8a2ec77c45d41199a6b01efc831) | nwparker |
| 2026-12-11 | [fix(serve): reject unreaped zombie X display servers (#64629)](https://github.com/stablyai/orca/commit/2b504c8e5c3c164d7a5f77a3bbc4a63f4092e5b6) | nwparker |
| 2026-12-11 | [fix(cli): reject directories as serve service launchers (#64623)](https://github.com/stablyai/orca/commit/0d46246286add89ffdd4998d4e02cbe85f80c3f0) | nwparker |
| 2026-12-11 | [feat(telemetry): add automatic account switching telemetry (#63492)](https://github.com/stablyai/orca/commit/d1607f936f8f712f7d80ab2f2c2bb547c573ebe0) | brennanb2025 |
| 2026-12-11 | [fix(linux): fall back to ORCA_APP_EXECUTABLE or system Electron in CL…](https://github.com/stablyai/orca/commit/306168aeb2c658f518cc65fc6c585e999bcf3cc4) | nwparker |
| 2026-12-11 | [test(activity-bar): unmount the hidden tab in the Hide focus tests (#…](https://github.com/stablyai/orca/commit/9b1720cbb46fe7d693334230df212dbb11b81686) | shr1ram |
| 2026-12-11 | [fix(native-chat): show the picked agent's commands and skills in the …](https://github.com/stablyai/orca/commit/6515629b8cae6b07e614834e00e713376c80982d) | dancvv |
| 2026-12-11 | [fix(sidebar): handle WSLg mouse-to-pen pointer handoff during header …](https://github.com/stablyai/orca/commit/c7bc83c1a1072e437ef65b2944f84a980d7c069c) | nwparker |
| 2026-12-11 | [fix(linux): disable GTK CSD shadow on frameless main window (#64626)](https://github.com/stablyai/orca/commit/2844c8b14feb097c77b47d52c1cde0c3abbee50b) | nwparker |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
