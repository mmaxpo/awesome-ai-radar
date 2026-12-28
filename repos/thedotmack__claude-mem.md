# thedotmack/claude-mem

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/thedotmack/claude-mem)

> Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Long-term memory for Claude Code |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 124.4k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [134](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v18.0.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1281.1 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v18.0.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1)
<sub>2026-12-28 · today</sub>

> **Memory comes back by itself on macOS**
> A worker that has been running for a long time on a Mac can lose its connection to the keychain. From then on it can't read your Claude login, and nothing is saved, even though you are still signed in.
> - **The next prompt in Claude Code now replaces that worker**, and saving resumes. This happens at most once per outage, and only when macOS confirms the connection is gone. Work from the outage is not sent again.
> - **The notice gives the right steps.** In this case `npx claude-mem restart` doesn't help, because the old worker starts the new one. The notice now says to run `npx claude-mem stop`, then `npx claude-mem start`.
> - In Codex, the worker is replaced when a file is read, not on the prompt.
> - If you set `CLAUDE_MEM_WORKER_AUTOSTART=false`, your worker is left alone and the notice tells you what to do.
> …

### [v18.0.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.0)
<sub>2026-12-28 · today</sub>

> **Personal AI: type `/me`**
> Claude-Mem has always remembered your work. Now it can know you: your stories, the people who matter to you, and what you like and how that changed. It lives in a folder of plain files on your own computer, and you decide what it may look at. (#8320)
> - **Open it** with `/me` in Claude Code, `$claude-mem:me` in Codex, or `npx claude-mem me` in a terminal. Your page opens at `http://localhost:<port>/me`. Until you start yours, it shows an example, and its first story has the film.
> - **Nothing is read until you say so.** There are 35 parts of a life to open, close or lock, and one line answers all of them: "everyday, no family, never money". The private side opens only when you name a part.
> - **It works from what you already have.** With your yes, Claude goes through the old mail, chats, pages and folders you choose, and writes down what it finds with dates. A new taste sits beside the old one instead of replacing it.
> - **Your stories have pictures.** Your own photos come first. For the rest you choose free Unsplash photos, simple drawings, your ChatGPT plan through Codex, or your own image key. Only a few plain words for each scene leave your computer.
> …

### [v17.21.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0)
<sub>2026-12-27 · yesterday</sub>

> **Endless Mode: long sessions stay small**
> A coding agent sends every tool call and result again on every request. Endless Mode takes finished tool work out of the conversation once claude-mem has written an observation for it, and leaves that observation's one-line timeline entry in its place. It is off until you turn it on. (#8222)
> - **In Claude Code** it runs inside the plugin, with nothing between Claude Code and its provider. Set `CLAUDE_MEM_ENDLESS_MODE_ENABLED` to `true` in `~/.claude-mem/settings.json`. It needs an interactive session on Claude Code 2.1.347 or later. [How it works](https://docs.claude-mem.ai/endless-mode)
> - **In Codex and other agents** it runs in the new Wire Gateway: `claude-mem wire connect codex`, then `claude-mem wire routes endless <route> on`. It understands Codex's code mode, where one script makes many tool calls.
> - **Your words and the model's words stay.** Only tool calls and their results fold, and only once an observation exists.
> - **Savings depend on the session.** In a saved benchmark the same exercises were solved at $0.42 a session against $1.28, and some short Codex runs cost more. Compare a few of your own sessions.
> …

### [v17.20.9](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.9)
<sub>2026-12-26 · yesterday</sub>

> **New sessions no longer wait behind background work**
> On a large database with many branches and worktrees, the worker could sit at full CPU and new sessions could start without memory. @desmond-rai measured why in #8154. This release fixes most of it:
> - **Checking whether a project has any memory uses the index again.** Once the database had planner statistics, that check read whole tables. (#8155 by @0xArx)
> - **A new session goes ahead of background refreshes.** It no longer waits behind several cached blocks being rebuilt. (#8164 by @xinxuxin)
> - **Old commits no longer pile up in the cache.** Every commit, and in repositories with more than 2,000 refs every minute, left another cached block, and each save rebuilt up to 64 of them. Only the newest one per branch is kept. (#8176)
> - **Still open:** with many active worktrees of one repository, each save still rebuilds one block per worktree. #8154 stays open for that.
> …

### [v17.20.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8)
<sub>2026-12-25 · 2d ago</sub>

> **A stuck worker is replaced right away**
> - **claude-mem no longer goes quiet after it ends a stuck worker.** It ended the worker, then took the one it had just killed for a running worker and didn't start a new one. Nothing was saved until something else started a worker. The replacement now starts straight away. (#8131, reported and traced by @Mingbling1 in #8128)
> **Codex**
> - After a restart, a Codex subagent's tool calls stay with the project it had moved to, instead of going back to the one it started in. (#8130 by @wufei-png)
> - Codex turns now record which model you were using even when Codex hands over the answer directly, and claude-mem reads far less of the transcript to find it. (#8127 by @wufei-png)
> **Right project, right filters**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [fix(observer): scope conversation memories to the Stop commit (#8334)](https://github.com/thedotmack/claude-mem/commit/e0af0bc03beaad9caff43e99c33436a1cb299b6a) | junnhwan |
| 2026-12-28 | [fix(context): keep work-state lists separate across projects at Sessi…](https://github.com/thedotmack/claude-mem/commit/f742f40c979a2cbbd0107a1b946d14e9e0d10327) | junnhwan |
| 2026-12-28 | [fix(worker): guard the transcript segment read against foreign browse…](https://github.com/thedotmack/claude-mem/commit/4325c494503d2f3ab68e6eb1dadfd10d2b2c9cad) | DeryFerd |
| 2026-12-28 | [fix(worker): guard semantic context cwd resolution against foreign br…](https://github.com/thedotmack/claude-mem/commit/9e9dd678c8b89e1488f3e06ec51644e199aebfe5) | DeryFerd |
| 2026-12-28 | [fix(search): preserve relevance order across repeated day and file he…](https://github.com/thedotmack/claude-mem/commit/b997cf7f3b64baa51048b0a3183f8be502b8a97f) | wzxsdf |
| 2026-12-28 | [fix(search): return 400 for missing or blank by-file paths (#8327)](https://github.com/thedotmack/claude-mem/commit/df8c69ac5950a4aa1adc073674b213c6ce90d031) | wzxsdf |
| 2026-12-28 | [fix(timeline): reject impossible calendar dates before looking up mem…](https://github.com/thedotmack/claude-mem/commit/a498da76787a76cda1495e22b0c4bd04a47b7b58) | wzxsdf |
| 2026-12-28 | [chore: promote 18.0.1 for auto-update](https://github.com/thedotmack/claude-mem/commit/d69d07d0104c006dbd0ec8fa1dc3341dc03f7870) | thedotmack |
| 2026-12-28 | [docs: changelog for 18.0.1](https://github.com/thedotmack/claude-mem/commit/7ffc0abd6b9fb8bd1de0b9ad67a204e222d05a4a) | thedotmack |
| 2026-12-28 | [chore: bump version to 18.0.1](https://github.com/thedotmack/claude-mem/commit/8c2eb9badc2a66b34d69ab1a4b3a9459cdc4b7f1) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
