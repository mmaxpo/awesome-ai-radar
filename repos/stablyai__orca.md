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
| ⭐ **Stars** | 162.7k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [11.6k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.295](https://github.com/stablyai/orca/releases/tag/v1.4.295) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4439.6 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.295](https://github.com/stablyai/orca/releases/tag/v1.4.295)
<sub>2026-12-07 · today</sub>

> **Isolated Antigravity chats, a cleaner sidebar and more capable bots ✨**
> Orca keeps pace with Antigravity's ACP for leaner, isolated chats, plus a tidier sidebar and tabs, and bots that keep you in the loop in Slack. Also: Claude usage resets in Orca, faster cold starts on Windows and Linux, and fixes across chat, files, the browser and the phone app.
> **In case you missed it:** [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292), [v1.4.293](https://github.com/stablyai/orca/releases/tag/v1.4.293) and [v1.4.294](https://github.com/stablyai/orca/releases/tag/v1.4.294) added a multi repo source control view, WSL on by default, rounded tabs, image annotation in chat, fork and rewind for any agent, auto account switching and much faster worktree removal.
> **New in this release**
> - 🛰️ **Isolated Antigravity chats:** Orca's ACP integration already matches Antigravity's latest design: each chat runs isolated on its own server, carries less context and stays fast as you open more. Existing chats move over automatically, and forks or copies leave the original untouched.
> - 🔑 **Smoother Antigravity sign-in:** If you sign in to a different Google account in a terminal, Orca saves that account and launches with it instead of stopping with an error.
> …

### [v1.4.294](https://github.com/stablyai/orca/releases/tag/v1.4.294)
<sub>2026-12-07 · today</sub>

> **Fixes and polish on top of today's two big releases ✨**
> This is our third release today. Earlier today we shipped [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292) and [v1.4.293](https://github.com/stablyai/orca/releases/tag/v1.4.293), which brought most of the new features below. This release adds a few fixes and small improvements on top.
> **Earlier today in [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292)**
> - 🗂️ **Multi repo source control view:** Add a plain folder that holds several repositories as one project, with a worktree for every repository, one Source Control view across all of them and a combined pull request and CI badge.
> - 🪟 **WSL 2.0:** WSL hosts are out of Experimental and on by default for everyone on Windows.
> - 🎨 **Rounded tabs:** Tabs are rounded pills, and the focused group's tab stands out across splits.
> …

### [v1.4.293](https://github.com/stablyai/orca/releases/tag/v1.4.293)
<sub>2026-12-06 · today</sub>

> **Faster worktree removal, clearer WSL host status, and smoother bots ✨**
> This release makes removing worktrees in large repositories much faster, shows clearly when a WSL distro has stopped, and polishes chat, bots, source control, the phone app and Windows support.
> **In case you missed it:** [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292) was one of our biggest releases yet. It added a multi repo source control view, so a folder holding several repositories works as one project with one Source Control view and a combined pull request and CI badge. WSL hosts left Experimental and are on by default for everyone on Windows. Tabs became rounded pills, the app rail can auto-hide like the macOS Dock, and you can annotate chat images with numbered pins, boxes and notes. It also brought back Gemini CLI for Gemini Code Assist Standard and Enterprise, Vertex AI and paid API key users, added MiniMax Code and Qoder CLI CN, moved automatic account switching to Beta, and made phone connections redial as soon as your phone is back online. [Read the full v1.4.292 release notes](https://github.com/stablyai/orca/releases/tag/v1.4.292).
> - ⌨️ **Phone terminal typing fixed:** On Android, text typed into a phone terminal arrives in the right order again and the delete key works. Once your computer is on this version, reconnect your phone to pick up the fix.
> - 🗑️ **Faster worktree removal:** Deleting a worktree in a large repository hides it from the sidebar right away instead of waiting on background Git scans. Partial clones and the cleanup runner also do less Git work.
> - 🪟 **Clearer WSL host status:** Workspace cards and projects show Distro stopped when a WSL distro stops, Orca checks a stopped distro again when you come back to the app or switch to it, and saved WSL hosts stay disconnected while WSL hosts are turned off.
> …

### [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292)
<sub>2026-12-06 · yesterday</sub>

> **Multi Repo Source Control View, WSL 2.0, and rounded tabs ✨**
> This release brings a multi repo source control view, WSL 2.0 for everyone on Windows, rounded tabs, a collapsible app rail, and image annotation in chat.
> - 🗂️ **Multi repo source control view:** Add a plain folder that holds several repositories as one project. Each workspace gets a worktree for every repository, one Source Control view across all of them, a combined pull request and CI badge, and project environment variables.
> - 🪟 **WSL 2.0:** WSL hosts are out of Experimental and on by default. WSL distros connect when Orca starts, can be opened from paired desktops and phones, show distro names in any language, and have their own WSL hosts settings page. Existing Windows-drive projects keep using Windows Git.
> - 🎨 **Rounded tabs:** Tabs are now rounded pills in place of the rigid square tabs, and the focused group's tab stands out so you can see where you are across splits.
> - 🖍️ **Annotate images in chat:** Open a chat image, press Annotate, drop numbered pins or draw boxes, and add a note to each. The marked-up image and your notes go into your message.
> …

### [v1.4.291](https://github.com/stablyai/orca/releases/tag/v1.4.291)
<sub>2026-12-05 · 2d ago</sub>

> **Better performance, replies to chat messages, and smarter agent pickers ✨**
> This release improves performance across terminals, daemons and worktrees, adds replies to specific chat messages, redesigns the agent pickers, and gives bots item reassignment and quieter Home chats.
> - 💬 **Reply to a message and bigger chat text:** Reply to one specific message in a chat, set chat text up to 28 px with a configurable line height, and keep typing while a new worktree is still being created.
> - ✨ **Smarter agent pickers:** Agents sit in a left rail with one shared model row and search bar, effort is a slider with Fast on the same row, and queued messages keep the agent and options you picked for them.
> - 🤖 **Bots that hand off and stay quiet:** Reassign a bot item to another bot or to yourself, bots leave an item open while its pull request or worker is still active, and Home Chat folds background updates so what needs you stands out.
> - 📱 **Phone improvements:** Open Word, PowerPoint and Excel files in Quick Look or the system viewer, open browser tabs in the Floating Workspace, see Needs You on the app icon badge, and reconnect on your local network first after a drop.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [fix(ai-vault): include OpenCode cache tokens in session list totals (…](https://github.com/stablyai/orca/commit/d1f8498910279b66cb43ede92aff61fbe5385c6c) | o-gojayev |
| 2026-12-07 | [fix(cli): let a chat pick its own workspace when several share its fo…](https://github.com/stablyai/orca/commit/9a10e67bd5084c8afa208c79ba349d9f50994fef) | nwparker |
| 2026-12-07 | [fix(worktrees): stop counting .NET bin/ and obj/ build output as at-r…](https://github.com/stablyai/orca/commit/4196353fa304a7cd1c7c415956e157df1649f870) | nwparker |
| 2026-12-07 | [fix(ports): reach dev servers on IPv6 loopback through the localhost …](https://github.com/stablyai/orca/commit/97155f685a5fccf56938297891c3bffd7ba90549) | o-gojayev |
| 2026-12-07 | [fix(terminal): link Windows UNC paths with a $ host or share as one p…](https://github.com/stablyai/orca/commit/358a834c83ceca19c17698103f172f880103d452) | o-gojayev |
| 2026-12-07 | [fix(settings): decode .env escapes in one pass and strip inline comme…](https://github.com/stablyai/orca/commit/6bffa02f0b23449638ff47800b2ca17e77a15ee3) | alksv1 |
| 2026-12-07 | [fix(native-chat): show git's no-newline note as a faint meta row in t…](https://github.com/stablyai/orca/commit/e5d08c6a0e6aa882bcd29c393d84b7f9c100a018) | o-gojayev |
| 2026-12-07 | [fix(terminal): hang up the macOS login shell once its children exit s…](https://github.com/stablyai/orca/commit/4a37f7e1a8ded670805ceaeb5329315dd3899279) | oleksandr-soldatov |
| 2026-12-07 | [test(orchestration): hand the resumed follow-up over before a seriali…](https://github.com/stablyai/orca/commit/b8b0fa0ac096cdd18b4284be6a9f3602f2ad4cb3) | nwparker |
| 2026-12-07 | [fix(acp): send only the MCP transports the agent advertises (#59469)](https://github.com/stablyai/orca/commit/361c9abd564becc75118ebb111f90ce7fd9b689b) | Pr1p |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
