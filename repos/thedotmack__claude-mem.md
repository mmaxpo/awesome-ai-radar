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
| ⭐ **Stars** | 121.7k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [91](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 66% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.2.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.2) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1014.8 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.2.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.2)
<sub>2026-12-04 · today</sub>

> **Fixes**
> - **Refused cloud uploads no longer retry every pending screenshot with its full body** (#6755). When the server refuses an account (HTTP 402, 403, or 409), every pending observation-media upload pauses instead of being retried about once an hour. Images an older worker had already parked as failed are queued again so they can upload later if the account is paid up.
> - **Import** keeps the destination of renamed export projects (#6706).
> - **Uninstall** leaves a pre-set `CLAUDE_CODE_DISABLE_AUTO_MEMORY` in place (#6710, #6714).
> - **Launcher** forwards the complete hook JSON before stdin closes (#6736).
> - **Transcripts** strip a UTF-8 BOM before parsing JSONL records (#6743).
> …

### [v17.2.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1)
<sub>2026-12-03 · today</sub>

> **Critical fixes**
> - **Observers are no longer revoked by a login close to expiry** (#6697, thanks @KhadeerBasha1232; reported by @ChunkyTortoise in #6650). An observer received the stored Claude login as an environment token, which it cannot refresh. Claude Code refreshes the stored login in its last few minutes and revokes the old token, so an observer spawned shortly before expiry failed with `OAuth token revoked` and its batch was lost. A stored login that expires within 15 minutes is now left to the CLI, which reads and refreshes it itself.
> - **Linux: closing one session no longer kills the shared worker** (#6698, thanks @KhadeerBasha1232; reported by @luidpivetta in #6686). When Claude Code runs in a transient systemd user scope (for example T3 Code), stopping that scope at session end also stopped the worker it had spawned, and every other session lost it. The worker now starts in its own scope through `systemd-run --user --scope --collect`. Windows, macOS, containers, login sessions and cgroup v1 hosts launch exactly as before.
> **New, off by default**
> - **Cap injected observations per session** (#6699, thanks @Boulea7; asked for by @maxmad64bis in #6630). Set `CLAUDE_MEM_SEMANTIC_INJECT_MAX_PER_SESSION` to a positive number so per-prompt context shows at most that many observations from any one session. The default `0` keeps today's output.
> **Fixes**
> …

### [v17.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.0)
<sub>2026-12-02 · 2d ago</sub>

> **Automatic Review Stack**
> - Open Review Stack in My Work to swipe through files your agent made, published deliverables and requests waiting for your decision. Claude-Mem adds cards from the work it has already recorded.
> - Open a captured file on the worker that saved it or follow a published link from either viewer. Codex sessions can contribute confirmed files. Agents connected to a remote worker send file cards with the filename and version while keeping the local file and its path on the source machine.
> - With Work View sharing enabled, review cards and your Seen, Saved and follow-up actions are available across devices. You can turn on image previews for captured files in Settings.
> - Decision cards show what the request needs from you. When newer activity clears that decision, it leaves the active queue. You can still find your earlier review actions in History.

### [v17.1.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.3)
<sub>2026-12-01 · 2d ago</sub>

> **Critical fix**
> - **Images are captured again after install, repair and Setup** (#6667, thanks @Afloat16; #6685; reported by @vladasru-alt in #6657). Install and repair ran `bun install --omit=optional`, and that flag also dropped sharp's native platform packages (`@img/sharp-<os>-<cpu>` and libvips). sharp's JavaScript still resolved, so the install check passed, but every image observation was then skipped with `decoder_unavailable`. The server embedder now lives in its own `server-runtime` workspace, and install, repair and the Setup hook install only the `claude-mem-plugin` workspace, so sharp's platform packages are kept and the ~300 MB embedder still stays out for plugin-only users. Install now loads sharp during its critical-module check, so a missing decoder fails visibly. The Setup hook warns and names `npx claude-mem@latest repair` if the decoder can't load. If your images were being skipped, run `npx claude-mem@latest repair` once after updating.
> **New, off by default**
> - **Semantic distance cutoff for search** (#6649, thanks @Afloat16; asked for by @abt16v in #6642). `CLAUDE_MEM_SEARCH_MAX_DISTANCE` drops semantic matches above that distance before fusion, so unrelated nearest neighbours stop reaching per-prompt context. Exact keyword matches are always kept.
> - **Choose which observation types and concepts per-prompt context injects** (#6651, thanks @Afloat16; asked for by @maxmad64bis in #6629). `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_TYPES` and `CLAUDE_MEM_SEMANTIC_INJECT_OBSERVATION_CONCEPTS`. Empty keeps today's output.
> - **Synap preset for the OpenAI-compatible provider** (#6666, thanks @weare-linkrra).
> …

### [v17.1.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.1.2)
<sub>2026-11-30 · 3d ago</sub>

> **Critical fixes**
> - **macOS: the observer finds your Claude login again** (#6598, thanks @AlkaidSTART). The macOS keychain can hold two "Claude Code-credentials" items, one under your user name and one under `claude-code-user`, and only one of them may carry the live login. claude-mem read a single account, so the observer reported "Not logged in" and capture stopped. It now checks `$USER` first (as Claude Code does), falls back to the other account when the first one has no usable login, and treats `security` exit code 44 as "not found" on every macOS language.
> - **Hooks work right after a `/plugin` update** (#6597, thanks @AlkaidSTART). After updating through `/plugin` and `/reload-plugins`, every hook could fail with `Executable not found in $PATH: "claude-mem"` until Claude Code was restarted, because the launcher self-heal ran only on a fresh start. It now also runs on resume, `/clear` and `/compact`. When the launcher is already in place it does nothing.
> - **A backup restore can no longer lose a write made during the restore** (#6609, thanks @ZedingZhang). On macOS and Linux, a commit from another process between the safety copy and the database swap was lost. The restore now holds an exclusive SQLite lock from the checkpoint until the swap is done.
> - **A restore stops when its checkpoint helper fails unexpectedly** (#6611, thanks @ZedingZhang). An unexpected exit from the checkpoint helper was reported as a successful restore, which could reuse observation IDs. The restore is now refused, the live rows are kept and the staging files are removed. Busy, locked and damaged-database results still follow their existing paths.
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [chore: promote 17.2.2 for auto-update](https://github.com/thedotmack/claude-mem/commit/1b4532d11b65b351926c961118ac7188641bcc7b) | thedotmack |
| 2026-12-04 | [docs: update CHANGELOG.md for v17.2.2](https://github.com/thedotmack/claude-mem/commit/11cd5695cb71b77275ae9066cb7af6c03af047d5) | thedotmack |
| 2026-12-04 | [chore: bump version to 17.2.2](https://github.com/thedotmack/claude-mem/commit/0f31e4d29772958e7886bfaaf5546d0f0720fa3a) | thedotmack |
| 2026-12-04 | [fix(media): pause every pending upload when the account is refused (#…](https://github.com/thedotmack/claude-mem/commit/7e66d1c783bbedafa891cd1d6dbb0a6168deb5b8) | thedotmack |
| 2026-12-03 | [fix(import): retain the destination of renamed export projects (#6706)](https://github.com/thedotmack/claude-mem/commit/97d9a9e87b644bb083bdab4ba623cb0c91d9b9f0) | ZedingZhang |
| 2026-12-03 | [fix(npx-cli): keep a pre-set CLAUDE_CODE_DISABLE_AUTO_MEMORY when uni…](https://github.com/thedotmack/claude-mem/commit/20e039d57aa025e09b5aaf49056a4cd583726b45) | vinirib |
| 2026-12-03 | [chore: promote 17.2.1 for auto-update](https://github.com/thedotmack/claude-mem/commit/e3f9205c603ea7113811b92298a452439c9a7b31) | thedotmack |
| 2026-12-03 | [fix(launcher): forward complete hook JSON before stdin closes (#6736)](https://github.com/thedotmack/claude-mem/commit/dbf01afae102e9eee8b54bc88d6a511eebcc9b19) | Aashutosh-Mahajan |
| 2026-12-03 | [fix(transcripts): strip a UTF-8 BOM before parsing JSONL records (#6743)](https://github.com/thedotmack/claude-mem/commit/d9d4f384925cce89c80a2c4113fee9b4be54ec50) | DeryFerd |
| 2026-12-03 | [fix(backup): include committed WAL rows in the CWD remap snapshot (#6…](https://github.com/thedotmack/claude-mem/commit/99b6ebc6caad9431be0b7ced8572a2c0cabe4287) | ZedingZhang |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
