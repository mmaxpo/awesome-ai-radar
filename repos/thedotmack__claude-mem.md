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
| ⭐ **Stars** | 124.2k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [144](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.20.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1242.3 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.20.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8)
<sub>2026-12-25 · today</sub>

> **A stuck worker is replaced right away**
> - **claude-mem no longer goes quiet after it ends a stuck worker.** It ended the worker, then took the one it had just killed for a running worker and didn't start a new one. Nothing was saved until something else started a worker. The replacement now starts straight away. (#8131, reported and traced by @Mingbling1 in #8128)
> **Codex**
> - After a restart, a Codex subagent's tool calls stay with the project it had moved to, instead of going back to the one it started in. (#8130 by @wufei-png)
> - Codex turns now record which model you were using even when Codex hands over the answer directly, and claude-mem reads far less of the transcript to find it. (#8127 by @wufei-png)
> **Right project, right filters**
> …

### [v17.20.7](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.7)
<sub>2026-12-25 · today</sub>

> **Long turns no longer stall the worker**
> - **Saving an event stays fast however long the turn gets.** claude-mem keeps a searchable archive of each turn, and adding one event read every row the turn already had. In a turn with tens of thousands of events, such as one prompt running many subagents, the worker stopped answering and events were skipped. The archive now has an index for that lookup: with 70,000 rows in the turn, one event takes 0.16 ms instead of 155 ms. (#8124, reported and diagnosed by @Mingbling1 in #8123)
> - The index is built once, on the first event saved after updating. That took about a second on a 2 GB test database.

### [v17.20.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.6)
<sub>2026-12-25 · today</sub>

> **Saving keeps up on a busy Windows PC**
> - **claude-mem no longer starts git for every event.** The worker looked up the project of each event by starting git and waiting for it. On a busy Windows PC those waits piled up, hooks gave up and events were not saved. It now asks git once per folder and asks again when the folder's repository changes. My Work also opens with far fewer git starts. (#8122 by @LuckVd, reported by @Gekkeloetje in #8121 and @Lamona1226 in #8119)
> **Setup uploads nothing unless you choose it**
> - In browser setup, recent conversations and every detected tool now start unticked. The page shows in full what an upload would send and who receives it, and the product-improvement choice starts off. Setup finishes without uploading anything. (#8120)
> **Cloud Sync**
> - On a Mac, Claude Desktop and Codex Desktop can show a small panel after a compaction during a Cloud Sync trial with no card saved. **Not now** hides it, it shows at most three times per trial, and `CLAUDE_MEM_CLOUD_SYNC_PANEL=off` turns it off. On Windows it is off unless you turn it on. (#7747, #7748 by @ajsai47)
> …

### [v17.20.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.5)
<sub>2026-12-25 · yesterday</sub>

> **claude-mem no longer stops other programs**
> - **Stopping, restarting or updating claude-mem could close an unrelated program.** After a reboot or a crash, claude-mem still had the process numbers of its old helpers on file. If your system had since given one of those numbers to another program, claude-mem stopped that program, on Windows together with everything it had started. It now checks when a process started, and leaves alone any that started after its own record was written. (#8077, reported by @doosexpressy-dev in #8075)
> **OMP saves your work again behind an HTTP proxy**
> - The OMP hook reaches the worker on your own machine directly when a proxy is set. If the proxy could not reach your machine, no prompt, tool call or summary was saved and no memory was added. (#8076 by @socaseinpoint)
> **Hooks stay current on every host**
> - Codex, T3 Code and the other hosts now replace an outdated hook launcher when a session starts, as Claude Code already did. `doctor` compares against the installed plugin, and `teambrain status` shows your local versions. (#8064 by @Screddyice)
> …

### [v17.20.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.4)
<sub>2026-12-24 · yesterday</sub>

> **Pi saves your work again behind an HTTP proxy**
> - **Pi reaches the local worker directly when a proxy is set.** With `HTTP_PROXY` or Pi's own `httpProxy` setting, the Pi extension asked the proxy for the worker on your own machine. If the proxy could not reach it, no prompt, tool call or summary was saved and no memory was added. Requests to this machine now skip the proxy; everything else still uses it. This is the Pi side of the fix in 17.20.3. (#8037 by @socaseinpoint)
> **More secrets are redacted before they are stored**
> - Replicate API tokens. (#8029 by @KhadeerBasha1232)
> - RubyGems API keys. (#8025 by @KhadeerBasha1232)
> - Netlify tokens. (#8027 by @KhadeerBasha1232)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(observer): settle billed output failures without resending the ba…](https://github.com/thedotmack/claude-mem/commit/f84429dbf537040e98ea6d906b67a925ec8e444c) | ZedingZhang |
| 2026-12-26 | [Keep each installer alias with one verified Cloud Sync account (#8140)](https://github.com/thedotmack/claude-mem/commit/09592f4dfc8ac49d7d6eda23f6caa305e23364b2) | wiesenthal |
| 2026-12-26 | [fix(observer): reserve the recovery budget before parallel field comp…](https://github.com/thedotmack/claude-mem/commit/046b25cf9ad543d836b22ed67fe5c4ce249914a1) | ZedingZhang |
| 2026-12-26 | [fix(viewer): show the configured Claude auth method in AI Provider an…](https://github.com/thedotmack/claude-mem/commit/7d10a41339d62a0c3c743b7995bb31a4373a3a3f) | wufei-png |
| 2026-12-26 | [fix(observer): keep reused tool IDs from hiding gaps in other session…](https://github.com/thedotmack/claude-mem/commit/cb3c328cfd3f3891e07ae63e42948b238bb20c09) | wufei-png |
| 2026-12-26 | [feat(provider): add dory2-metal preset for the openai-compatible prov…](https://github.com/thedotmack/claude-mem/commit/7644f5bb31959ab5b0c1f8abc89c91ddcdf57b96) | maralski |
| 2026-12-26 | [test(installer): keep real version checks in noninteractive installer…](https://github.com/thedotmack/claude-mem/commit/3101f0f5271f926a4beea148b0ad378142da2436) | wiesenthal |
| 2026-12-26 | [feat(telemetry): add an opt-in pilot that mirrors events to Tinybird …](https://github.com/thedotmack/claude-mem/commit/220d8ca8e99498571c3c29f96dd163c4f82a3fae) | wiesenthal |
| 2026-12-26 | [fix(imessage-mac): say why names are missing correctly in the chat pi…](https://github.com/thedotmack/claude-mem/commit/3122ddf26479c2e38cf1de1aaea4d350bb79ca48) | thedotmack |
| 2026-12-26 | [feat(imessage-mac): clearer chat picker that explains missing people …](https://github.com/thedotmack/claude-mem/commit/2b255fadf8abfbbcd32234aef8b763c06623c680) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
