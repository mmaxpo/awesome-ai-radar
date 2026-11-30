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
| ⭐ **Stars** | 120.8k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [108](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 66% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.1) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 992.2 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.1)
<sub>2026-11-29 · today</sub>

> **Critical fixes**
> - **Pro, trial and TeamBrain seat accounts can finish setup on a Cloud Sync pairing** (#6531, thanks @Screddyice). On a computer with no Pro settings yet, setup offers only the Cloud Sync plans. When cmem.ai answered with a Pro account (paid, trial or complimentary) or a TeamBrain seat, the installer refused it with "The account did not return the selected Cloud Sync connection", so the checkout never finished. A complimentary Pro account hit this on every new machine. The installer now accepts that account's Cloud Sync connection and keeps your current memory provider. Hosted memory credentials are still never written or turned on by a Cloud Sync pairing.
> - **On Windows, the Pro checkout link opens whole** (#6536, thanks @DeryFerd). The installer opened links with `cmd /c start`, and `cmd.exe` cuts a URL at `&`, so the checkout page opened without its query string. Links now open through `explorer.exe` as one argument, and only `http:` and `https:` links are opened at all.
> **Fixes**
> - **Authored instructions survive a failed context write** (#6540, thanks @Afloat16). The Aider, MCP and Antigravity installers rewrote instruction files in place, so a full disk mid-write could cut a file down to its first line. The file is now written to a temporary copy and swapped in only when complete. Symbolic links and file permissions are kept.
> - **Advisor and deliverable capture read the whole transcript window** (#6541, thanks @Afloat16). A short read left zero bytes at the end of the window, so later advisor results and confirmed file writes were dropped. The reader now keeps reading until the window is full or the file ends.
> …

### [v17.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.0)
<sub>2026-11-29 · today</sub>

> **My Work, redesigned**
> My Work, Memory and setup now look and work like one app. (#6587, @thedotmack)
> - **One top bar everywhere:** My Work, Focus areas, Requests, Review Stack and My Rules, then Find work (Cmd K or Ctrl K), Memory and "…". On a phone the places sit in a bottom bar. Every page has its own address, so Back works.
> - **Home answers one question first:** how many requests are waiting on you. The first one leads with the thing to do.
> - **Requests** is its own page, with tabs for All, Needs you, Working, Idle and Shipped.
> - **Focus areas** has three tabs: Current, Suggested and Past focus. A big focus area opens into sub focus cards. You can rename or merge them, and move requests between them.
> …

### [v17.0.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.0.2)
<sub>2026-11-26 · 3d ago</sub>

> **Setup fixes**
> - **Setup no longer ends in dead ends** (#6501, @thedotmack). A few setup paths could never finish, or finished without syncing:
>   - When cmem.ai refused a new install for a clear reason (rate limit or daily limit), the next run kept failing without asking again. That refusal is now cleared, so the next run asks again. Anything less certain keeps today's behaviour, so no second identity is made.
>   - After you approved Cloud Sync, a worker that was already running without sync settings only printed a warning, so nothing synced until some later restart. Setup now waits for background work to finish (up to 5 minutes) and restarts the worker once. A worker run by your own process manager (`CLAUDE_MEM_WORKER_AUTOSTART=false` or `CLAUDE_MEM_WORKER_URL`) is left alone, and you are told to restart it there.
>   - Right after checkout, setup showed the $30/month hosted plan before you had a single synced memory. That step is gone. My Work shows it as a banner you can dismiss, only after this computer's first memory syncs, and never to people who kept Pro or already have a hosted observer.
>   - The "sign in later" link at the end of install started a pairing nothing ever checked, so it never worked. It is removed.
> …

### [v17.0.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.0.1)
<sub>2026-11-26 · 3d ago</sub>

> **Critical fixes**
> - **The setup page shows your cmem.ai device code, and reopening after it expires gets a fresh one** (#6500, @thedotmack). After you pick Cloud Sync and start the free trial, cmem.ai asks for a device code. That code was only printed in the terminal, which most people never look at because setup runs in the browser. The checkout step now shows **Your device code** with a copy button, next to "Waiting for this device to connect…". If the code expired, **Reopen** sent you back to a dead link with the same expired code. It now starts a new pairing with a new code. The code is never put in a URL, log line or analytics event, and the page reads it from a route only this machine can reach.
> - **Windows: My Work reads no longer hang when a recent Bash command holds regex-shaped text** (#6471, thanks @zhangkom, closes #6470 reported by @ingermaa). Shell text such as `s.replace(/\r\n/g, ' ')` was taken for an absolute path. Resolving `/\r\n/g,` could produce a UNC network path, and project discovery stalled while Windows tried a network lookup. Text that starts with a slash and a backslash is now ignored on Windows. Drive paths and POSIX paths are read as before.
> - **Windows: OMP capture and Screenpipe saves reach the worker again** (#6481, thanks @AyhamJo7, refs #6477 reported by @Jumpstile). On Windows the OMP hook and the Screenpipe skill posted to port 37777 by default. The worker picks its default port from a hash of the data folder, so on a default Windows install nothing listened on 37777 and OMP sessions were not recorded, with no error shown. Both now work out the default port the same way the worker does. A port saved in `settings.json` is still used first, and macOS and Linux are unchanged. **OMP users on Windows: run `npx claude-mem install --ide omp` once after updating.** The OMP hook is a copied file, so an update alone does not replace it.
> **Fixes**
> - **Claude provider: condensing an oversized field now follows `CLAUDE_MEM_OBSERVER_MAX_OUTPUT_TOKENS`** (#6508, thanks @0xABCD01, closes #6503 reported by @JonT6). The setting sized the condense request on the HTTP providers, but the Claude call never passed it. The request asked for the full 12,800 characters, and the extra output was billed and then clipped. At the default setting the Claude condense request now asks for 8,192 characters, the same as the HTTP providers. The Agent SDK has no per-request output cap, so on this path the setting sizes the request and is not a hard limit.
> …

### [v17.0.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.0.0)
<sub>2026-11-26 · 4d ago</sub>

> **Review Stack in My Work**
> - Open **Review Stack** in local My Work or in your signed-in Cloud Sync Work View to review files, images, links and other work your agents submit. Browse lets you flip through a stack. Switch to Work to mark a card Seen, save it for later or leave a follow-up.
> - Hold **Seen** for three seconds to mark a whole Focus Area seen. You can undo the group action, revisit a card and find saved items and follow-ups across paired devices.
> **Claude-Mem Messages for macOS**
> - Choose Messages on your Mac or an authorized Photon iMessage line in the app. For Mac Messages, select the chats and the topics to watch. For Photon, add the line to the groups you want to observe. New group conversations become searchable Claude-Mem notes in a project for each chat.
> - The read-only observer starts with new messages when you begin listening. From Terminal, use `npx claude-mem imessage mac` to check access, list chats, save picks, listen and import contact names. `npx claude-mem imessage setup` configures the Photon line.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [fix(privacy): anchor fully-private prompt turns outside user_prompts …](https://github.com/thedotmack/claude-mem/commit/ae324f4401c6ea6df36f872368f2b35573274c69) | shuhuNB515 |
| 2026-11-30 | [test: skip real-Chrome browser tests outside CI unless CLAUDE_MEM_BRO…](https://github.com/thedotmack/claude-mem/commit/aa4865a213bb137781430518dfdb19f94eb1b883) | thedotmack |
| 2026-11-30 | [docs(configuration): document CLAUDE_MEM_WELCOME_HINT_ENABLED and whi…](https://github.com/thedotmack/claude-mem/commit/5214a9e800d0acbeaeffd9e49103249c8b18a005) | thedotmack |
| 2026-11-30 | [docs(cursor): link the Gemini provider settings table from the Cursor…](https://github.com/thedotmack/claude-mem/commit/a9db4e011bed14673170531e3ab6da488016e58e) | shuhuNB515 |
| 2026-11-30 | [Import the last 30 days of chats into dated project observations — te…](https://github.com/thedotmack/claude-mem/commit/4c71a74495ff699b2cd82cd083024d250d75dab8) | thedotmack |
| 2026-11-30 | [fix(viewer): normalize legacy seconds epochs before every date read (…](https://github.com/thedotmack/claude-mem/commit/9f8d2fbf2961d249aeba440ae107ef1de2f46320) | shuhuNB515 |
| 2026-11-30 | [fix(worker): refuse an invalid worker port instead of caching NaN or …](https://github.com/thedotmack/claude-mem/commit/61f7e3a9312bbff5454f07a2b7530f5e81e7c869) | shuhuNB515 |
| 2026-11-30 | [feat(observer): allow overriding the implicit default model (#6526)](https://github.com/thedotmack/claude-mem/commit/335ef5b39ee5a86b256f7b71935fbd3b4c795a32) | maxmad64bis |
| 2026-11-30 | [Set up Cloud Sync from the current agent workspace and import recent …](https://github.com/thedotmack/claude-mem/commit/10faf7a0c4a496b20458b0a09a2e3e48f78b983e) | thedotmack |
| 2026-11-30 | [fix(agent-cost-report): leave claude-mem observer sessions out of age…](https://github.com/thedotmack/claude-mem/commit/e9816f9a73300a8cc363955d11e4b5238b407553) | vinirib |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
