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
| ⭐ **Stars** | 123.5k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [112](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.16.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.1) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1180.5 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.16.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.1)
<sub>2026-12-20 · today</sub>

> **Starting a Cloud Sync trial connects this computer in the same step**
> - **Choosing the free Cloud Sync trial on the setup page now brings this computer along** (#7548 by @thedotmack). Since 17.3.1 the trial opened in a separate tab, and you had to come back to setup and press Connect your device afterwards; most people stopped in between. Now the installer opens the trial with this computer attached: start the trial, type the code the setup page shows when cmem.ai asks, and this computer syncs.
>   - The trial never depends on the connection. If the installer can't attach this computer, or no new tab opens within 15 seconds, the setup page offers the direct trial link as before.

### [v17.16.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.0)
<sub>2026-12-20 · today</sub>

> **A Cloud Sync status line at the top of every session**
> - **Every session now opens with one line about Cloud Sync** (#7516 by @thedotmack), where the free-trial pitch used to be. It shows whether sync is on, how many memories and computers you have, and when this computer last synced.
>   - **On a Cloud Sync trial**, the line shows the days left. Without a saved card it links to https://cmem.ai/add-card, where you can add one for $0 today.
>   - **When sync is behind or stuck**, the line says how many records are waiting to upload, or how many need attention.
>   - **Without Cloud Sync**, the line offers a 30-day free trial at https://cmem.ai/try-sync. A stopped plan links to https://cmem.ai/restart-sync.
>   - The line costs your session no wait: claude-mem asks cmem.ai for your plan at most every 15 minutes, in the background, and never asks any other server.
> …

### [v17.15.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.15.2)
<sub>2026-12-20 · today</sub>

> **Fixes search by meaning on many Intel and AMD computers**
> - **Search by meaning finds the right memories again on x86 processors without VNNI** (#7543 by @thedotmack, reported by @Sceletor in #7537). Since 17.5.0, these computers gave nearly every memory the same fingerprint, so the right one often did not come up. This affects AMD Ryzen up to the 5000 series and most Intel desktop processors before the 12th generation. Apple Silicon and other ARM computers were not affected.
>   - **Your search index is rebuilt for you** on every Intel and AMD computer, on your own machine and at low priority. It uses no model tokens, and your memories do not change. With a large history it can take a while; until it finishes, some older memories are found by keyword only.
> **Auto-update**
> - **A Mac that goes to sleep during an update no longer has that update cancelled when it wakes** (#7541 by @thedotmack).
> **Other fixes**
> …

### [v17.15.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.15.1)
<sub>2026-12-20 · today</sub>

> **Fixes temp folders that could fill a Windows drive**
> - **Claude-mem no longer fills the Windows temp folder** (#7533 by @thedotmack, reported by @DamienLaw in #7531). Since 17.14.0, in a large Git repository with unmerged branches, reads could leave `claude-mem-merge-tree-*` folders behind. One computer collected 96 GB in 22 hours. A Git check that ran over its 5-second limit was never fully stopped, so its folder couldn't be deleted, and the next read started another one.
>   - **The leftover folders are deleted for you.** The worker starts removing them 5 minutes after the update. A large backlog can take hours.
>   - A slow check is now stopped completely and not repeated on every read. This also ends the extra disk and processor use.
> **New**
> - **QwenCloud preset for the OpenAI-compatible provider** (#7526 by @kwy404). Pick `qwencloud` and add your key; the address and model are filled in.
> …

### [v17.15.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.15.0)
<sub>2026-12-19 · today</sub>

> **Cloud Sync starts the moment you connect, plus better search and about 40 fixes**
> - **Cloud Sync starts as soon as your computer is connected** (#7514 by @thedotmack). Setup said "connected", but the worker only picked up the connection once every remaining setup screen was finished. If you closed the page or the terminal first, nothing synced until the worker next restarted. Now it starts within seconds.
>   - **Already connected and seeing nothing sync?** Updating restarts the worker, which picks up your saved connection. You can also run `npx claude-mem restart`.
> **New**
> - **Your 2026 year in review gets an invitation** (#7438 by @ajsai47). Until January 13, Claude Code and Codex sessions can show a small reminder with your own counts, at most four times and no more than once a day. The recap opens on your computer, and nothing is posted for you. To stop it for good, click × or run `npx claude-mem@latest 2026 --dismiss`. To never see it, set `CLAUDE_MEM_ANNOUNCEMENTS` to `off` in `~/.claude-mem/settings.json`.
> - **Record Goose sessions** (#7457, #7461 and #7462 by @ajsai47). A Goose plugin saves your sessions, including tool calls that fail, and searches your memories. See the [Goose guide](https://docs.claude-mem.ai/goose-integration).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [feat(hooks): recall past decisions on follow-up prompts with CLAUDE_M…](https://github.com/thedotmack/claude-mem/commit/60071f3c9151cf004e2aafb3d9801b6d77c639c8) | Screddyice |
| 2026-12-20 | [docs(cursor): explain what "Not used recently" means before revoking …](https://github.com/thedotmack/claude-mem/commit/cc0a21324adedb33f1b21e5002323a57a93b5efb) | Screddyice |
| 2026-12-20 | [feat(examples): add a Zapier Catch Hook handoff with an explicit revi…](https://github.com/thedotmack/claude-mem/commit/50a87db78cef7cf64d9fd511996d8a8a1f545323) | priy-anshugupta |
| 2026-12-20 | [fix(search): print filter-only searches as an empty query instead of …](https://github.com/thedotmack/claude-mem/commit/5f48fcd09abd7c844df22e4b61dde62f74d2bec0) | HEOJUNFO |
| 2026-12-20 | [chore: promote 17.16.1 for auto-update](https://github.com/thedotmack/claude-mem/commit/abcffcd2b0d9c567e6d3f6d14207330a6f2670df) | claude |
| 2026-12-20 | [docs: regenerate changelog for 17.16.1](https://github.com/thedotmack/claude-mem/commit/25e22d087e793c8c1dbbb625d2e4a83504980d65) | claude |
| 2026-12-20 | [chore: release 17.16.1 (#7554)](https://github.com/thedotmack/claude-mem/commit/74cd9ba3a1598baa537645efed2b478cf3e9d6c1) | thedotmack |
| 2026-12-20 | [fix(setup): start the Cloud Sync trial with this computer attached (#…](https://github.com/thedotmack/claude-mem/commit/6efc0c4c192c3507dab18564cd0450616b5376cb) | thedotmack |
| 2026-12-20 | [chore: promote 17.16.0 for auto-update](https://github.com/thedotmack/claude-mem/commit/f35ad775613dc1542c16f733a1a755729af40b56) | claude |
| 2026-12-20 | [docs: regenerate changelog for 17.16.0](https://github.com/thedotmack/claude-mem/commit/b708d38789e2280cc6d5a61421e0804bcde35bc5) | claude |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
