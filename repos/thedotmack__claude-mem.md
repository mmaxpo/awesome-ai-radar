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
| ⭐ **Stars** | 121.4k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [107](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 66% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1004.8 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.0)
<sub>2026-12-02 · yesterday</sub>

> **Automatic Review Stack**
> - Open Review Stack in My Work to swipe through files your agent made, published deliverables and requests waiting for your decision. Claude-Mem adds cards from the work it has already recorded.
> - Open a captured file on the worker that saved it or follow a published link from either viewer. Codex sessions can contribute confirmed files. Agents connected to a remote worker send file cards with the filename and version while keeping the local file and its path on the source machine.
> - With Work View sharing enabled, review cards and your Seen, Saved and follow-up actions are available across devices. You can turn on image previews for captured files in Settings.
> - Decision cards show what the request needs from you. When newer activity clears that decision, it leaves the active queue. You can still find your earlier review actions in History.

### [v17.1.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.3)
<sub>2026-12-01 · yesterday</sub>

> **Critical fix**
> - **Images are captured again after install, repair and Setup** (#6667, thanks @Afloat16; #6685; reported by @vladasru-alt in #6657). Install and repair ran `bun install --omit=optional`, and that flag also dropped sharp's native platform packages (`@img/sharp-<os>-<cpu>` and libvips). sharp's JavaScript still resolved, so the install check passed, but every image observation was then skipped with `decoder_unavailable`. The server embedder now lives in its own `server-runtime` workspace, and install, repair and the Setup hook install only the `claude-mem-plugin` workspace, so sharp's platform packages are kept and the ~300 MB embedder still stays out for plugin-only users. Install now loads sharp during its critical-module check, so a missing decoder fails visibly. The Setup hook warns and names `npx claude-mem@latest repair` if the decoder can't load. If your images were being skipped, run `npx claude-mem@latest repair` once after updating.
> **New, off by default**
> - **Semantic distance cutoff for search** (#6649, thanks @Afloat16; asked for by @abt16v in #6642). `CLAUDE_MEM_SEARCH_MAX_DISTANCE` drops semantic matches above that distance before fusion, so unrelated nearest neighbours stop reaching per-prompt context. Exact keyword matches are always kept.
> - **Choose which observation types and concepts per-prompt context injects** (#6651, thanks @Afloat16; asked for by @maxmad64bis in #6629). `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_TYPES` and `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_CONCEPTS`. Empty keeps today's output.
> - **Synap preset for the OpenAI-compatible provider** (#6666, thanks @weare-linkrra).
> …

### [v17.1.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.2)
<sub>2026-11-30 · 2d ago</sub>

> **Critical fixes**
> - **macOS: the observer finds your Claude login again** (#6598, thanks @AlkaidSTART). The macOS keychain can hold two "Claude Code-credentials" items, one under your user name and one under `claude-code-user`, and only one of them may carry the live login. claude-mem read a single account, so the observer reported "Not logged in" and capture stopped. It now checks `$USER` first (as Claude Code does), falls back to the other account when the first one has no usable login, and treats `security` exit code 44 as "not found" on every macOS language.
> - **Hooks work right after a `/plugin` update** (#6597, thanks @AlkaidSTART). After updating through `/plugin` and `/reload-plugins`, every hook could fail with `Executable not found in $PATH: "claude-mem"` until Claude Code was restarted, because the launcher self-heal ran only on a fresh start. It now also runs on resume, `/clear` and `/compact`. When the launcher is already in place it does nothing.
> - **A backup restore can no longer lose a write made during the restore** (#6609, thanks @ZedingZhang). On macOS and Linux, a commit from another process between the safety copy and the database swap was lost. The restore now holds an exclusive SQLite lock from the checkpoint until the swap is done.
> - **A restore stops when its checkpoint helper fails unexpectedly** (#6611, thanks @ZedingZhang). An unexpected exit from the checkpoint helper was reported as a successful restore, which could reuse observation IDs. The restore is now refused, the live rows are kept and the staging files are removed. Busy, locked and damaged-database results still follow their existing paths.
> **Fixes**
> …

### [v17.1.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.1)
<sub>2026-11-29 · 3d ago</sub>

> **Critical fixes**
> - **Pro, trial and TeamBrain seat accounts can finish setup on a Cloud Sync pairing** (#6531, thanks @Screddyice). On a computer with no Pro settings yet, setup offers only the Cloud Sync plans. When cmem.ai answered with a Pro account (paid, trial or complimentary) or a TeamBrain seat, the installer refused it with "The account did not return the selected Cloud Sync connection", so the checkout never finished. A complimentary Pro account hit this on every new machine. The installer now accepts that account's Cloud Sync connection and keeps your current memory provider. Hosted memory credentials are still never written or turned on by a Cloud Sync pairing.
> - **On Windows, the Pro checkout link opens whole** (#6536, thanks @DeryFerd). The installer opened links with `cmd /c start`, and `cmd.exe` cuts a URL at `&`, so the checkout page opened without its query string. Links now open through `explorer.exe` as one argument, and only `http:` and `https:` links are opened at all.
> **Fixes**
> - **Authored instructions survive a failed context write** (#6540, thanks @Afloat16). The Aider, MCP and Antigravity installers rewrote instruction files in place, so a full disk mid-write could cut a file down to its first line. The file is now written to a temporary copy and swapped in only when complete. Symbolic links and file permissions are kept.
> - **Advisor and deliverable capture read the whole transcript window** (#6541, thanks @Afloat16). A short read left zero bytes at the end of the window, so later advisor results and confirmed file writes were dropped. The reader now keeps reading until the window is full or the file ends.
> …

### [v17.1.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.0)
<sub>2026-11-29 · 3d ago</sub>

> **My Work, redesigned**
> My Work, Memory and setup now look and work like one app. (#6587, @thedotmack)
> - **One top bar everywhere:** My Work, Focus areas, Requests, Review Stack and My Rules, then Find work (Cmd K or Ctrl K), Memory and "…". On a phone the places sit in a bottom bar. Every page has its own address, so Back works.
> - **Home answers one question first:** how many requests are waiting on you. The first one leads with the thing to do.
> - **Requests** is its own page, with tabs for All, Needs you, Working, Idle and Shipped.
> - **Focus areas** has three tabs: Current, Suggested and Past focus. A big focus area opens into sub focus cards. You can rename or merge them, and move requests between them.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [fix(backup): recover same-device observations after restore (#6654)](https://github.com/thedotmack/claude-mem/commit/09f100c2b428451f40825ee34d482ed892d01634) | ZedingZhang |
| 2026-12-02 | [feat(context): cap injected observations per session (#6699)](https://github.com/thedotmack/claude-mem/commit/d03b63b9af95e171c05ea535cdd153aeb613829c) | Boulea7 |
| 2026-12-02 | [fix(observer): translate the summary tier and validate every mapped m…](https://github.com/thedotmack/claude-mem/commit/cede376b48d5caef78bd9b41c67d2d351638e377) | maxmad64bis |
| 2026-12-02 | [fix(oauth): leave a stored login close to expiry to the CLI (#6697)](https://github.com/thedotmack/claude-mem/commit/9f3caf81a512119e3e3104d2fb2dfcd75643faab) | KhadeerBasha1232 |
| 2026-12-02 | [perf(history-import): bound excerpt grapheme validation (#6713)](https://github.com/thedotmack/claude-mem/commit/f28c4db96e972d23746a7272176d31fe20b1b793) | Afloat16 |
| 2026-12-02 | [fix(search): honor explicit false in by-file lookups (#6702)](https://github.com/thedotmack/claude-mem/commit/8d608c759d57a81c01f61234d81a06c8d8c87b59) | ZedingZhang |
| 2026-12-02 | [fix(setup): let the page end the 98% wait and name the refresh pass (…](https://github.com/thedotmack/claude-mem/commit/96ff479846bb2e26641fcf9596fd9e08d0d30ff1) | Zhong-fan |
| 2026-12-02 | [docs(config): correct drifted defaults in configuration.mdx (#6707)](https://github.com/thedotmack/claude-mem/commit/aaceded2ff669c6cd6b9ffa5b230f28e352f96a7) | DeryFerd |
| 2026-12-02 | [docs(codex): document migration from bundled hooks (#6688)](https://github.com/thedotmack/claude-mem/commit/12de6bac35fc77fd53888fa104d0a3c1889af278) | Puipipi |
| 2026-12-02 | [test(work-view): cover the direct retry of a review with #6645's drop…](https://github.com/thedotmack/claude-mem/commit/a87f884495791bfdb874e2704b2808c36c0e5fbb) | 0xABCD01 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
