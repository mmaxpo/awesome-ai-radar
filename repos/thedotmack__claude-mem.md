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
| ⭐ **Stars** | 123.2k |
| 🍴 **Forks** | 10.8k |
| 🐞 **Open issues + PRs** | [100](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.13.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.13.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1093.0 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.13.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.13.0)
<sub>2026-12-16 · today</sub>

> **Choose which connected apps go into TeamBrain folders, plus 5 fixes**
> - **TeamBrain: choose which connected apps are part of the folders you share** (#7328 by @Screddyice). Joining a TeamBrain now opens a **TeamBrain sharing** page in the local viewer that lists your folders and the apps (MCP connections) on your account. You pick which of each the team gets. Every app starts left out: in a shared folder, claude-mem saves nothing a left-out app returns, not even to personal memory. The first time a new app is used in a shared folder, you get one line with a link to the page. `teambrain share` asks the same questions in the terminal and takes `--apps <a,b>|none`; `teambrain status` shows the choice and `teambrain leave` clears it. Members who already share see no change until they save the page or choose apps in the terminal.
> **Fixes**
> - **Windows: `npx claude-mem start` and `hook` work when Bun came from npm** (#7352 by @Aashutosh-Mahajan, refs #3604). npm installs Bun as a `bun.cmd` shim, and Node refuses to start a `.cmd` file directly, so every command that launched Bun died with `spawn EINVAL`. Those launches now go through `cmd.exe` for `.cmd` shims. `bun.exe` and macOS/Linux are unchanged.
> - **The search model download logs each file and keeps a verified file whose download never ends** (#7347 by @LuckVd, fixes #7343 reported by @chris-yyau). A file that arrived complete but never signalled its end is kept when it matches its pinned SHA-256, instead of failing on every retry. The worker logs one `Downloading search model file` line per file, so a stuck download shows in the log.
> **Security and safety**
> …

### [v17.12.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.12.0)
<sub>2026-12-16 · today</sub>

> **Search by meaning starts again, plus 24 community fixes and features**
> - **Search by meaning works on Bun 1.3.x again** (#7348 by @LuckVd, fixes #7342 reported by @chris-yyau). Since v17.5.0 the search runtime shipped a lockfile that only Bun 1.4 can read. On Bun 1.3.x the runtime never installed, and search quietly stayed keyword-only. The lockfile now ships in the format every supported Bun reads. If your Bun is still too old for a future lockfile, the installer now says `Run bun upgrade, then retry` instead of a bare exit code.
> - **The search model download no longer hangs after the last byte** (#7345 by @xixi-box, fixes #7343 reported by @chris-yyau). A download could receive every byte and still never finish, so the embedding host was restarted every 5 minutes and nothing was ever indexed. A download that goes 120 seconds without progress now fails and is retried, instead of hanging.
> **New**
> - **Drex can pick the memories added to each prompt** (#7327 by @chichengmessi). Opt in with `CLAUDE_MEM_SEMANTIC_INJECT_RETRIEVAL=drex`. Drex scores your session summaries, keeps the 5 most likely sessions, and picks from their observations together with search's top 20. Any Drex failure falls back to the normal search result.
> - **The worker feeds page past 10,000 rows** (#7315 by @DeryFerd). The observations, summaries and prompts feeds take a `?cursor=` and return the next cursor, so a paging loop reaches every row.
> …

### [v17.11.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.11.0)
<sub>2026-12-15 · yesterday</sub>

> **Two fixes for workers that would not start, plus 19 community fixes**
> - **Windows: the worker starts again after an upgrade** (#7277 by @xixi-box, fixes #7276). After a worker stopped, `netstat` could keep listing the dead worker as the owner of port 37777. The launcher then reported the port as still in use, repeated the "Reclaiming a legacy Chroma listener" warnings on every try, and never started a worker. A port held only by a dead process now counts as free.
>   - **Same issue, second path** (#7284 by @LuckVd): the wedged-worker reclaim gets the same rule, and orphaned Chroma process trees are now swept on Windows too.
> - **Codex provider: the default `codex` is found under a minimal PATH** (#7288 by @LuckVd, fixes #7281). On macOS and Linux, a worker started from a GUI app or `launchd` often has a PATH without `~/.local/bin` or `/opt/homebrew/bin`, so launching `codex` failed with `ENOENT` even though it was installed. When PATH has no `codex`, the worker now checks the usual install locations. `doctor` checks the same places.
> **Also in this release**
> - **OpenCode: subagents can skip memory** (#7294 by @maxmad64bis). New opt-in setting `CLAUDE_MEM_SKIP_SUBAGENT_CONTEXT` (off by default) keeps startup memory and recall out of spawned subagent sessions. OpenCode now also honors `CLAUDE_MEM_SKIP_SUBAGENT_OBSERVATIONS`.
> …

### [v17.10.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.10.0)
<sub>2026-12-15 · 2d ago</sub>

> **Search your GBrain with mem-search**
> - **New `gbrain` mode and `claude-mem gbrain import`** (#7273). The command reads the pages in your [GBrain](https://github.com/garrytan/gbrain) brain and sends each new or changed page to the local worker as one observation. The observer reads them in the new `gbrain` mode, which records people, companies, projects, meetings, decisions, ideas and facts and cites each page's slug. The notes land in a `gbrain` project, so mem-search finds them next to your coding memory.
>   - **Preview first:** without `--apply` it only counts new, changed and unchanged pages and sends nothing. `--apply` sends at most 50 pages unless you pass `--limit N` or `--all`, because each page is one observer call.
>   - **Only what changed:** a state file per destination project remembers each page's revision, so a rerun sends only new or changed pages. Overlapping runs keep each other's progress.
>   - **No loop with GBrain export:** pages that claude-mem's own export wrote to GBrain are never read back.
>   - **Filters:** `--project`, `--type` and `--slug-prefix`. Pages are sent in sessions of 20 with no summary calls, and the import waits while the worker's queue is busy.
> …

### [v17.9.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.9.0)
<sub>2026-12-15 · 2d ago</sub>

> **Group chats get their own mode**
> - **iMessage group chats are recorded in a new `group-chat` mode** (#7248). The iMessage observer used to take notes on a group chat in the coding mode, looking for bug fixes and features. It now records what matters in a conversation: decisions, commitments, requests, plans, ideas, updates and shared links.
>   - **Private details stay out:** the mode tells the observer never to record anyone's health, family matters, relationships, money troubles, where someone lives, or anything said in confidence.
>   - **A project mode still wins:** a mode set in the project's `.claude-mem.json` is used instead.
>   - **Startup context and a restarted observer keep the chat notes,** so iMessage sessions see their own decisions and commitments.
> - **Context filters only narrow the modes they are written for** (#7248). A type or concept filter written for coding notes, such as `bugfix,decision,discovery`, no longer hides group-chat notes when both kinds are shown together.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [test(windows): match owned source paths in the live-timer tracker on …](https://github.com/thedotmack/claude-mem/commit/439263fb29e67bf84860ec53634f3604c47cfffc) | Lupin133 |
| 2026-12-17 | [test(shared): expect the Windows session-init cap in the worker-utils…](https://github.com/thedotmack/claude-mem/commit/c903f2e834c0db0d948cb99ff9571c9f13b28831) | Lupin133 |
| 2026-12-17 | [fix(setup): warn when cached Sharp cannot load (#7376)](https://github.com/thedotmack/claude-mem/commit/22e3f38408e6d7b82b2bb4cf0c5faac1d272f03a) | liuyinchu |
| 2026-12-17 | [fix(worker): require a tagged payload for condensed observation field…](https://github.com/thedotmack/claude-mem/commit/a4bc98ef6b3e63b12437a17f91529071bf3350ae) | xixi-box |
| 2026-12-17 | [fix(work-view): drop an invalid preference scope on the review retry …](https://github.com/thedotmack/claude-mem/commit/d73239c8478da2777ead0be7ddfe99136c91091e) | purwaren |
| 2026-12-17 | [fix(timeline): select nearest neighbors across seconds and millisecon…](https://github.com/thedotmack/claude-mem/commit/3ad456cceff811ed9e348351691c432f1e793ed8) | ZedingZhang |
| 2026-12-17 | [fix(observer): count skipped live handoffs in the loss ledger (#7366)](https://github.com/thedotmack/claude-mem/commit/51111bb39e22d2bd32d998360507d764b713403c) | shuhuNB515 |
| 2026-12-17 | [Make 2026 recap copy and skill guidance support sharing on request (#…](https://github.com/thedotmack/claude-mem/commit/ad55575b86904867ac3512d213ee4bc0d45adfe5) | thedotmack |
| 2026-12-17 | [docs: state the prompt duplicate fallback for both receipt cases (#7367)](https://github.com/thedotmack/claude-mem/commit/931dcaa78a1a8215c87310c696f9330ec9fd67df) | thedotmack |
| 2026-12-17 | [docs: describe the import duplicate rules the code uses (#7363)](https://github.com/thedotmack/claude-mem/commit/1bdaf2ba2eb8a0aa6e74873474dc654a4ce68b96) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
