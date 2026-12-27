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
| ⭐ **Stars** | 124.3k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [132](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.21.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1253.2 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.21.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0)
<sub>2026-12-27 · today</sub>

> **Endless Mode: long sessions stay small**
> A coding agent sends every tool call and result again on every request. Endless Mode takes finished tool work out of the conversation once claude-mem has written an observation for it, and leaves that observation's one-line timeline entry in its place. It is off until you turn it on. (#8222)
> - **In Claude Code** it runs inside the plugin, with nothing between Claude Code and its provider. Set `CLAUDE_MEM_ENDLESS_MODE_ENABLED` to `true` in `~/.claude-mem/settings.json`. It needs an interactive session on Claude Code 2.1.347 or later. [How it works](https://docs.claude-mem.ai/endless-mode)
> - **In Codex and other agents** it runs in the new Wire Gateway: `claude-mem wire connect codex`, then `claude-mem wire routes endless <route> on`. It understands Codex's code mode, where one script makes many tool calls.
> - **Your words and the model's words stay.** Only tool calls and their results fold, and only once an observation exists.
> - **Savings depend on the session.** In a saved benchmark the same exercises were solved at $0.42 a session against $1.28, and some short Codex runs cost more. Compare a few of your own sessions.
> …

### [v17.20.9](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.9)
<sub>2026-12-26 · today</sub>

> **New sessions no longer wait behind background work**
> On a large database with many branches and worktrees, the worker could sit at full CPU and new sessions could start without memory. @desmond-rai measured why in #8154. This release fixes most of it:
> - **Checking whether a project has any memory uses the index again.** Once the database had planner statistics, that check read whole tables. (#8155 by @0xArx)
> - **A new session goes ahead of background refreshes.** It no longer waits behind several cached blocks being rebuilt. (#8164 by @xinxuxin)
> - **Old commits no longer pile up in the cache.** Every commit, and in repositories with more than 2,000 refs every minute, left another cached block, and each save rebuilt up to 64 of them. Only the newest one per branch is kept. (#8176)
> - **Still open:** with many active worktrees of one repository, each save still rebuilds one block per worktree. #8154 stays open for that.
> …

### [v17.20.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8)
<sub>2026-12-25 · yesterday</sub>

> **A stuck worker is replaced right away**
> - **claude-mem no longer goes quiet after it ends a stuck worker.** It ended the worker, then took the one it had just killed for a running worker and didn't start a new one. Nothing was saved until something else started a worker. The replacement now starts straight away. (#8131, reported and traced by @Mingbling1 in #8128)
> **Codex**
> - After a restart, a Codex subagent's tool calls stay with the project it had moved to, instead of going back to the one it started in. (#8130 by @wufei-png)
> - Codex turns now record which model you were using even when Codex hands over the answer directly, and claude-mem reads far less of the transcript to find it. (#8127 by @wufei-png)
> **Right project, right filters**
> …

### [v17.20.7](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.7)
<sub>2026-12-25 · yesterday</sub>

> **Long turns no longer stall the worker**
> - **Saving an event stays fast however long the turn gets.** claude-mem keeps a searchable archive of each turn, and adding one event read every row the turn already had. In a turn with tens of thousands of events, such as one prompt running many subagents, the worker stopped answering and events were skipped. The archive now has an index for that lookup: with 70,000 rows in the turn, one event takes 0.16 ms instead of 155 ms. (#8124, reported and diagnosed by @Mingbling1 in #8123)
> - The index is built once, on the first event saved after updating. That took about a second on a 2 GB test database.

### [v17.20.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.6)
<sub>2026-12-25 · yesterday</sub>

> **Saving keeps up on a busy Windows PC**
> - **claude-mem no longer starts git for every event.** The worker looked up the project of each event by starting git and waiting for it. On a busy Windows PC those waits piled up, hooks gave up and events were not saved. It now asks git once per folder and asks again when the folder's repository changes. My Work also opens with far fewer git starts. (#8122 by @LuckVd, reported by @Gekkeloetje in #8121 and @Lamona1226 in #8119)
> **Setup uploads nothing unless you choose it**
> - In browser setup, recent conversations and every detected tool now start unticked. The page shows in full what an upload would send and who receives it, and the product-improvement choice starts off. Setup finishes without uploading anything. (#8120)
> **Cloud Sync**
> - On a Mac, Claude Desktop and Codex Desktop can show a small panel after a compaction during a Cloud Sync trial with no card saved. **Not now** hides it, it shows at most three times per trial, and `CLAUDE_MEM_CLOUD_SYNC_PANEL=off` turns it off. On Windows it is off unless you turn it on. (#7747, #7748 by @ajsai47)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(mcp): find linked tool calls from every observation in a batch (#…](https://github.com/thedotmack/claude-mem/commit/711a9b2bb8d471a726ae573437159955fb708ded) | JennyMa11 |
| 2026-12-27 | [fix(my-work): keep an active subagent visible when its observation le…](https://github.com/thedotmack/claude-mem/commit/fb21ed0a45fb1acac29036903e6107fd8b3c7bd1) | JennyMa11 |
| 2026-12-27 | [fix(export): validate project filters before writing memory archives …](https://github.com/thedotmack/claude-mem/commit/8bd35c0218f50c2fd15f39e92efcc487d1ee6a94) | liugedragon |
| 2026-12-27 | [fix(viewer): let the IME handle project picker keys during compositio…](https://github.com/thedotmack/claude-mem/commit/4bf89f99de5ab821df557014aff2cd1b6c16ee62) | liugedragon |
| 2026-12-27 | [fix(my-work): do not decide a suggestion when the browser cancels the…](https://github.com/thedotmack/claude-mem/commit/6a489ebb959711b1a163b11935d4b194cead4b3f) | HEOJUNFO |
| 2026-12-27 | [fix(opencode): honor known subagent settings across failed session lo…](https://github.com/thedotmack/claude-mem/commit/318585f3b9a121c79ff03c1ada592a64ce7ded7a) | JennyMa11 |
| 2026-12-27 | [fix(recovery): resolve task IDs before replaying work-state writes (#…](https://github.com/thedotmack/claude-mem/commit/47f0a6febaf91814435cefbc7b5b041c864f64ad) | JennyMa11 |
| 2026-12-27 | [fix(cli): accept a UTF-8 BOM in top-of-mind graph files (#8255)](https://github.com/thedotmack/claude-mem/commit/a373c913c4a882f99bfeb9cbb811a29c242e7f85) | liugedragon |
| 2026-12-27 | [fix(recovery): account for earlier work-state entries in a limited pr…](https://github.com/thedotmack/claude-mem/commit/b89cee069f9fb4ab53c792c628cab7b5112f584e) | JennyMa11 |
| 2026-12-27 | [fix(my-work): preserve rule sources across Markdown breaks in archive…](https://github.com/thedotmack/claude-mem/commit/f6846f6cc6f7b1cc8a17367659de8ce352874b5b) | liugedragon |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
