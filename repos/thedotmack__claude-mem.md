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
| ⭐ **Stars** | 123.4k |
| 🍴 **Forks** | 10.8k |
| 🐞 **Open issues + PRs** | [108](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.14.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.14.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1098.9 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.14.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.14.1)
<sub>2026-12-18 · today</sub>

> **The new conversation archive works on databases from early claude-mem versions**
> 17.14.0 had a bug for people whose database dates back to an early claude-mem version. Such a database still has an unused table with the same name as the new archive.
> - **The conversation archive now works on those databases** (#7443 by @thedotmack). In 17.14.0 nothing was archived there, and the log repeated `Optional transcript archive write skipped`. Saved memories, summaries and search were not affected.
> - **Cloud Sync can merge two records of the same session on those databases** (#7443). In 17.14.0 that merge failed with `no such column: session_db_id`.
> - The old table is kept, renamed to `legacy_transcript_events`. New installs never had it.
> If you skipped 17.14.0: it fixes memory for OpenRouter users on the default model. This release includes that too. See the [17.14.0 notes](https://github.com/thedotmack/claude-mem/releases/tag/v17.14.0).

### [v17.14.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.14.0)
<sub>2026-12-18 · today</sub>

> > **Use [17.14.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.14.1) instead.** On databases from early claude-mem versions, the new conversation archive saves nothing in 17.14.0 and a Cloud Sync session merge can fail. 17.14.1 fixes both.
> **Memory works again for OpenRouter users on the default model, plus a local conversation archive and 23 more fixes**
> - **Memory works again for OpenRouter users on the default model** (#7441, reported by @NotAFlightRisk in #7440). OpenRouter stopped serving `meta/muse-ember-1.1:free`, the default since 17.4.1, so from about December 16 requests on it failed and nothing was saved. The default is now `nvidia/nemotron-3.5-super-vl:free`, which is also free.
>   - **What to do:** update. A saved copy of the old default is switched the first time claude-mem loads your settings. Can't update yet? Set `CLAUDE_MEM_OPENROUTER_MODEL` to `nvidia/nemotron-3.5-super-vl:free`.
>   - A custom endpoint, a fallback list or any other model you chose is left alone.
> **New**
> …

### [v17.13.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.13.0)
<sub>2026-12-16 · 2d ago</sub>

> **Choose which connected apps go into TeamBrain folders, plus 5 fixes**
> - **TeamBrain: choose which connected apps are part of the folders you share** (#7328 by @Screddyice). Joining a TeamBrain now opens a **TeamBrain sharing** page in the local viewer that lists your folders and the apps (MCP connections) on your account. You pick which of each the team gets. Every app starts left out: in a shared folder, claude-mem saves nothing a left-out app returns, not even to personal memory. The first time a new app is used in a shared folder, you get one line with a link to the page. `teambrain share` asks the same questions in the terminal and takes `--apps <a,b>|none`; `teambrain status` shows the choice and `teambrain leave` clears it. Members who already share see no change until they save the page or choose apps in the terminal.
> **Fixes**
> - **Windows: `npx claude-mem start` and `hook` work when Bun came from npm** (#7352 by @Aashutosh-Mahajan, refs #3604). npm installs Bun as a `bun.cmd` shim, and Node refuses to start a `.cmd` file directly, so every command that launched Bun died with `spawn EINVAL`. Those launches now go through `cmd.exe` for `.cmd` shims. `bun.exe` and macOS/Linux are unchanged.
> - **The search model download logs each file and keeps a verified file whose download never ends** (#7347 by @LuckVd, fixes #7343 reported by @chris-yyau). A file that arrived complete but never signalled its end is kept when it matches its pinned SHA-256, instead of failing on every retry. The worker logs one `Downloading search model file` line per file, so a stuck download shows in the log.
> **Security and safety**
> …

### [v17.12.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.12.0)
<sub>2026-12-16 · 2d ago</sub>

> **Search by meaning starts again, plus 24 community fixes and features**
> - **Search by meaning works on Bun 1.3.x again** (#7348 by @LuckVd, fixes #7342 reported by @chris-yyau). Since v17.5.0 the search runtime shipped a lockfile that only Bun 1.4 can read. On Bun 1.3.x the runtime never installed, and search quietly stayed keyword-only. The lockfile now ships in the format every supported Bun reads. If your Bun is still too old for a future lockfile, the installer now says `Run bun upgrade, then retry` instead of a bare exit code.
> - **The search model download no longer hangs after the last byte** (#7345 by @xixi-box, fixes #7343 reported by @chris-yyau). A download could receive every byte and still never finish, so the embedding host was restarted every 5 minutes and nothing was ever indexed. A download that goes 120 seconds without progress now fails and is retried, instead of hanging.
> **New**
> - **Drex can pick the memories added to each prompt** (#7327 by @chichengmessi). Opt in with `CLAUDE_MEM_SEMANTIC_INJECT_RETRIEVAL=drex`. Drex scores your session summaries, keeps the 5 most likely sessions, and picks from their observations together with search's top 20. Any Drex failure falls back to the normal search result.
> - **The worker feeds page past 10,000 rows** (#7315 by @DeryFerd). The observations, summaries and prompts feeds take a `?cursor=` and return the next cursor, so a paging loop reaches every row.
> …

### [v17.11.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.11.0)
<sub>2026-12-15 · 3d ago</sub>

> **Two fixes for workers that would not start, plus 19 community fixes**
> - **Windows: the worker starts again after an upgrade** (#7277 by @xixi-box, fixes #7276). After a worker stopped, `netstat` could keep listing the dead worker as the owner of port 37777. The launcher then reported the port as still in use, repeated the "Reclaiming a legacy Chroma listener" warnings on every try, and never started a worker. A port held only by a dead process now counts as free.
>   - **Same issue, second path** (#7284 by @LuckVd): the wedged-worker reclaim gets the same rule, and orphaned Chroma process trees are now swept on Windows too.
> - **Codex provider: the default `codex` is found under a minimal PATH** (#7288 by @LuckVd, fixes #7281). On macOS and Linux, a worker started from a GUI app or `launchd` often has a PATH without `~/.local/bin` or `/opt/homebrew/bin`, so launching `codex` failed with `ENOENT` even though it was installed. When PATH has no `codex`, the worker now checks the usual install locations. `doctor` checks the same places.
> **Also in this release**
> - **OpenCode: subagents can skip memory** (#7294 by @maxmad64bis). New opt-in setting `CLAUDE_MEM_SKIP_SUBAGENT_CONTEXT` (off by default) keeps startup memory and recall out of spawned subagent sessions. OpenCode now also honors `CLAUDE_MEM_SKIP_SUBAGENT_OBSERVATIONS`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [feat(context): show the startup timeline and memory instructions in C…](https://github.com/thedotmack/claude-mem/commit/a41e40b37eff15f439c33b12dd3f051595ca21d8) | Boulea7 |
| 2026-12-19 | [fix(logs): redact secrets in the observer reply preview (#7464)](https://github.com/thedotmack/claude-mem/commit/b8430d8264e5fefb16af075099e9c3d59c2a8f22) | DeryFerd |
| 2026-12-19 | [fix(search): match stored paths that mix slashes and backslashes (#7472)](https://github.com/thedotmack/claude-mem/commit/5f98070d39549a2666d18cc93fd4a110bdeeeb58) | kremnyi |
| 2026-12-19 | [fix(timeline): sort day groups by their first timestamp (#7469)](https://github.com/thedotmack/claude-mem/commit/26152c5cf7b3a18ec8587dd4d9de7dfc13b6ffce) | Boulea7 |
| 2026-12-19 | [fix(observer-audit): redact secrets from tool input before logging it…](https://github.com/thedotmack/claude-mem/commit/a2dd533a3030d7edf652c1ff18cc4eade72b4575) | DeryFerd |
| 2026-12-19 | [fix(context): keep context tags inside a memory from ending the manag…](https://github.com/thedotmack/claude-mem/commit/adab3976b1eec8afe2dc944ce15759e1bdbb309e) | DeryFerd |
| 2026-12-19 | [fix(goose): record tool calls that fail (#7462)](https://github.com/thedotmack/claude-mem/commit/6c6d45380a7ae422b2e1a7ed9512d7a53ba42f5d) | ajsai47 |
| 2026-12-19 | [fix(integrations): record Goose through the worker, move CC Switch to…](https://github.com/thedotmack/claude-mem/commit/141b5da9f8d044c38d2b09dc0fe64daa16823a04) | ajsai47 |
| 2026-12-19 | [fix(opencode): stop paying for title requests on My Work refreshes (#…](https://github.com/thedotmack/claude-mem/commit/e9b69ec81530594179d08ecd9c56b95eaab1a658) | nanami7777777 |
| 2026-12-19 | [fix(transcripts): cut archive excerpts and quoted text on code points…](https://github.com/thedotmack/claude-mem/commit/965ba519de7a861c0841a6d62c7e34102d3c92cf) | HEOJUNFO |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
