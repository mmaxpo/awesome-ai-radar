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
| ⭐ **Stars** | 122.3k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [79](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 28% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.3.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.1) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1020.5 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.3.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.1)
<sub>2026-12-08 · yesterday</sub>

> **Critical fixes**
> - **The observer works behind a TLS-intercepting proxy** (#6928, thanks @nanami7777777; reported in #6927). The observer copied the proxy variables from Claude Code settings but dropped `NODE_EXTRA_CA_CERTS`, so every observer request through a corporate proxy failed certificate verification and nothing was saved. The CA bundle now travels with the other proxy settings (#6934 adds a test that locks this in).
> - **Installs still pinned to an old Sonnet model capture again** (#6936; reported by @DCSdevelop in #6927). `claude-sonnet-4-5` and then `claude-sonnet-4-6` were the shipped observer model before Haiku, and settings load wrote the default to disk, so long-time installs still carry them. The API now rejects both IDs, so every observer call failed with `model_unavailable`. A settings migration moves exactly those two shipped IDs to the `sonnet` alias, which keeps the install on the Sonnet tier. Gateway installs are left alone, as with the earlier Haiku migration.
> **Also in this release**
> **Fixes**
> - Smart search reports file paths from the workspace, so `smart_outline` and `smart_unfold` can open files from a search narrowed by `path` (#6905, @xinxuxin).
> …

### [v17.3.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.0)
<sub>2026-12-08 · yesterday</sub>

> **Critical fix**
> - **Windows installer sign-in and checkout links open in the browser again** (#6914, thanks @ajsai47). Since 17.1.1 the NPX installer opened links on Windows with `explorer.exe <url>`, which opens a bare URL but silently does nothing for a URL with a query string. Every sign-in (`/login?next=...`) and checkout link has one, so Windows installer sign-ins fell from 48% completed to 14%. Windows now opens links with `rundll32 url.dll,FileProtocolHandler <url>`, which delivers the full URL, query string included. TeamBrain join and sync setup use the same opener. Only `http:` and `https:` URLs are opened, each passed as a single argument with no shell.
> **Also in this release**
> **Features**
> - Settings page organized by task, with plain descriptions, search and presets (#6822); observer token usage and estimated cost in settings (#6821); search all saved memory from the Memory page (#6827) (@ojungo69).
> - Observers can opt into paid Claude subscription usage (#6775, @stanislavromanov).
> …

### [v17.2.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.6)
<sub>2026-12-07 · yesterday</sub>

> **Critical fixes**
> - **Observations are saved again on older databases** (#6837, thanks @nanami7777777; reported in #6836). Databases created before the observation types grew still had a `CHECK` that allowed only six types, so every `security_alert`, `security_note` and `sensitive` observation failed to insert. Migration v79 rebuilds the `observations` table without that constraint, copies every column and recreates its indexes and triggers.
> - **Hooks send the local API token when the data dir is set in settings** (#6846, thanks @nanami7777777; reported in #6845). If `CLAUDE_MEM_DATA_DIR` was set in `~/.claude-mem/settings.json` rather than the environment, hooks looked for the token in the wrong file and every worker request got 401. The token and remote-host opt-in are now read from the worker's own data-dir settings file, once per process.
> - **OpenAI-compatible models that reject `temperature` work** (#6833, thanks @nanami7777777; reported in #6832). Models such as fixed-temperature reasoning models, and Claude models behind LiteLLM, answer 400 to `temperature: 0.3`. claude-mem now recognizes that refusal (including LiteLLM's `does not support parameters: ['temperature']`), resends once without the field, and remembers it per endpoint and model for observations, Work View summaries and agent steps.
> - **SessionStart installs missing plugin dependencies** (#6777, thanks @xixi-box; reported in #6776). When a plugin version folder was missing its dependencies, the SessionStart self-heal now runs the Setup installer, at most once per version folder, guarded by an exclusive marker so a failing or hanging install blocks only one session start and two sessions never install at once.
> - **`backup-setup` skill no longer crashes skill loaders** (#6804, thanks @nanami7777777; reported in #6803). Its unquoted `argument-hint: [setup|restore|status]` was parsed as a YAML array, which crashed clients that expect a string. The hint is now quoted.
> …

### [v17.2.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.5)
<sub>2026-12-07 · 2d ago</sub>

> **Cloud Sync trial signup**
> - Start the 30-day, card-free Cloud Sync trial independently of connecting a computer. If the device handoff fails, the installer offers a direct account signup link instead of losing the trial selection (#6869).
> - Keep the independent trial link available during browser setup, with a mobile-sized touch target. Respect telemetry consent when carrying optional setup attribution. Device approval, annual checkout and existing entitlements remain separate.
> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

### [v17.2.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.4)
<sub>2026-12-04 · 4d ago</sub>

> **Onboarding**
> - Restore the pre-November 29 onboarding screens and Cloud Sync checkout presentation, while keeping the new My Work viewer, existing card-free trial terms, and later setup recovery fixes.
> - Preserve browser URL validation and the Windows shell-injection fix.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [fix(db): preserve observation IDs across the v79 rebuild (#6975)](https://github.com/thedotmack/claude-mem/commit/706bd621b3f73e59da15c1a286dca61551863d74) | xinxuxin |
| 2026-12-09 | [fix(notices): agents carry out the restart a claude-mem notice asks f…](https://github.com/thedotmack/claude-mem/commit/49c30bd953bff7ee9f6e450ecc5efa2e7c0ac16c) | thedotmack |
| 2026-12-09 | [fix(search): keep relevance pages stable across candidate windows (#6…](https://github.com/thedotmack/claude-mem/commit/82d1de6ba5c4d51dca9413f8d5cbcd730a61923a) | Afloat16 |
| 2026-12-09 | [fix(hooks): report discarded legacy observer spool entries above DEBU…](https://github.com/thedotmack/claude-mem/commit/93a1f088550404b9b77738ff93c078fb4a7998b4) | lumpen-mya |
| 2026-12-09 | [fix(tags): name the protocol payload cap in the units it counts (#6964)](https://github.com/thedotmack/claude-mem/commit/b9815de11596abf1673f7f5bd1f1b8d1d20bb8d3) | shuhuNB515 |
| 2026-12-09 | [fix(codex): keep the rest of a config.toml line when rewriting its va…](https://github.com/thedotmack/claude-mem/commit/f8bc45f974b5cc84900a48aae6eaafc1ff3b2957) | shuhuNB515 |
| 2026-12-09 | [docs: align hook development guide with shared CLI (#6967)](https://github.com/thedotmack/claude-mem/commit/40e3fd5a7f9180228be7c481f9732d824e5d456e) | wzxsdf |
| 2026-12-09 | [perf(media): reuse matching image variant encodes (#6944)](https://github.com/thedotmack/claude-mem/commit/15d1e092041cea8bbcff3fcef82d46b1fdb7eb7c) | Afloat16 |
| 2026-12-09 | [ci: run the postinstall allowlist guard in every artifact build workf…](https://github.com/thedotmack/claude-mem/commit/5d38cb432dc4b8855467cd5d209cf2224bd278b3) | DeryFerd |
| 2026-12-09 | [fix(work-view): auto-resolve concurrent copy and story heads in Share…](https://github.com/thedotmack/claude-mem/commit/a4a5d8a65eeed2002957a26e2b6d284e40a140aa) | xixi-box |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
