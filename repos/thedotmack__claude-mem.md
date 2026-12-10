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
| ⭐ **Stars** | 122.5k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [90](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 68% · JavaScript 28% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.3.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.3) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1023.9 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.3.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.3)
<sub>2026-12-10 · today</sub>

> **Critical fixes**
> - **Long relevance-search prompts no longer freeze the worker** (#7021, thanks @Afloat16; reported by @GitBakko in #7019). After Chroma answered, relevance fusion still ran its SQLite keyword query on the worker's main thread, so a long prompt could stall `/api/health` and every session's hooks. Fusion keyword reads, and the empty-category top-up, now go through the existing read-only context worker, with its queue bound and timeout.
> - **My Work auto-refresh no longer blocks the worker on large databases** (#7012, thanks @LuckVd, and #7050; reported by @godslive in #7003). On a multi-GiB database the "what is due" check and the refresh run itself walked the database on the worker's event loop for minutes, so health checks timed out, hooks reclaimed the worker as wedged and it rebooted into the same read. Both now read in a separate read-only thread with a 20-minute deadline. A Refresh now that lands during a scheduled check no longer starts a second run, and a scheduled refresh cut off by a restart counts as a failed run instead of starting again on every boot.
> - **Scheduled My Work refreshes stop after 3 failed runs in a row** (#6993, thanks @xixi-box; reported by @gianzortea in #6992). Failed background runs used to retry forever, every 10 minutes up to every 4 hours, and could use up a Claude subscription's session limit while you were away. After 3 failures in a row scheduled refresh pauses; a timer, restart or quota reset does not resume it. Pressing Refresh tries once, and a success clears the pause.
> - **The Claude observer gets its instructions as the system prompt** (#7042, thanks @xixi-box; reported by @fizzpopmedia-bvd in #7041). Since 17.3.0, Claude Haiku refused many end-of-session summary batches because the summary request arrived as a user turn next to the observed session's text, which it read as an injected instruction. The observer's framing is now the Claude SDK system prompt, and the observed assistant message is wrapped and marked as data.
> - **Windows Codex copy-mode login stays in sync after a token refresh** (#7051, thanks @LuckVd, and #7046, thanks @xixi-box; reported by @ea2399 in #7044). On Windows without Developer Mode, the observer keeps a copy of `~/.codex/auth.json`. Codex refresh tokens work only once, so whichever side refreshed first left the other with a spent token, and either the observer or your own Codex sessions failed until a new `codex login`. The two files are now reconciled around every turn, newer wins, written atomically, and a refresh is published back before the observer's private home is removed.
> …

### [v17.3.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.2)
<sub>2026-12-09 · yesterday</sub>

> **Critical fixes**
> - **Shared My Work refreshes work again for multi-device Cloud Sync users** (#6953, thanks @xixi-box; reported by @ljishen in #6952). When two synced devices wrote different display copy or build story for the same record, the shared ledger marked it as a conflict that nothing could resolve, and then refused every later refresh that touched it, so `save_goals` failed on every device. Copy and story are machine-written, so these heads now resolve automatically and refreshes go through.
> - **Pi and DSH capture again when the data directory is set in `settings.json`** (#6942, thanks @xinxuxin). With `CLAUDE_MEM_DATA_DIR` set in `~/.claude-mem/settings.json`, the Pi and DSH helper read the local API token from the old directory, so a token-protected worker answered 401 and capture stopped. The helper, the request-progress CLI and the `save_goals` and agent-cost-report scripts now find the data directory the same way the worker does.
> - **A full-history export can no longer overwrite your archive with an empty one** (#6951, thanks @Afloat16). When the running worker was older than the CLI, a full-history export accepted the worker's unsupported-format reply, wrote an empty archive over the existing file and reported success. Every export now checks the reply and stops with "update the worker" before touching the file.
> **Also in this release**
> **Fixes**
> …

### [v17.3.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.1)
<sub>2026-12-08 · 2d ago</sub>

> **Critical fixes**
> - **The observer works behind a TLS-intercepting proxy** (#6928, thanks @nanami7777777; reported in #6927). The observer copied the proxy variables from Claude Code settings but dropped `NODE_EXTRA_CA_CERTS`, so every observer request through a corporate proxy failed certificate verification and nothing was saved. The CA bundle now travels with the other proxy settings (#6934 adds a test that locks this in).
> - **Installs still pinned to an old Sonnet model capture again** (#6936; reported by @DCSdevelop in #6927). `claude-sonnet-4-5` and then `claude-sonnet-4-6` were the shipped observer model before Haiku, and settings load wrote the default to disk, so long-time installs still carry them. The API now rejects both IDs, so every observer call failed with `model_unavailable`. A settings migration moves exactly those two shipped IDs to the `sonnet` alias, which keeps the install on the Sonnet tier. Gateway installs are left alone, as with the earlier Haiku migration.
> **Also in this release**
> **Fixes**
> - Smart search reports file paths from the workspace, so `smart_outline` and `smart_unfold` can open files from a search narrowed by `path` (#6905, @xinxuxin).
> …

### [v17.3.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.0)
<sub>2026-12-08 · 2d ago</sub>

> **Critical fix**
> - **Windows installer sign-in and checkout links open in the browser again** (#6914, thanks @ajsai47). Since 17.1.1 the NPX installer opened links on Windows with `explorer.exe <url>`, which opens a bare URL but silently does nothing for a URL with a query string. Every sign-in (`/login?next=...`) and checkout link has one, so Windows installer sign-ins fell from 48% completed to 14%. Windows now opens links with `rundll32 url.dll,FileProtocolHandler <url>`, which delivers the full URL, query string included. TeamBrain join and sync setup use the same opener. Only `http:` and `https:` URLs are opened, each passed as a single argument with no shell.
> **Also in this release**
> **Features**
> - Settings page organized by task, with plain descriptions, search and presets (#6822); observer token usage and estimated cost in settings (#6821); search all saved memory from the Memory page (#6827) (@ojungo69).
> - Observers can opt into paid Claude subscription usage (#6775, @stanislavromanov).
> …

### [v17.2.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.2.6)
<sub>2026-12-07 · 3d ago</sub>

> **Critical fixes**
> - **Observations are saved again on older databases** (#6837, thanks @nanami7777777; reported in #6836). Databases created before the observation types grew still had a `CHECK` that allowed only six types, so every `security_alert`, `security_note` and `sensitive` observation failed to insert. Migration v79 rebuilds the `observations` table without that constraint, copies every column and recreates its indexes and triggers.
> - **Hooks send the local API token when the data dir is set in settings** (#6846, thanks @nanami7777777; reported in #6845). If `CLAUDE_MEM_DATA_DIR` was set in `~/.claude-mem/settings.json` rather than the environment, hooks looked for the token in the wrong file and every worker request got 401. The token and remote-host opt-in are now read from the worker's own data-dir settings file, once per process.
> - **OpenAI-compatible models that reject `temperature` work** (#6833, thanks @nanami7777777; reported in #6832). Models such as fixed-temperature reasoning models, and Claude models behind LiteLLM, answer 400 to `temperature: 0.3`. claude-mem now recognizes that refusal (including LiteLLM's `does not support parameters: ['temperature']`), resends once without the field, and remembers it per endpoint and model for observations, Work View summaries and agent steps.
> - **SessionStart installs missing plugin dependencies** (#6777, thanks @xixi-box; reported in #6776). When a plugin version folder was missing its dependencies, the SessionStart self-heal now runs the Setup installer, at most once per version folder, guarded by an exclusive marker so a failing or hanging install blocks only one session start and two sessions never install at once.
> - **`backup-setup` skill no longer crashes skill loaders** (#6804, thanks @nanami7777777; reported in #6803). Its unquoted `argument-hint: [setup|restore|status]` was parsed as a YAML array, which crashed clients that expect a string. The hint is now quoted.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(worker): guard the log and Chroma-status reads against foreign pa…](https://github.com/thedotmack/claude-mem/commit/6e6882bfcaa71f8b8bfe4d3397cc9404b39608a6) | DeryFerd |
| 2026-12-10 | [chore: promote 17.3.3 for auto-update](https://github.com/thedotmack/claude-mem/commit/e5af96560e8f0faa0c1504a12b4d49cd2a46621e) | thedotmack |
| 2026-12-10 | [fix(worker): cap the non-streamed success body at a real reply size (…](https://github.com/thedotmack/claude-mem/commit/4053dbeceee2037968f384eff0cc20ba8e8dd520) | DeryFerd |
| 2026-12-10 | [chore(logger): create the logs directory owner-only (#7057)](https://github.com/thedotmack/claude-mem/commit/7645a99d4fe5860a46b0c9f8478c974dda3cf80f) | DeryFerd |
| 2026-12-10 | [fix(worker): guard the settings and event-stream reads against foreig…](https://github.com/thedotmack/claude-mem/commit/e69dd2ed26ea95d05746c803b9cb74322b8c1cef) | DeryFerd |
| 2026-12-10 | [docs: update CHANGELOG.md for v17.3.3](https://github.com/thedotmack/claude-mem/commit/911a3756e898a22b6980be28abbf420b275fea9c) | thedotmack |
| 2026-12-10 | [chore: bump version to 17.3.3](https://github.com/thedotmack/claude-mem/commit/20514b891ddac6cc48ef632141b4caa726a49801) | thedotmack |
| 2026-12-10 | [fix(codex): publish a copy-mode auth refresh before the private home …](https://github.com/thedotmack/claude-mem/commit/45644f9c2658cd114e46cde3c796d3f28123f23c) | xixi-box |
| 2026-12-10 | [feat(agrasandhany): export selected memories to an agrasandhany vault…](https://github.com/thedotmack/claude-mem/commit/6c63da8e4b24742dac202aecb1035ad5b03e6642) | LuckVd |
| 2026-12-10 | [fix: preserve custom worker ports and bound Codex install verificatio…](https://github.com/thedotmack/claude-mem/commit/236ac59c4f0b28f9eafaaa0041a6d53a6274eec1) | ajsai47 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
