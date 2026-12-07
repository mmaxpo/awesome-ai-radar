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
| ⭐ **Stars** | 122.1k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [137](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.2.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1012.4 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.2.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5)
<sub>2026-12-07 · today</sub>

> **Cloud Sync trial signup**
> - Start the 30-day, card-free Cloud Sync trial independently of connecting a computer. If the device handoff fails, the installer offers a direct account signup link instead of losing the trial selection (#6869).
> - Keep the independent trial link available during browser setup, with a mobile-sized touch target. Respect telemetry consent when carrying optional setup attribution. Device approval, annual checkout and existing entitlements remain separate.
> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4)
<sub>2026-12-04 · 2d ago</sub>

> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.3)
<sub>2026-12-04 · 2d ago</sub>

> **Critical fix**
> - **My Work keeps updating once your request grouping passes 512 records** (#6753, thanks @ajsai47). `request-groups.json` becomes one shared record per group and per ignored conversation, and all of them were saved in one call that refuses more than 512 updates. Once a grouping grew past that, every review failed with `Shared My Work: too many updates`, nothing was saved, and My Work, focus areas and request titles stopped updating for good, because the grouping only grows. Records are now saved in batches of 512 inside the same transaction, so a refusal in any batch still rolls back everything. The 512 limit, conflict handling and per-record checks are unchanged.
> **Fixes**
> - **`project merge`, `cleanup` and `adopt` reject unknown flags** (#6751, thanks @kevincommits). A typo such as `--dryrun` used to run the real action. Each command now exits 1 with `Unknown argument: <flag>` and its usage line before touching data.
> - **Server runtime honors `CLAUDE_MEM_SKIP_BASH_PATTERNS`** (#6750, thanks @kevincommits). With `CLAUDE_MEM_RUNTIME=server`, a command the pattern should keep out of memory still reached the server. The hook's server branch now applies the same matcher as worker ingest, including per-segment mode.
> - **Dedup keeps observations about opposite conditions apart** (#6747, thanks @Afloat16). With `CLAUDE_MEM_DEDUP_ENABLED=true`, titles such as `retries > 0` and `retries < 0` were merged into one row. Standalone comparison operators are now part of the title's identity.
> …

### [v17.2.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.2)
<sub>2026-12-04 · 3d ago</sub>

> **Fixes**
> - **Refused cloud uploads no longer retry every pending screenshot with its full body** (#6755). When the server refuses an account (HTTP 402, 403, or 409), every pending observation-media upload pauses instead of being retried about once an hour. Images an older worker had already parked as failed are queued again so they can upload later if the account is paid up.
> - **Import** keeps the destination of renamed export projects (#6706).
> - **Uninstall** leaves a pre-set `CLAUDE_CODE_DISABLE_AUTO_MEMORY` in place (#6710, #6714).
> - **Launcher** forwards the complete hook JSON before stdin closes (#6736).
> - **Transcripts** strip a UTF-8 BOM before parsing JSONL records (#6743).
> …

### [v17.2.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1)
<sub>2026-12-03 · 3d ago</sub>

> **Critical fixes**
> - **Observers are no longer revoked by a login close to expiry** (#6697, thanks @KhadeerBasha1232; reported by @ChunkyTortoise in #6650). An observer received the stored Claude login as an environment token, which it cannot refresh. Claude Code refreshes the stored login in its last few minutes and revokes the old token, so an observer spawned shortly before expiry failed with `OAuth token revoked` and its batch was lost. A stored login that expires within 15 minutes is now left to the CLI, which reads and refreshes it itself.
> - **Linux: closing one session no longer kills the shared worker** (#6698, thanks @KhadeerBasha1232; reported by @luidpivetta in #6686). When Claude Code runs in a transient systemd user scope (for example T3 Code), stopping that scope at session end also stopped the worker it had spawned, and every other session lost it. The worker now starts in its own scope through `systemd-run --user --scope --collect`. Windows, macOS, containers, login sessions and cgroup v1 hosts launch exactly as before.
> **New, off by default**
> - **Cap injected observations per session** (#6699, thanks @Boulea7; asked for by @maxmad64bis in #6630). Set `CLAUDE_MEM_SEMANTIC_INJECT_MAX_PER_SESSION` to a positive number so per-prompt context shows at most that many observations from any one session. The default `0` keeps today's output.
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [fix(skills): compare real paths with on-disk casing on Windows (#6808)](https://github.com/thedotmack/claude-mem/commit/52d2a636be83359505e43cd014c58087a6b730c7) | adembilge |
| 2026-12-07 | [fix(supervisor): quote cmd.exe arguments for SDK observer spawns (#6825)](https://github.com/thedotmack/claude-mem/commit/a92193a0cec5041a665fc8d07399191ed4d29a44) | DeryFerd |
| 2026-12-07 | [fix(bug-report): run sqlite3 via execFile, not a shell string (#6826)](https://github.com/thedotmack/claude-mem/commit/0dd3044a6f25692040c0712474022bfa3a6f98fa) | DeryFerd |
| 2026-12-07 | [fix(sync): require wss:// for remote realtime grants (#6823)](https://github.com/thedotmack/claude-mem/commit/43047b64d8622226a5421df027a07b199d8a23f3) | DeryFerd |
| 2026-12-07 | [Install missing plugin dependencies from the SessionStart self-heal (…](https://github.com/thedotmack/claude-mem/commit/cb8c7ff24a2e9ad0f591c9c5ac043ae13c2410c6) | xixi-box |
| 2026-12-07 | [fix(sync): keep a push pending when the epoch changes in flight (#6853)](https://github.com/thedotmack/claude-mem/commit/f0147a794e424f5c48556c17112eec240b13483e) | nanami7777777 |
| 2026-12-07 | [fix(search): rank prompt search by BM25 in relevance order (#6816)](https://github.com/thedotmack/claude-mem/commit/76ba6b5e171257836a6371e40c163663392c373b) | shaojunying |
| 2026-12-07 | [fix(server): drop authMode from the SQLite /v1/info route (#6796)](https://github.com/thedotmack/claude-mem/commit/2e5054adf6c01f8823821590f3722356e773f7d8) | DeryFerd |
| 2026-12-07 | [feat(kiro): add Kiro hook capture integration (#6792)](https://github.com/thedotmack/claude-mem/commit/885ab80fdd265db7c93f12dbb5f063c0401a2ea1) | rochafialvin |
| 2026-12-07 | [fix(skills): quote the backup-setup argument hint (#6804)](https://github.com/thedotmack/claude-mem/commit/e5da000686907daa05d03bcf0e0807c6882090c5) | nanami7777777 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
