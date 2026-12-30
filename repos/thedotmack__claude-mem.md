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
| ⭐ **Stars** | 124.6k |
| 🍴 **Forks** | 11.1k |
| 🐞 **Open issues + PRs** | [146](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v18.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.2.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1496.3 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v18.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.2.0)
<sub>2026-12-30 · today</sub>

> **More Macs finish updating**
> - **Updates carry on when Claude Code refreshes another plugin.** Until now, a refresh in the middle of an update made Claude-Mem stop and stay on the old version.
> - **A Mac that goes to sleep during an update gets its full time when it wakes.** The time asleep no longer counts. (#8520)
> If your Mac stayed on an older version, it gets another try with 18.2.0. You don't have to do anything.
> **Send a story's film to my-space.ai**
> - When you share a story from `/me`, you can watch its film there and choose whether it goes along. The switch starts on for "As it is" and off for "Cleaned", because names inside a film can't be taken out. (#8519)
> …

### [v18.1.2](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.2)
<sub>2026-12-29 · today</sub>

> **Live capture keeps working with a large history**
> 18.1.1 kept the worker answering, but with a very large history it was still busy counting past turns long after your first session ended, and most new activity in that time was not saved.
> - **The worker no longer counts past turns by itself.** To see the count, run `npx claude-mem observer backfill-titans`.
> - **A count or backfill you start yourself now takes breaks**, so live capture can get through while it runs.
> - Thanks to @AlexanderKrum666 for testing 18.1.1 on a 2 GB history and measuring what was lost. (#8473, for #8430)
> If you turned off updates or went back to 18.0.1 because of this, 18.1.2 is the version to try.
> …

### [v18.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.1)
<sub>2026-12-29 · today</sub>

> **The worker keeps answering with a large history**
> In 18.1.0, the first session to finish after a start made the worker count every past turn in one go. With a large history it stopped answering, used a full CPU core, and did the same again after each restart.
> - **The worker now stays responsive while it counts**, and the count itself is much faster. It still sends nothing to a model.
> - Thanks to @AlexanderKrum666 for a report precise enough to find it. (#8455, for #8430)
> **Privacy**
> - Private text and secrets are stripped from imported Claude Code memories and from GBrain pages before they are cut to length. (#8402, #8403, thanks @xqnode)
> …

### [v18.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.0)
<sub>2026-12-29 · yesterday</sub>

> **Personal AI stories & short films**
> - **Share stories on `my-space.ai`** cleaned up or as they are, and turn a story into a short film drawn by your own Claude. (#8363, #8377)
> - **Better Personal AI defaults:** Plays the public YouTube upload of the film, reads "family excluded" as a no, classifies 24-hour times and time ranges cleanly, and adds first entries under existing section wording. (#8354, #8358, #8360, #8384)
> **Top of mind & memory quality**
> - **Layer 3 re-observation:** Real memory misses now re-observe automatically through your configured observer with no daily cap or wait, and file under the missed turn by number. (#8244, #8356, #8364, #8369)
> - **No silent count cuts & broader agent support:** Rules, tools, and graph nodes are no longer cut off by count limits, and Gemini and Codex both get Top of Mind. (#8385)
> …

### [v18.0.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1)
<sub>2026-12-28 · 2d ago</sub>

> **Memory comes back by itself on macOS**
> A worker that has been running for a long time on a Mac can lose its connection to the keychain. From then on it can't read your Claude login, and nothing is saved, even though you are still signed in.
> - **The next prompt in Claude Code now replaces that worker**, and saving resumes. This happens at most once per outage, and only when macOS confirms the connection is gone. Work from the outage is not sent again.
> - **The notice gives the right steps.** In this case `npx claude-mem restart` doesn't help, because the old worker starts the new one. The notice now says to run `npx claude-mem stop`, then `npx claude-mem start`.
> - In Codex, the worker is replaced when a file is read, not on the prompt.
> - If you set `CLAUDE_MEM_WORKER_AUTOSTART=false`, your worker is left alone and the notice tells you what to do.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore: release 18.3.0 (#8543)](https://github.com/thedotmack/claude-mem/commit/14d5e9ca0a5082411104d6ad4c6ea953056739c2) | thedotmack |
| 2026-12-30 | [perf(sqlite): fetch observation bodies after limiting file history (#…](https://github.com/thedotmack/claude-mem/commit/e6988ac26c9493f458ab5c580969f952e5b3070b) | ramizwebti |
| 2026-12-30 | [Add the connect card, drawn in any chat with one line (#8540)](https://github.com/thedotmack/claude-mem/commit/7cb2ef90b87b87959ae2285b0a4eddd998364d6e) | thedotmack |
| 2026-12-30 | [fix(context): keep the newest facts that fit in the startup budget (#…](https://github.com/thedotmack/claude-mem/commit/c27855d8f52bfc30c4a1039a96f523932d5e3de2) | Screddyice |
| 2026-12-30 | [fix(provider): show the right key prefix in the Flatkey hint (#8539)](https://github.com/thedotmack/claude-mem/commit/69c94f1685621b90e6806a59609a000033cb34e3) | thedotmack |
| 2026-12-30 | [fix(observer): file a resumed Claude Code conversation under the chec…](https://github.com/thedotmack/claude-mem/commit/0ab64f36acb8d15c19c6b6d97382780d1defc7ed) | GGGODLIN |
| 2026-12-30 | [docs: describe Flatkey by what it offers and fix the key prefix (#8538)](https://github.com/thedotmack/claude-mem/commit/c29c4f737474934c215f7f0f94061d1b64d39b91) | AM-young-fun |
| 2026-12-30 | [fix(privacy): honour CLAUDE_MEM_EXCLUDED_PROJECTS saved as a JSON lis…](https://github.com/thedotmack/claude-mem/commit/f5aec43f603822255aa2f02b4de5aedb06fe8cbc) | Aman4563 |
| 2026-12-30 | [fix(search): honor date bounds on timeline anchors (#8535)](https://github.com/thedotmack/claude-mem/commit/3d6d58abf805ba5f1f605b0ade5ca8108c64fc05) | fireheartjerry |
| 2026-12-30 | [chore: promote 18.2.0 for auto-update](https://github.com/thedotmack/claude-mem/commit/82b7bcc188665c0be9109b0eeb1cfc6cfe7fea4f) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
