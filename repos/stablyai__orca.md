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
| ⭐ **Stars** | 144.6k |
| 🍴 **Forks** | 9.3k |
| 🐞 **Open issues + PRs** | [10.6k](https://github.com/stablyai/orca/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `ghostty` `terminal` `opencode` `orchestration` `worktrees` `pi` `mobile-app` `agent-ide` `ai-agents` `yc-backed` `automation` `bot` `grok-bot` `hermes-agent` `muse` `openclaw` `runtime` `swarm` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-03-17 |
| 📦 **Latest release** | [v1.4.282](https://github.com/stablyai/orca/releases/tag/v1.4.282) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3784.1 MB |
| 🌐 **Website** | https://orca.dev |

## 📦 Recent releases

### [v1.4.282](https://github.com/stablyai/orca/releases/tag/v1.4.282)
<sub>2026-11-29 · today</sub>

> **Native Windows on Arm, a new Activity inbox & more ways to work from your phone ✨**
> Orca now runs natively on Windows on Arm. On desktop, the new Activity inbox puts agent and bot updates in one place. On your phone, you can work with project files and manage more of a paired computer without heading back to your desk.
> - 🪟 **Native Windows on Arm.** This release includes a dedicated Arm64 installer and automatic updates for the Arm64 build.
> - [experimental] 🧭 **One inbox for agent and bot activity.** Find the Activity inbox under **Activity Center**. It shows unread agent replies, agents waiting on you, and bot items that need your input in one list, newest first. We’ll improve this experimental inbox in future releases based on your feedback.
> - 📱 **Do more from your phone.** Search and edit workspace files, upload or share them, and add, clone or create projects on a paired computer. You can also open **Edit computer** on your phone to update Orca and agent command-line tools on supported computers.
> - ⚡ **A lighter desktop.** Orca loads more of its components only when you need them, keeps fewer inactive chats in memory, and does less work to update large workspace lists.
> …

### [v1.4.281](https://github.com/stablyai/orca/releases/tag/v1.4.281)
<sub>2026-11-28 · yesterday</sub>

> **Even better agy support, app rail polish & Phone app improvements ✨**
> - 🚀 **Even better agy support.** Chats and terminals use the agy account you picked, even if an older version restores a previous sign-in.
> - 🧭 **UI polish across the app rail.** Artifacts, Automations, Skills, Tasks and Plugins share a consistent page style. Turn on the app rail in **Settings → Experimental → App Rail**.
> - 📱 **Phone app improvements.** Session tabs move into a sidebar, the browser gets a bottom bar, and pairing takes one tap. Terminal keys fit on one row. Search a workspace, comment on diff lines, or continue a Pi terminal in chat.
> - 🤖 **Bots that are easier to follow.** Bots react only when a reaction is their whole answer, and a Slack thread asking to connect an app says where the Connect card is. Each bot’s automation list opens filtered to that bot. Folded bots get a right-click menu and an attention ring.
> - 🔌 **More reliable bot tools.** A bot's Integrations tab lists tools connected with a key, answers to item questions show their formatting, and Google Calendar, Docs and Gmail handle long lists, attachments and bad dates better.
> …

### [v1.4.280](https://github.com/stablyai/orca/releases/tag/v1.4.280)
<sub>2026-11-27 · 2d ago</sub>

> **Rename bot threads, answer in chat & grab browser annotations ✨**
> - 🧠 **Using Antigravity (agy)? Update to v1.4.280.** Use Antigravity only through the `agy` CLI or in Orca chat. To align with Antigravity’s guidance on supported integrations, this release removes support for using `agy` to check quota in the standalone usage meter, generate bot avatars, or write source control text such as commit messages.
> - 🤖 **Make bot spaces your own.** Rename group rooms and threads right from their tabs. A pinned amber gauge makes it easier to see when a bot has paused at its usage limit.
> - 💬 **Better bot follow-ups in Slack.** Bots can follow up in the thread or DM where you asked them to start background work. Orca also does less work to send everyday replies.
> - 💬 **Answer agent questions where you type.** The Chat UI brings questions into the prompt band above the message box.
> - 🌐 **Grab a spot on the page to annotate.** The browser annotation palette opens at the bottom in Grab mode, ready to select an element.
> …

### [v1.4.279](https://github.com/stablyai/orca/releases/tag/v1.4.279)
<sub>2026-11-27 · 2d ago</sub>

> **Cleaner Git review and easier browser annotations ✨**
> Made the Git diff review side panel cleaner, brought Graph into Changes, and made the browser annotation palette movable.
> - 🔀 **Cleaner Git review:** Find Create PR beside the branch name and file-list controls beside the files they affect. Open Graph from the Changes menu.
> - 🌐 **Annotate where you work:** Move the annotation palette beside the part of the page you want to discuss, then select an element or draw on a screenshot.
> - 🧠 **More reliable agent hooks:** Keep custom Droid hook commands and recognize existing hooks when refreshing agent configuration.
> **About Orca Bots (Beta) <img src="https://raw.githubusercontent.com/stablyai/orca/main/src/shared/bot-mascots/A1.webp" alt="Orca" width="36" height="36" valign="middle" />**
> …

### [v1.4.278](https://github.com/stablyai/orca/releases/tag/v1.4.278)
<sub>2026-11-26 · 3d ago</sub>

> Thank you for using Orca and sharing your feedback. ❤️
> **Smoother long replies, Antigravity on agy, six new apps & downloads to your computer ✨**
> - 💬 **Long chat replies stream smoothly.** Claude and Codex replies grow a few words at a time instead of stalling and jumping, and typing stays responsive while they stream.
> - 🚀 **Antigravity runs on agy with one sign-in.** Every Antigravity chat now uses agy, and you can sign agy in without leaving Orca. Gemini CLI is removed, since Google now points people to Antigravity.
> - 🧩 **Connect six more apps in one click.** ClickUp, Airtable, Todoist, Zapier, Granola and Intercom join the app catalog, no Composio account needed.
> - 💾 **Save downloads to this computer.** Files you download from a page running on a server workspace can be saved straight to your own computer, streamed so memory stays flat.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [fix(bots): show Suggestions Start/Dismiss actions on devices without …](https://github.com/stablyai/orca/commit/3623701ac30117f6a0ada111533ca367bdfcaaa6) | daikivazi |
| 2026-11-29 | [fix(editor): give the editor focus back when the line-number menu clo…](https://github.com/stablyai/orca/commit/67e7d0eba6427da4253c5d2339326317786c2b56) | yeong-chae |
| 2026-11-29 | [fix(native-chat): read OMP ask fields wrapped in a matching <label fo…](https://github.com/stablyai/orca/commit/4aa1ba9c7c202b19ecd96d255ba935d9f93a91f4) | Aeternologist |
| 2026-11-29 | [fix(settings): show Chat UI list scrollbar at rest; keyboard-scroll r…](https://github.com/stablyai/orca/commit/97b3279addcd24000527eec58ccf1c92dd0ecfdf) | AmethystLiang |
| 2026-11-29 | [perf(terminal): pack multi-attribute and BMP scrollback lines in xter…](https://github.com/stablyai/orca/commit/132e0e3f94ba202ff3295d1a5c7466afecad702c) | nwparker |
| 2026-11-29 | [chore(ci): drop dead module_cache warm restore from pr.yml unit shard…](https://github.com/stablyai/orca/commit/24a04dd0ddbb753c67e3cbd5e40b8a71ac4665be) | nwparker |
| 2026-11-29 | [Update README downloads badge (#52454)](https://github.com/stablyai/orca/commit/56fd98582f954733553ced92ed022440abd35347) | buf0-bot[bot] |
| 2026-11-29 | [perf(deps): dedupe @radix-ui/react-dialog via pnpm override (#52487)](https://github.com/stablyai/orca/commit/7c5c653f9fab78fe2fa7aaff3d027e04553a1585) | nwparker |
| 2026-11-29 | [fix(agent-hooks): recognise Orca's own Windows exec-form hook entries…](https://github.com/stablyai/orca/commit/a1a1e533a6a2a1dc672dc7dfaf1f8a0384dce6e0) | nwparker |
| 2026-11-29 | [perf(packaging): bundle lazy qrcode chunk and prune sonner/argparse f…](https://github.com/stablyai/orca/commit/4deb8f1f91db88d26b4bdd7af99308d342b284f4) | nwparker |

[See all commits ↗](https://github.com/stablyai/orca/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stablyai/orca.git
```
