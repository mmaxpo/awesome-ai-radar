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
| ⭐ **Stars** | 122.2k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [112](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 28% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.3.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1021.8 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.3.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.0)
<sub>2026-12-08 · today</sub>

> **Critical fix**
> - **Windows installer sign-in and checkout links open in the browser again** (#6914, thanks @ajsai47). Since 17.1.1 the NPX installer opened links on Windows with `explorer.exe <url>`, which opens a bare URL but silently does nothing for a URL with a query string. Every sign-in (`/login?next=...`) and checkout link has one, so Windows installer sign-ins fell from 48% completed to 14%. Windows now opens links with `rundll32 url.dll,FileProtocolHandler <url>`, which delivers the full URL, query string included. TeamBrain join and sync setup use the same opener. Only `http:` and `https:` URLs are opened, each passed as a single argument with no shell.
> **Also in this release**
> **Features**
> - Settings page organized by task, with plain descriptions, search and presets (#6822); observer token usage and estimated cost in settings (#6821); search all saved memory from the Memory page (#6827) (@ojungo69).
> - Observers can opt into paid Claude subscription usage (#6775, @stanislavromanov).
> …

### [v17.2.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.6)
<sub>2026-12-07 · today</sub>

> **Critical fixes**
> - **Observations are saved again on older databases** (#6837, thanks @nanami7777777; reported in #6836). Databases created before the observation types grew still had a `CHECK` that allowed only six types, so every `security_alert`, `security_note` and `sensitive` observation failed to insert. Migration v79 rebuilds the `observations` table without that constraint, copies every column and recreates its indexes and triggers.
> - **Hooks send the local API token when the data dir is set in settings** (#6846, thanks @nanami7777777; reported in #6845). If `CLAUDE_MEM_DATA_DIR` was set in `~/.claude-mem/settings.json` rather than the environment, hooks looked for the token in the wrong file and every worker request got 401. The token and remote-host opt-in are now read from the worker's own data-dir settings file, once per process.
> - **OpenAI-compatible models that reject `temperature` work** (#6833, thanks @nanami7777777; reported in #6832). Models such as fixed-temperature reasoning models, and Claude models behind LiteLLM, answer 400 to `temperature: 0.3`. claude-mem now recognizes that refusal (including LiteLLM's `does not support parameters: ['temperature']`), resends once without the field, and remembers it per endpoint and model for observations, Work View summaries and agent steps.
> - **SessionStart installs missing plugin dependencies** (#6777, thanks @xixi-box; reported in #6776). When a plugin version folder was missing its dependencies, the SessionStart self-heal now runs the Setup installer, at most once per version folder, guarded by an exclusive marker so a failing or hanging install blocks only one session start and two sessions never install at once.
> - **`backup-setup` skill no longer crashes skill loaders** (#6804, thanks @nanami7777777; reported in #6803). Its unquoted `argument-hint: [setup|restore|status]` was parsed as a YAML array, which crashed clients that expect a string. The hint is now quoted.
> …

### [v17.2.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5)
<sub>2026-12-07 · yesterday</sub>

> **Cloud Sync trial signup**
> - Start the 30-day, card-free Cloud Sync trial independently of connecting a computer. If the device handoff fails, the installer offers a direct account signup link instead of losing the trial selection (#6869).
> - Keep the independent trial link available during browser setup, with a mobile-sized touch target. Respect telemetry consent when carrying optional setup attribution. Device approval, annual checkout and existing entitlements remain separate.
> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4)
<sub>2026-12-04 · 3d ago</sub>

> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.3)
<sub>2026-12-04 · 3d ago</sub>

> **Critical fix**
> - **My Work keeps updating once your request grouping passes 512 records** (#6753, thanks @ajsai47). `request-groups.json` becomes one shared record per group and per ignored conversation, and all of them were saved in one call that refuses more than 512 updates. Once a grouping grew past that, every review failed with `Shared My Work: too many updates`, nothing was saved, and My Work, focus areas and request titles stopped updating for good, because the grouping only grows. Records are now saved in batches of 512 inside the same transaction, so a refusal in any batch still rolls back everything. The 512 limit, conflict handling and per-record checks are unchanged.
> **Fixes**
> - **`project merge`, `cleanup` and `adopt` reject unknown flags** (#6751, thanks @kevincommits). A typo such as `--dryrun` used to run the real action. Each command now exits 1 with `Unknown argument: <flag>` and its usage line before touching data.
> - **Server runtime honors `CLAUDE_MEM_SKIP_BASH_PATTERNS`** (#6750, thanks @kevincommits). With `CLAUDE_MEM_RUNTIME=server`, a command the pattern should keep out of memory still reached the server. The hook's server branch now applies the same matcher as worker ingest, including per-segment mode.
> - **Dedup keeps observations about opposite conditions apart** (#6747, thanks @Afloat16). With `CLAUDE_MEM_DEDUP_ENABLED=true`, titles such as `retries > 0` and `retries < 0` were merged into one row. Standalone comparison operators are now part of the title's identity.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [chore: promote 17.3.0 for auto-update](https://github.com/thedotmack/claude-mem/commit/2169963d0d5ce7064ba278e8ead8aaf89b8d4b27) | thedotmack |
| 2026-12-08 | [docs: update CHANGELOG.md for v17.3.0](https://github.com/thedotmack/claude-mem/commit/70b90b8d6613ddef6e6f524a1424abd6a17745a9) | thedotmack |
| 2026-12-08 | [chore: bump version to 17.3.0](https://github.com/thedotmack/claude-mem/commit/b6c2e7692b8047c7b4f4d5749c5cc7ee20a6a7a1) | thedotmack |
| 2026-12-08 | [docs(skills): silo onboarding in the community sweep, plus fixes from…](https://github.com/thedotmack/claude-mem/commit/9527efeb23901b0ebcb202f48ca078425a5f9ea8) | thedotmack |
| 2026-12-08 | [fix(npx-cli): open Windows sign-in links with url.dll, not explorer.e…](https://github.com/thedotmack/claude-mem/commit/d107559ea07ed7c8e51d2e0c1176fb252f4d6754) | ajsai47 |
| 2026-12-07 | [feat(search): expose privacy-safe tool error qualification (#6897)](https://github.com/thedotmack/claude-mem/commit/8b956e036d86bb39b2febfb4bfe8d7381f10376b) | maxmad64bis |
| 2026-12-07 | [fix(openrouter): unify temperature retry, think strip, and batching t…](https://github.com/thedotmack/claude-mem/commit/7da7e3828c8b70c7b58451e44df11e7b929139ee) | maxmad64bis |
| 2026-12-07 | [feat(openai-compat): add named endpoint profiles (#6896)](https://github.com/thedotmack/claude-mem/commit/8b8cc79aa56402f4c163bd3c72fb610443849acb) | maxmad64bis |
| 2026-12-07 | [fix(search): preserve chronological text order across files (#6891)](https://github.com/thedotmack/claude-mem/commit/815fe79cceb6ce9694a0306d1bd228f8921c6c84) | xinxuxin |
| 2026-12-07 | [feat(worker): drain live observer work before restart and record loss…](https://github.com/thedotmack/claude-mem/commit/5a25545abb4e2eef6d41c852c6d6e39bffae9c41) | maxmad64bis |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
