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
| ⭐ **Stars** | 172.5k |
| 🍴 **Forks** | 11.1k |
| 🐞 **Open issues + PRs** | [12.7k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.304](https://github.com/stablyai/orca/releases/tag/v1.4.304) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4601.3 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.304](https://github.com/stablyai/orca/releases/tag/v1.4.304)
<sub>2026-12-10 · today</sub>

> **Automatic account switching for Codex and Antigravity terminals, bots on their own model, and default hosts for worktrees ✨**
> 🔀 **Big one from [v1.4.302](https://github.com/stablyai/orca/releases/tag/v1.4.302), earlier today: switch agents in the middle of a chat.** Move a conversation from Claude to Codex, Antigravity or any installed agent and keep going.
> New here: automatic account switching for Codex and Antigravity terminals, a model and effort for every bot, and a default host for new worktrees.
> **New in this release**
> - 🔄 **Automatic account switching now covers Codex and Antigravity terminals:** Claude terminals already switched accounts on a usage limit since v1.4.302. Now Codex and Antigravity terminals and terminal workers that hit their limit start the switch on their own too: idle ones move to the next account right away, busy ones move when their turn ends, and each picks up where it left off.
> - 🤖 **Choose each bot's model and effort:** Every bot can now run on its own model and effort instead of its agent's default. Set them in Bot Settings with the same agent and model picker as chat, change them from the terminal with orca bot set, and when a bot proposes a new bot it can suggest a model and effort for you to accept. Chats on the bot's defaults pick up the change on their next turn. Open bot chat tabs also never close on their own now, ask cards with several questions let you skip one, and linked Waiting rows show what they wait on in their hover card.
> …

### [v1.4.302](https://github.com/stablyai/orca/releases/tag/v1.4.302)
<sub>2026-12-09 · yesterday</sub>

> **Switch agents mid-chat and keep terminals going through usage limits ✨**
> Change which agent you are talking to without leaving the chat, and let automatic account switching pick up Claude terminals and workers the moment they hit a usage limit. Plus quiet bot side chats that tidy themselves up, MCP sign-in on remote hosts, clearer WSL move prompts and a long list of fixes and speedups.
> **New in this release**
> - 🔀 **Switch agents in the middle of a chat:** The composer's agent picker lets you move a conversation to another installed agent. A switch you make while an agent is still replying waits its turn, queued cards show which agent they will go to, the chat keeps its approval setting across the switch, and agents a remote host is too old to run stay visible with an update hint.
> - 🔄 **Automatic account switching for terminals:** A Claude terminal or terminal worker that hits its usage limit now starts the switch within seconds and picks up where it left off on the new account. Idle Claude and Antigravity terminals move over in place, busy ones move as soon as their turn ends, and Orca switches onward if the next account turns out to be signed out.
> - 🤖 **Bots that keep side chats tidy:** Bot side chats that sit quiet in the background for 7 days close on their own (history stays), while chats open in anyone's tabs stay put. Deleting a bot now also cleans up its chats, group homes and worktrees.
> …

### [v1.4.301](https://github.com/stablyai/orca/releases/tag/v1.4.301)
<sub>2026-12-09 · yesterday</sub>

> **Bots remember the chat you left open ✨**
> This is a small update to [v1.4.300](https://github.com/stablyai/orca/releases/tag/v1.4.300). Switching between bots now brings you back to the chat you were reading, with the cursor ready in its message box, instead of jumping to Home Chat every time.
> **New in this release**
> - 🤖 **Bots keep your place:** Switch to another bot and back, and Orca reopens the side chat or thread you left open in that bot. This works the same from the Bots sidebar, sidebar search, Up Next badges, hover cards, the Activity Inbox, collapsed bot avatars and Cmd+J.
> **Recent releases**
> **[v1.4.300](https://github.com/stablyai/orca/releases/tag/v1.4.300)**
> …

### [android-v0.0.76](https://github.com/stablyai/orca/releases/tag/android-v0.0.76) — Orca Mobile Android android-v0.0.76 _(pre-release)_
<sub>2026-12-09 · yesterday</sub>

> Thank you so much for using Orca and for your continued support! ❤️
> **The short version**
> 0.0.76 builds on 0.0.75. For the big picture, read the [0.0.75 notes](https://github.com/stablyai/orca/releases/tag/android-v0.0.75). This is a small release. It adds:
> - **Reviewing changes:** If the file you tapped has already left Changes, for example because it was committed on your computer, the phone shows "Select a file to review" instead of opening a different file.
> - **When a terminal ends:** Close the last terminal on your computer and the phone switches to the empty session with Create Tab, as the desktop does.
> - **Languages:** The descriptions for /new, /clear, /compact, /mcp, /model, /effort and /plan are translated, and screen readers read a group chat's Back button in your language.
> …

### [v1.4.300](https://github.com/stablyai/orca/releases/tag/v1.4.300)
<sub>2026-12-09 · yesterday</sub>

> **One-step browser import, a friendlier Workspace Cleanup and calmer phone connections ✨**
> Bring your history, cookies, extensions and saved logins over from another browser in one dialog, review and tidy old workspaces with a cleaner Workspace Cleanup, and keep the Orca phone app connected when you switch apps and come back. Plus workers that keep your saved permission setting on paired computers, lighter background workers and a long list of fixes for WSL, terminals, Git and the editor.
> **New in this release**
> - 🌐 **Import from your browser in one step:** One "Import from your browser" dialog replaces the old cookie-only menus. Pick a browser profile, choose history, cookies, extensions and saved logins, and see a summary with a Retry option if anything fails.
> - 🧹 **A friendlier Workspace Cleanup:** Preview what a turned-off rule would remove before turning it on, get the same "Pin and keep" confirmation when you change a project's cleanup setting, and keep your scan and checked boxes when you close and reopen Review workspaces. The settings, review dialog and confirmation have a cleaner layout, and workspaces with unreadable activity now say "Activity unknown".
> - 📱 **Calmer phone connections:** The Orca phone app no longer drops and rebuilds its connection or flashes reconnect banners when you come back from another app, and the built-in browser scrolls by touch on iPad again. These come in a phone app update from the App Store and Google Play, not the usual in-app update, so check the store for an Orca update in about 2 days.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(mobile): name the bot on a created bot card's Open button for scr…](https://github.com/stablyai/orca/commit/add779285fd5cbd3fd833fe80a4840ec46b42050) | AmethystLiang |
| 2026-12-10 | [fix(native-chat): let a queued agent switch leave a failed or stuck t…](https://github.com/stablyai/orca/commit/a7ec4af5b1ffa660fd9f21a2cbfb58aead29bb35) | AmethystLiang |
| 2026-12-10 | [fix(plugins): skip the catalog fetch when the update under review is …](https://github.com/stablyai/orca/commit/3ade20e89b11904eee65b07322674836465a2e20) | AmethystLiang |
| 2026-12-10 | [fix(bots): open bot chats from the sidebar while a VM build sheet cov…](https://github.com/stablyai/orca/commit/57956fa21c3e012e4be622eb140449d8b67f71f3) | nwparker |
| 2026-12-10 | [fix(bots): refresh the open phone item page after a refused reply, an…](https://github.com/stablyai/orca/commit/7527eea1f172763b9b748c649c69f0019319afb9) | AmethystLiang |
| 2026-12-10 | [fix(telegram): deliver every owed answer once, to the right message a…](https://github.com/stablyai/orca/commit/ae6bae8d3375feeeee9ccdb821ad414d3383482c) | Jinwoo-H |
| 2026-12-10 | [fix(mobile): localize server update failure summaries (#58423)](https://github.com/stablyai/orca/commit/ab31200f56f4f1d242776037941cc42d0487d5d7) | AmethystLiang |
| 2026-12-10 | [feat(wsl): offline end state for leftover bridge projects, behind a d…](https://github.com/stablyai/orca/commit/f82af3f7a20f600f30e9e05d68492905604f5034) | nwparker |
| 2026-12-10 | [fix(telegram): files reach the agent (saved locally; images also go w…](https://github.com/stablyai/orca/commit/08f0ecb2b81f7c88f9ee4205621fc59d7f79a4fd) | Jinwoo-H |
| 2026-12-10 | [fix(telegram): keep a link and its people until Reconnect pairs, cap …](https://github.com/stablyai/orca/commit/0a23da71af31a523d26572032f6eb0a3cbaf3526) | Jinwoo-H |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
