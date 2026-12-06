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
| ⭐ **Stars** | 122.0k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [125](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 66% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.2.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1013.4 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.2.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4)
<sub>2026-12-04 · yesterday</sub>

> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.3)
<sub>2026-12-04 · yesterday</sub>

> **Critical fix**
> - **My Work keeps updating once your request grouping passes 512 records** (#6753, thanks @ajsai47). `request-groups.json` becomes one shared record per group and per ignored conversation, and all of them were saved in one call that refuses more than 512 updates. Once a grouping grew past that, every review failed with `Shared My Work: too many updates`, nothing was saved, and My Work, focus areas and request titles stopped updating for good, because the grouping only grows. Records are now saved in batches of 512 inside the same transaction, so a refusal in any batch still rolls back everything. The 512 limit, conflict handling and per-record checks are unchanged.
> **Fixes**
> - **`project merge`, `cleanup` and `adopt` reject unknown flags** (#6751, thanks @kevincommits). A typo such as `--dryrun` used to run the real action. Each command now exits 1 with `Unknown argument: <flag>` and its usage line before touching data.
> - **Server runtime honors `CLAUDE_MEM_SKIP_BASH_PATTERNS`** (#6750, thanks @kevincommits). With `CLAUDE_MEM_RUNTIME=server`, a command the pattern should keep out of memory still reached the server. The hook's server branch now applies the same matcher as worker ingest, including per-segment mode.
> - **Dedup keeps observations about opposite conditions apart** (#6747, thanks @Afloat16). With `CLAUDE_MEM_DEDUP_ENABLED=true`, titles such as `retries > 0` and `retries < 0` were merged into one row. Standalone comparison operators are now part of the title's identity.
> …

### [v17.2.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.2)
<sub>2026-12-04 · 2d ago</sub>

> **Fixes**
> - **Refused cloud uploads no longer retry every pending screenshot with its full body** (#6755). When the server refuses an account (HTTP 402, 403, or 409), every pending observation-media upload pauses instead of being retried about once an hour. Images an older worker had already parked as failed are queued again so they can upload later if the account is paid up.
> - **Import** keeps the destination of renamed export projects (#6706).
> - **Uninstall** leaves a pre-set `CLAUDE_CODE_DISABLE_AUTO_MEMORY` in place (#6710, #6714).
> - **Launcher** forwards the complete hook JSON before stdin closes (#6736).
> - **Transcripts** strip a UTF-8 BOM before parsing JSONL records (#6743).
> …

### [v17.2.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.1)
<sub>2026-12-03 · 2d ago</sub>

> **Critical fixes**
> - **Observers are no longer revoked by a login close to expiry** (#6697, thanks @KhadeerBasha1232; reported by @ChunkyTortoise in #6650). An observer received the stored Claude login as an environment token, which it cannot refresh. Claude Code refreshes the stored login in its last few minutes and revokes the old token, so an observer spawned shortly before expiry failed with `OAuth token revoked` and its batch was lost. A stored login that expires within 15 minutes is now left to the CLI, which reads and refreshes it itself.
> - **Linux: closing one session no longer kills the shared worker** (#6698, thanks @KhadeerBasha1232; reported by @luidpivetta in #6686). When Claude Code runs in a transient systemd user scope (for example T3 Code), stopping that scope at session end also stopped the worker it had spawned, and every other session lost it. The worker now starts in its own scope through `systemd-run --user --scope --collect`. Windows, macOS, containers, login sessions and cgroup v1 hosts launch exactly as before.
> **New, off by default**
> - **Cap injected observations per session** (#6699, thanks @Boulea7; asked for by @maxmad64bis in #6630). Set `CLAUDE_MEM_SEMANTIC_INJECT_MAX_PER_SESSION` to a positive number so per-prompt context shows at most that many observations from any one session. The default `0` keeps today's output.
> **Fixes**
> …

### [v17.2.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.0)
<sub>2026-12-02 · 4d ago</sub>

> **Automatic Review Stack**
> - Open Review Stack in My Work to swipe through files your agent made, published deliverables and requests waiting for your decision. Claude-Mem adds cards from the work it has already recorded.
> - Open a captured file on the worker that saved it or follow a published link from either viewer. Codex sessions can contribute confirmed files. Agents connected to a remote worker send file cards with the filename and version while keeping the local file and its path on the source machine.
> - With Work View sharing enabled, review cards and your Seen, Saved and follow-up actions are available across devices. You can turn on image previews for captured files in Settings.
> - Decision cards show what the request needs from you. When newer activity clears that decision, it leaves the active queue. You can still find your earlier review actions in History.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [chore: promote 17.2.4 for auto-update](https://github.com/thedotmack/claude-mem/commit/b1887292f0eb8026d74f7c23f32c1ca879291e70) | thedotmack |
| 2026-12-04 | [Restore pre-November 29 onboarding (17.2.4) (#6771)](https://github.com/thedotmack/claude-mem/commit/3717fbc32edd8ec0a3bc54f39ece6de21b0190a5) | thedotmack |
| 2026-12-04 | [fix(work-view): stop a saved language guess from confirming itself, w…](https://github.com/thedotmack/claude-mem/commit/c052b3a5459d2dc7773b3d736d1a851844b4d325) | ajsai47 |
| 2026-12-04 | [fix(npx-cli): verify Bun/uv runtime downloads against vendor SHA-256 …](https://github.com/thedotmack/claude-mem/commit/b53b132d57f3966dd4f232c0eec7108c9fd31de2) | zichen0116 |
| 2026-12-04 | [feat(ui): readable warm and neutral palettes, font and text size choi…](https://github.com/thedotmack/claude-mem/commit/fc9b3ae490cf3efa506322f0c4b64a7ed2de6396) | xixi-box |
| 2026-12-04 | [chore: promote 17.2.3 for auto-update](https://github.com/thedotmack/claude-mem/commit/afbea68dd1f2bff13be2cd2efa9b35f5bbc21a50) | thedotmack |
| 2026-12-04 | [feat(atomcode): add AtomCode hooks + MCP integration (#6749)](https://github.com/thedotmack/claude-mem/commit/62fa760a6b2428748807f6b554c786efd346c39d) | TheoCui-Saulcy |
| 2026-12-04 | [Cache the Windows Bun path across hook processes (#6763)](https://github.com/thedotmack/claude-mem/commit/4ef222b58717ceb494377f3eddd51e3b4ceca075) | xixi-box |
| 2026-12-04 | [fix(work-view): size review questions to fit and fill reviewBasis fro…](https://github.com/thedotmack/claude-mem/commit/db3c67464a0b5012450dbd545c3fdadf2c5b81df) | xixi-box |
| 2026-12-04 | [docs(troubleshooting): Windows antivirus sandbox holding claude-mem.e…](https://github.com/thedotmack/claude-mem/commit/c5f60cf3b45e778c62c955e748bd61653c82bc6a) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
