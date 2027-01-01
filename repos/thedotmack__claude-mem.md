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
| ⭐ **Stars** | 124.8k |
| 🍴 **Forks** | 11.1k |
| 🐞 **Open issues + PRs** | [252](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v18.4.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.4.0) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1589.3 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v18.4.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.4.0)
<sub>2026-12-31 · yesterday</sub>

> **Access requests in a group chat reach the right agent**
> - **Someone asks for access in a chat you observe, and the agent of the person they asked hears about it.** "Can you share the repo with Jordan?" goes through TeamBrain with who asked, for whom, for what and in which chat. The rest of the chat isn't sent. (#8589)
> - If nobody is named, it goes to the one teammate who shares that project, or else to the person whose chat it is. Only that person can read it.
> - **It never gives anyone access.** The person asked decides, and their agent can mark the request as given or declined. [How it works](https://docs.claude-mem.ai/usage/teambrain)
> **Top of mind keeps the right things on top**
> - **Pin a rule or a job, and it stays at the top until you take the pin off.** (#8587)
> …

### [v18.3.1](https://github.com/thedotmack/claude-mem/releases/tag/v18.3.1)
<sub>2026-12-30 · yesterday</sub>

> **More installs finish**
> - **Where GitHub can't be reached, the install now finishes.** Claude-Mem needs Bun, and Bun came only from GitHub's download servers, which often don't answer in China. When that download never arrives, the installer gets the same build from Bun's own npm package, through the npm registry you already use, and checks it before opening it. A download that is stuck gives way after 30 seconds. (#8584)
> - **On Windows, a security program that holds the new file no longer stops the install.** This happened most in South Korea and Brazil. (#8584)
> - While GitHub can't be reached, code search stays off, and the installer tells you how to add it later with `npx claude-mem repair`.

### [v18.3.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.3.0)
<sub>2026-12-30 · yesterday</sub>

> **Connect Claude-Mem to another app without leaving the chat**
> - **One line draws the connect card inside a chat.** Paste it into any chat that can draw a widget: `<script src="https://unpkg.com/claude-mem/connect.js"></script>`. Pick your app and press one button.
> - Claude, Cursor and VS Code open with everything filled in. ChatGPT, Gemini, Grok and Perplexity get the address copied and open at the right page. Apps on your computer get one command to copy.
> - The card follows the chat's light or dark colors. It sends nothing anywhere and holds no codes or keys. [How to use it](https://docs.claude-mem.ai/usage/connect-card) (#8540)
> **Recent facts stay in new sessions**
> - When the startup context runs over its limit, the newest facts now stay in. Going over by one character used to drop them all. (#8541, thanks @Screddyice)
> …

### [v18.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v18.2.0)
<sub>2026-12-30 · 2d ago</sub>

> **More Macs finish updating**
> - **Updates carry on when Claude Code refreshes another plugin.** Until now, a refresh in the middle of an update made Claude-Mem stop and stay on the old version.
> - **A Mac that goes to sleep during an update gets its full time when it wakes.** The time asleep no longer counts. (#8520)
> If your Mac stayed on an older version, it gets another try with 18.2.0. You don't have to do anything.
> **Send a story's film to my-space.ai**
> - When you share a story from `/me`, you can watch its film there and choose whether it goes along. The switch starts on for "As it is" and off for "Cleaned", because names inside a film can't be taken out. (#8519)
> …

### [v18.1.2](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.2)
<sub>2026-12-29 · 2d ago</sub>

> **Live capture keeps working with a large history**
> 18.1.1 kept the worker answering, but with a very large history it was still busy counting past turns long after your first session ended, and most new activity in that time was not saved.
> - **The worker no longer counts past turns by itself.** To see the count, run `npx claude-mem observer backfill-titans`.
> - **A count or backfill you start yourself now takes breaks**, so live capture can get through while it runs.
> - Thanks to @AlexanderKrum666 for testing 18.1.1 on a 2 GB history and measuring what was lost. (#8473, for #8430)
> If you turned off updates or went back to 18.0.1 because of this, 18.1.2 is the version to try.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(session-store): normalize legacy epoch seconds on orphaned sessio…](https://github.com/thedotmack/claude-mem/commit/790093ff8449a213253d6579cb4063cf0d5ddfbf) | shuhuNB515 |
| 2027-01-01 | [fix(project-name): decode spaces and accents in Azure DevOps remotes …](https://github.com/thedotmack/claude-mem/commit/e7d611964d4b75a96d1e9e9722c2dbeca2612638) | Kavin-bm |
| 2027-01-01 | [fix(antigravity): prevent stale tool results and cross-tab error leak…](https://github.com/thedotmack/claude-mem/commit/42ec75c9962c45f0e915e4c0982c696cab505b6f) | jayshen2 |
| 2027-01-01 | [fix(wire): close pattern detector leaks and bound cut PEM spans (#8805)](https://github.com/thedotmack/claude-mem/commit/7fd21041b27a7737b66a356f6bedfd12c9316a39) | jayshen2 |
| 2027-01-01 | [fix(advisor): keep a turn's advice and privacy through a compaction (…](https://github.com/thedotmack/claude-mem/commit/637b828af9a49a9935d7d1e7d240c6fc30f2a78a) | mmoore950 |
| 2027-01-01 | [fix(wire): scrub the keys of dozens more services (#8802)](https://github.com/thedotmack/claude-mem/commit/b2ff6bacf4c3dfb51ea72574fff67b87b13a2842) | Umais-Adeed |
| 2027-01-01 | [fix(wire): scrub a private key that was cut before its END line (#8801)](https://github.com/thedotmack/claude-mem/commit/6c87b17bc6c91f246230b155801d64fdd62e118b) | Umais-Adeed |
| 2027-01-01 | [fix(observer): see gh writes with -R, a joined -X, uploads and workfl…](https://github.com/thedotmack/claude-mem/commit/437650cecf1f024d4a4e820d40f0440c180550cd) | Umais-Adeed |
| 2027-01-01 | [fix(observer): see kubectl, helm, terraform and docker-compose writes…](https://github.com/thedotmack/claude-mem/commit/7327a7c7ad9d83e009b51d01fa89991e2f61a1b5) | Umais-Adeed |
| 2027-01-01 | [fix(observer): see curl writes whose options are joined (#8798)](https://github.com/thedotmack/claude-mem/commit/06df45122a47c78c86cf0a7bcb824d11a4ce0b29) | Umais-Adeed |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
