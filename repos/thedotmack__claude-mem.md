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
| ⭐ **Stars** | 121.2k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [88](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 66% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.1.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.3) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1015.2 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.1.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.3)
<sub>2026-12-01 · today</sub>

> **Critical fix**
> - **Images are captured again after install, repair and Setup** (#6667, thanks @Afloat16; #6685; reported by @vladasru-alt in #6657). Install and repair ran `bun install --omit=optional`, and that flag also dropped sharp's native platform packages (`@img/sharp-<os>-<cpu>` and libvips). sharp's JavaScript still resolved, so the install check passed, but every image observation was then skipped with `decoder_unavailable`. The server embedder now lives in its own `server-runtime` workspace, and install, repair and the Setup hook install only the `claude-mem-plugin` workspace, so sharp's platform packages are kept and the ~300 MB embedder still stays out for plugin-only users. Install now loads sharp during its critical-module check, so a missing decoder fails visibly. The Setup hook warns and names `npx claude-mem@latest repair` if the decoder can't load. If your images were being skipped, run `npx claude-mem@latest repair` once after updating.
> **New, off by default**
> - **Semantic distance cutoff for search** (#6649, thanks @Afloat16; asked for by @abt16v in #6642). `CLAUDE_MEM_SEARCH_MAX_DISTANCE` drops semantic matches above that distance before fusion, so unrelated nearest neighbours stop reaching per-prompt context. Exact keyword matches are always kept.
> - **Choose which observation types and concepts per-prompt context injects** (#6651, thanks @Afloat16; asked for by @maxmad64bis in #6629). `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_TYPES` and `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_CONCEPTS`. Empty keeps today's output.
> - **Synap preset for the OpenAI-compatible provider** (#6666, thanks @weare-linkrra).
> …

### [v17.1.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.2)
<sub>2026-11-30 · yesterday</sub>

> **Critical fixes**
> - **macOS: the observer finds your Claude login again** (#6598, thanks @AlkaidSTART). The macOS keychain can hold two "Claude Code-credentials" items, one under your user name and one under `claude-code-user`, and only one of them may carry the live login. claude-mem read a single account, so the observer reported "Not logged in" and capture stopped. It now checks `$USER` first (as Claude Code does), falls back to the other account when the first one has no usable login, and treats `security` exit code 44 as "not found" on every macOS language.
> - **Hooks work right after a `/plugin` update** (#6597, thanks @AlkaidSTART). After updating through `/plugin` and `/reload-plugins`, every hook could fail with `Executable not found in $PATH: "claude-mem"` until Claude Code was restarted, because the launcher self-heal ran only on a fresh start. It now also runs on resume, `/clear` and `/compact`. When the launcher is already in place it does nothing.
> - **A backup restore can no longer lose a write made during the restore** (#6609, thanks @ZedingZhang). On macOS and Linux, a commit from another process between the safety copy and the database swap was lost. The restore now holds an exclusive SQLite lock from the checkpoint until the swap is done.
> - **A restore stops when its checkpoint helper fails unexpectedly** (#6611, thanks @ZedingZhang). An unexpected exit from the checkpoint helper was reported as a successful restore, which could reuse observation IDs. The restore is now refused, the live rows are kept and the staging files are removed. Busy, locked and damaged-database results still follow their existing paths.
> **Fixes**
> …

### [v17.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.1)
<sub>2026-11-29 · 2d ago</sub>

> **Critical fixes**
> - **Pro, trial and TeamBrain seat accounts can finish setup on a Cloud Sync pairing** (#6531, thanks @Screddyice). On a computer with no Pro settings yet, setup offers only the Cloud Sync plans. When cmem.ai answered with a Pro account (paid, trial or complimentary) or a TeamBrain seat, the installer refused it with "The account did not return the selected Cloud Sync connection", so the checkout never finished. A complimentary Pro account hit this on every new machine. The installer now accepts that account's Cloud Sync connection and keeps your current memory provider. Hosted memory credentials are still never written or turned on by a Cloud Sync pairing.
> - **On Windows, the Pro checkout link opens whole** (#6536, thanks @DeryFerd). The installer opened links with `cmd /c start`, and `cmd.exe` cuts a URL at `&`, so the checkout page opened without its query string. Links now open through `explorer.exe` as one argument, and only `http:` and `https:` links are opened at all.
> **Fixes**
> - **Authored instructions survive a failed context write** (#6540, thanks @Afloat16). The Aider, MCP and Antigravity installers rewrote instruction files in place, so a full disk mid-write could cut a file down to its first line. The file is now written to a temporary copy and swapped in only when complete. Symbolic links and file permissions are kept.
> - **Advisor and deliverable capture read the whole transcript window** (#6541, thanks @Afloat16). A short read left zero bytes at the end of the window, so later advisor results and confirmed file writes were dropped. The reader now keeps reading until the window is full or the file ends.
> …

### [v17.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.0)
<sub>2026-11-29 · 2d ago</sub>

> **My Work, redesigned**
> My Work, Memory and setup now look and work like one app. (#6587, @thedotmack)
> - **One top bar everywhere:** My Work, Focus areas, Requests, Review Stack and My Rules, then Find work (Cmd K or Ctrl K), Memory and "…". On a phone the places sit in a bottom bar. Every page has its own address, so Back works.
> - **Home answers one question first:** how many requests are waiting on you. The first one leads with the thing to do.
> - **Requests** is its own page, with tabs for All, Needs you, Working, Idle and Shipped.
> - **Focus areas** has three tabs: Current, Suggested and Past focus. A big focus area opens into sub focus cards. You can rename or merge them, and move requests between them.
> …

### [v17.0.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.0.2)
<sub>2026-11-26 · 5d ago</sub>

> **Setup fixes**
> - **Setup no longer ends in dead ends** (#6501, @thedotmack). A few setup paths could never finish, or finished without syncing:
>   - When cmem.ai refused a new install for a clear reason (rate limit or daily limit), the next run kept failing without asking again. That refusal is now cleared, so the next run asks again. Anything less certain keeps today's behaviour, so no second identity is made.
>   - After you approved Cloud Sync, a worker that was already running without sync settings only printed a warning, so nothing synced until some later restart. Setup now waits for background work to finish (up to 5 minutes) and restarts the worker once. A worker run by your own process manager (`CLAUDE_MEM_WORKER_AUTOSTART=false` or `CLAUDE_MEM_WORKER_URL`) is left alone, and you are told to restart it there.
>   - Right after checkout, setup showed the $30/month hosted plan before you had a single synced memory. That step is gone. My Work shows it as a banner you can dismiss, only after this computer's first memory syncs, and never to people who kept Pro or already have a hosted observer.
>   - The "sign in later" link at the end of install started a pairing nothing ever checked, so it never worked. It is removed.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [chore: bump cmem-pro to 0.2.2 so installs get the Cowork fixes (#6684)](https://github.com/thedotmack/claude-mem/commit/1829af803f7ff782bc3d3d54adbcf5edd44098d1) | thedotmack |
| 2026-12-01 | [feat(doctor): report the settings file and the resolved Cloud Sync hu…](https://github.com/thedotmack/claude-mem/commit/8fad27ebf2b6a7c1590c3e4bb6c09e3f83a80265) | DeryFerd |
| 2026-12-01 | [chore: promote 17.1.3 for auto-update](https://github.com/thedotmack/claude-mem/commit/4718e450adc9fc5070153e3425327f6a15ae6003) | thedotmack |
| 2026-12-01 | [feat(teambrain): show the Cloud Sync state and upload backlog in stat…](https://github.com/thedotmack/claude-mem/commit/8be6fca9fe38a26713c811546560c85dda0eb44f) | ajsai47 |
| 2026-12-01 | [fix(sync): validate the Cloud Sync hub URL and refuse redirects (#6676)](https://github.com/thedotmack/claude-mem/commit/2d915df89dd3182fff1703a5750dfdf650876094) | DeryFerd |
| 2026-12-01 | [docs: update changelog for 17.1.3](https://github.com/thedotmack/claude-mem/commit/0f42ec3805237622c169d6dae59304433e7619a4) | thedotmack |
| 2026-12-01 | [chore: bump version to 17.1.3](https://github.com/thedotmack/claude-mem/commit/0d5369fb992cfb7f9b7a9c1d8a004d9854d1f78e) | thedotmack |
| 2026-12-01 | [feat(observer): route each session to its provider's OpenAI-compatibl…](https://github.com/thedotmack/claude-mem/commit/aece1bf192d79562f633f335b4daf2763fc6af25) | maxmad64bis |
| 2026-12-01 | [fix(setup): keep sharp's native decoder when the Setup hook installs …](https://github.com/thedotmack/claude-mem/commit/8a99f037bce9a2365d6b0aedf9dc401e871d3303) | thedotmack |
| 2026-12-01 | [feat: add Synap preset for the openai-compatible provider (#6666)](https://github.com/thedotmack/claude-mem/commit/1733059e3a29e21b91fb137f7d3886d7a1940705) | weare-linkrra |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
