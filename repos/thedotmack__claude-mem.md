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
| ⭐ **Stars** | 124.5k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [164](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v18.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.0) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1500.3 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v18.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.0)
<sub>2026-12-29 · today</sub>

> **Personal AI stories & short films**
> - **Share stories on `my-space.ai`** cleaned up or as they are, and turn a story into a short film drawn by your own Claude. (#8363, #8377)
> - **Better Personal AI defaults:** Plays the public YouTube upload of the film, reads "family excluded" as a no, classifies 24-hour times and time ranges cleanly, and adds first entries under existing section wording. (#8354, #8358, #8360, #8384)
> **Top of mind & memory quality**
> - **Layer 3 re-observation:** Real memory misses now re-observe automatically through your configured observer with no daily cap or wait, and file under the missed turn by number. (#8244, #8356, #8364, #8369)
> - **No silent count cuts & broader agent support:** Rules, tools, and graph nodes are no longer cut off by count limits, and Gemini and Codex both get Top of Mind. (#8385)
> …

### [v18.0.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1)
<sub>2026-12-28 · yesterday</sub>

> **Memory comes back by itself on macOS**
> A worker that has been running for a long time on a Mac can lose its connection to the keychain. From then on it can't read your Claude login, and nothing is saved, even though you are still signed in.
> - **The next prompt in Claude Code now replaces that worker**, and saving resumes. This happens at most once per outage, and only when macOS confirms the connection is gone. Work from the outage is not sent again.
> - **The notice gives the right steps.** In this case `npx claude-mem restart` doesn't help, because the old worker starts the new one. The notice now says to run `npx claude-mem stop`, then `npx claude-mem start`.
> - In Codex, the worker is replaced when a file is read, not on the prompt.
> - If you set `CLAUDE_MEM_WORKER_AUTOSTART=false`, your worker is left alone and the notice tells you what to do.
> …

### [v18.0.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.0)
<sub>2026-12-28 · yesterday</sub>

> **Personal AI: type `/me`**
> Claude-Mem has always remembered your work. Now it can know you: your stories, the people who matter to you, and what you like and how that changed. It lives in a folder of plain files on your own computer, and you decide what it may look at. (#8320)
> - **Open it** with `/me` in Claude Code, `$claude-mem:me` in Codex, or `npx claude-mem me` in a terminal. Your page opens at `http://localhost:<port>/me`. Until you start yours, it shows an example, and its first story has the film.
> - **Nothing is read until you say so.** There are 35 parts of a life to open, close or lock, and one line answers all of them: "everyday, no family, never money". The private side opens only when you name a part.
> - **It works from what you already have.** With your yes, Claude goes through the old mail, chats, pages and folders you choose, and writes down what it finds with dates. A new taste sits beside the old one instead of replacing it.
> - **Your stories have pictures.** Your own photos come first. For the rest you choose free Unsplash photos, simple drawings, your ChatGPT plan through Codex, or your own image key. Only a few plain words for each scene leave your computer.
> …

### [v17.21.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0)
<sub>2026-12-27 · 2d ago</sub>

> **Endless Mode: long sessions stay small**
> A coding agent sends every tool call and result again on every request. Endless Mode takes finished tool work out of the conversation once claude-mem has written an observation for it, and leaves that observation's one-line timeline entry in its place. It is off until you turn it on. (#8222)
> - **In Claude Code** it runs inside the plugin, with nothing between Claude Code and its provider. Set `CLAUDE_MEM_ENDLESS_MODE_ENABLED` to `true` in `~/.claude-mem/settings.json`. It needs an interactive session on Claude Code 2.1.347 or later. [How it works](https://docs.claude-mem.ai/endless-mode)
> - **In Codex and other agents** it runs in the new Wire Gateway: `claude-mem wire connect codex`, then `claude-mem wire routes endless <route> on`. It understands Codex's code mode, where one script makes many tool calls.
> - **Your words and the model's words stay.** Only tool calls and their results fold, and only once an observation exists.
> - **Savings depend on the session.** In a saved benchmark the same exercises were solved at $0.42 a session against $1.28, and some short Codex runs cost more. Compare a few of your own sessions.
> …

### [v17.20.9](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.9)
<sub>2026-12-26 · 2d ago</sub>

> **New sessions no longer wait behind background work**
> On a large database with many branches and worktrees, the worker could sit at full CPU and new sessions could start without memory. @desmond-rai measured why in #8154. This release fixes most of it:
> - **Checking whether a project has any memory uses the index again.** Once the database had planner statistics, that check read whole tables. (#8155 by @0xArx)
> - **A new session goes ahead of background refreshes.** It no longer waits behind several cached blocks being rebuilt. (#8164 by @xinxuxin)
> - **Old commits no longer pile up in the cache.** Every commit, and in repositories with more than 2,000 refs every minute, left another cached block, and each save rebuilt up to 64 of them. Only the newest one per branch is kept. (#8176)
> - **Still open:** with many active worktrees of one repository, each save still rebuilds one block per worktree. #8154 stays open for that.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [fix(imessage): redact secrets in cleanMessageText even without angle …](https://github.com/thedotmack/claude-mem/commit/f59358e15ac9df8e87424adde26195a3d1d37b24) | xqnode |
| 2026-12-29 | [fix(sync): preserve keyed redaction for nested, oversize, and duplica…](https://github.com/thedotmack/claude-mem/commit/a285bcf88ce35a4392f6a10a07417203f19b44a0) | xqnode |
| 2026-12-29 | [fix(archive): find single Han characters in archived conversations (#…](https://github.com/thedotmack/claude-mem/commit/88c6694a5a5e69a474bfd1e9e386dd89a916b19b) | liugedragon |
| 2026-12-29 | [fix(wire-gateway): restore rewritten placeholders without {{ in non-s…](https://github.com/thedotmack/claude-mem/commit/22a209d55bef6df36f2b4f41327d035cce86ddad) | Ethan-Wang-dev |
| 2026-12-29 | [fix(wire-gateway): respect GEMINI_CLI_HOME when wiring Gemini CLI (#8…](https://github.com/thedotmack/claude-mem/commit/3d361d0515bb535b815dc0f78ec83cfad2636421) | Ethan-Wang-dev |
| 2026-12-29 | [chore: promote 18.1.0 for auto-update](https://github.com/thedotmack/claude-mem/commit/26f3847983baba90bc29baf9e939037c57f45094) | claude |
| 2026-12-29 | [fix(top-of-mind): show every match the model names, as on cmem.ai (#8…](https://github.com/thedotmack/claude-mem/commit/7ef569a3304795c1b46182e7e8a1eabc3bd4220a) | thedotmack |
| 2026-12-29 | [docs: remove published Unreleased section after 18.1.0](https://github.com/thedotmack/claude-mem/commit/a144ce3f01ed05b3c51a41dd9fe89e1769e48234) | ajsai47 |
| 2026-12-29 | [fix(install): say when Claude-Mem has no login to write notes with (#…](https://github.com/thedotmack/claude-mem/commit/82a4fec5c1cc707da4d1107bae144d9564f50614) | thedotmack |
| 2026-12-29 | [fix(claude-md): use the checkout project when regenerating folder con…](https://github.com/thedotmack/claude-mem/commit/514a8eab53ead64214be665aadbba0debf829611) | liugedragon |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
