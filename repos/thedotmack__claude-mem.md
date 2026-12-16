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
| ⭐ **Stars** | 123.1k |
| 🍴 **Forks** | 10.8k |
| 🐞 **Open issues + PRs** | [139](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.11.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.11.0) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1091.0 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.11.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.11.0)
<sub>2026-12-15 · today</sub>

> **Two fixes for workers that would not start, plus 19 community fixes**
> - **Windows: the worker starts again after an upgrade** (#7277 by @xixi-box, fixes #7276). After a worker stopped, `netstat` could keep listing the dead worker as the owner of port 37777. The launcher then reported the port as still in use, repeated the "Reclaiming a legacy Chroma listener" warnings on every try, and never started a worker. A port held only by a dead process now counts as free.
>   - **Same issue, second path** (#7284 by @LuckVd): the wedged-worker reclaim gets the same rule, and orphaned Chroma process trees are now swept on Windows too.
> - **Codex provider: the default `codex` is found under a minimal PATH** (#7288 by @LuckVd, fixes #7281). On macOS and Linux, a worker started from a GUI app or `launchd` often has a PATH without `~/.local/bin` or `/opt/homebrew/bin`, so launching `codex` failed with `ENOENT` even though it was installed. When PATH has no `codex`, the worker now checks the usual install locations. `doctor` checks the same places.
> **Also in this release**
> - **OpenCode: subagents can skip memory** (#7294 by @maxmad64bis). New opt-in setting `CLAUDE_MEM_SKIP_SUBAGENT_CONTEXT` (off by default) keeps startup memory and recall out of spawned subagent sessions. OpenCode now also honors `CLAUDE_MEM_SKIP_SUBAGENT_OBSERVATIONS`.
> …

### [v17.10.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.10.0)
<sub>2026-12-15 · yesterday</sub>

> **Search your GBrain with mem-search**
> - **New `gbrain` mode and `claude-mem gbrain import`** (#7273). The command reads the pages in your [GBrain](https://github.com/garrytan/gbrain) brain and sends each new or changed page to the local worker as one observation. The observer reads them in the new `gbrain` mode, which records people, companies, projects, meetings, decisions, ideas and facts and cites each page's slug. The notes land in a `gbrain` project, so mem-search finds them next to your coding memory.
>   - **Preview first:** without `--apply` it only counts new, changed and unchanged pages and sends nothing. `--apply` sends at most 50 pages unless you pass `--limit N` or `--all`, because each page is one observer call.
>   - **Only what changed:** a state file per destination project remembers each page's revision, so a rerun sends only new or changed pages. Overlapping runs keep each other's progress.
>   - **No loop with GBrain export:** pages that claude-mem's own export wrote to GBrain are never read back.
>   - **Filters:** `--project`, `--type` and `--slug-prefix`. Pages are sent in sessions of 20 with no summary calls, and the import waits while the worker's queue is busy.
> …

### [v17.9.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.9.0)
<sub>2026-12-15 · yesterday</sub>

> **Group chats get their own mode**
> - **iMessage group chats are recorded in a new `group-chat` mode** (#7248). The iMessage observer used to take notes on a group chat in the coding mode, looking for bug fixes and features. It now records what matters in a conversation: decisions, commitments, requests, plans, ideas, updates and shared links.
>   - **Private details stay out:** the mode tells the observer never to record anyone's health, family matters, relationships, money troubles, where someone lives, or anything said in confidence.
>   - **A project mode still wins:** a mode set in the project's `.claude-mem.json` is used instead.
>   - **Startup context and a restarted observer keep the chat notes,** so iMessage sessions see their own decisions and commitments.
> - **Context filters only narrow the modes they are written for** (#7248). A type or concept filter written for coding notes, such as `bugfix,decision,discovery`, no longer hides group-chat notes when both kinds are shown together.
> …

### [v17.8.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.8.0)
<sub>2026-12-15 · yesterday</sub>

> **A mode for each project, and GStack mode**
> - **Each project can record in its own mode** (#7247, brings back #1468 and closes #2037). Put a `.claude-mem.json` file in a repo, such as `{"mode": "code--chill"}`, and sessions in that repo are observed in that mode. Two projects with different modes can run at the same time.
>   - **Pick one with `/set-mode`:** it lists the installed modes and writes the file for you. `install-mode.mjs --project <dir>` installs a mode for one project only.
>   - **Falls back safely:** a missing or broken file means the project uses your global mode, the same as before.
>   - **Startup context follows the project's mode,** including when the worker runs on another computer.
> - **GStack sessions are recorded as GStack work.** When a session runs the GStack preamble, claude-mem switches that session to the new `code--gstack` mode, which keeps code notes and adds GStack's strategy notes. It never overrides a mode the project picked.
> …

### [v17.7.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.7.0)
<sub>2026-12-15 · yesterday</sub>

> **Memory that follows your git branch**
> - **Each checkout now sees only its own branch's memories** (#7249, brings back #1246 and #2038). When you work on two branches of the same repo, what claude-mem learned on one no longer shows up in startup context or search on the other until it is merged.
>   - **What gets left out:** only memories learned on commits that sit on another live local branch and are not in your current branch's history. Merged work, work on deleted branches, and anything learned outside git stay visible everywhere.
>   - **Shows everything when it can't tell:** detached HEAD, a shallow clone, an unreadable checkout, or a git error or timeout all fall back to showing every memory.
>   - **Covers startup context, search, timelines and observation search.** The viewer still lists every branch's memories, and each row now shows the branch it was learned on, including rows that arrive live.
>   - **Older memories stay visible.** Only memories saved from this version on carry a branch, so nothing you already have disappears.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [feat(sync): connect an existing installation without importing prompt…](https://github.com/thedotmack/claude-mem/commit/780b7497788f33795acdf4b7cb9d6c985760dbc0) | ajsai47 |
| 2026-12-16 | [fix(openclaw): install /2026 and restore missing skills on upgrade (#…](https://github.com/thedotmack/claude-mem/commit/eb135683904eea68acdf052f2a1a21b28d7592d1) | ajsai47 |
| 2026-12-15 | [Make the Cloud Sync trial the primary action on the Free /2026 recap …](https://github.com/thedotmack/claude-mem/commit/0a014ac62cbf1622d979b67ed099751238afab30) | ajsai47 |
| 2026-12-15 | [chore: changelog and promotion for 17.11.0 (#7299)](https://github.com/thedotmack/claude-mem/commit/6b29389f5c6bf09f21c5936f7d3294327913c278) | thedotmack |
| 2026-12-15 | [chore: release 17.11.0 (#7295)](https://github.com/thedotmack/claude-mem/commit/e3c035f90609edf2ba1cd67b479cd9e878e3f731) | thedotmack |
| 2026-12-15 | [fix(memory): sanitize and scope semantic recall, record save_memory p…](https://github.com/thedotmack/claude-mem/commit/c9a32dd184d82be27346e55bf2d844ac059f5fed) | LI-VIOLIENT |
| 2026-12-15 | [fix(worker): follow daily logs across UTC midnight (#7290)](https://github.com/thedotmack/claude-mem/commit/7f93ddf7f05a2a986400ff5c728436bd9f3e83bb) | wzxsdf |
| 2026-12-15 | [fix(codex): Stop rollout fallback, shared read retrieval, PostCompact…](https://github.com/thedotmack/claude-mem/commit/55fdc376153931341869138f2f2889f8b8218579) | LI-VIOLIENT |
| 2026-12-15 | [fix(worker): sweep orphaned Chroma trees on Windows and show the init…](https://github.com/thedotmack/claude-mem/commit/077f0dca12e4c9f30b9d1283cd45d3b4c99d25c4) | LuckVd |
| 2026-12-15 | [fix(stats): leave the database path out of GET /api/stats (#7269)](https://github.com/thedotmack/claude-mem/commit/4893a4ba211f23260fbd5a626b9998c22d4befe8) | DeryFerd |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
