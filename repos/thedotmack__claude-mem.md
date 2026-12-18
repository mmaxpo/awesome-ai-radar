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
| ⭐ **Stars** | 123.3k |
| 🍴 **Forks** | 10.8k |
| 🐞 **Open issues + PRs** | [104](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.13.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.13.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1095.1 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.13.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.13.0)
<sub>2026-12-16 · yesterday</sub>

> **Choose which connected apps go into TeamBrain folders, plus 5 fixes**
> - **TeamBrain: choose which connected apps are part of the folders you share** (#7328 by @Screddyice). Joining a TeamBrain now opens a **TeamBrain sharing** page in the local viewer that lists your folders and the apps (MCP connections) on your account. You pick which of each the team gets. Every app starts left out: in a shared folder, claude-mem saves nothing a left-out app returns, not even to personal memory. The first time a new app is used in a shared folder, you get one line with a link to the page. `teambrain share` asks the same questions in the terminal and takes `--apps <a,b>|none`; `teambrain status` shows the choice and `teambrain leave` clears it. Members who already share see no change until they save the page or choose apps in the terminal.
> **Fixes**
> - **Windows: `npx claude-mem start` and `hook` work when Bun came from npm** (#7352 by @Aashutosh-Mahajan, refs #3604). npm installs Bun as a `bun.cmd` shim, and Node refuses to start a `.cmd` file directly, so every command that launched Bun died with `spawn EINVAL`. Those launches now go through `cmd.exe` for `.cmd` shims. `bun.exe` and macOS/Linux are unchanged.
> - **The search model download logs each file and keeps a verified file whose download never ends** (#7347 by @LuckVd, fixes #7343 reported by @chris-yyau). A file that arrived complete but never signalled its end is kept when it matches its pinned SHA-256, instead of failing on every retry. The worker logs one `Downloading search model file` line per file, so a stuck download shows in the log.
> **Security and safety**
> …

### [v17.12.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.12.0)
<sub>2026-12-16 · yesterday</sub>

> **Search by meaning starts again, plus 24 community fixes and features**
> - **Search by meaning works on Bun 1.3.x again** (#7348 by @LuckVd, fixes #7342 reported by @chris-yyau). Since v17.5.0 the search runtime shipped a lockfile that only Bun 1.4 can read. On Bun 1.3.x the runtime never installed, and search quietly stayed keyword-only. The lockfile now ships in the format every supported Bun reads. If your Bun is still too old for a future lockfile, the installer now says `Run bun upgrade, then retry` instead of a bare exit code.
> - **The search model download no longer hangs after the last byte** (#7345 by @xixi-box, fixes #7343 reported by @chris-yyau). A download could receive every byte and still never finish, so the embedding host was restarted every 5 minutes and nothing was ever indexed. A download that goes 120 seconds without progress now fails and is retried, instead of hanging.
> **New**
> - **Drex can pick the memories added to each prompt** (#7327 by @chichengmessi). Opt in with `CLAUDE_MEM_SEMANTIC_INJECT_RETRIEVAL=drex`. Drex scores your session summaries, keeps the 5 most likely sessions, and picks from their observations together with search's top 20. Any Drex failure falls back to the normal search result.
> - **The worker feeds page past 10,000 rows** (#7315 by @DeryFerd). The observations, summaries and prompts feeds take a `?cursor=` and return the next cursor, so a paging loop reaches every row.
> …

### [v17.11.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.11.0)
<sub>2026-12-15 · 2d ago</sub>

> **Two fixes for workers that would not start, plus 19 community fixes**
> - **Windows: the worker starts again after an upgrade** (#7277 by @xixi-box, fixes #7276). After a worker stopped, `netstat` could keep listing the dead worker as the owner of port 37777. The launcher then reported the port as still in use, repeated the "Reclaiming a legacy Chroma listener" warnings on every try, and never started a worker. A port held only by a dead process now counts as free.
>   - **Same issue, second path** (#7284 by @LuckVd): the wedged-worker reclaim gets the same rule, and orphaned Chroma process trees are now swept on Windows too.
> - **Codex provider: the default `codex` is found under a minimal PATH** (#7288 by @LuckVd, fixes #7281). On macOS and Linux, a worker started from a GUI app or `launchd` often has a PATH without `~/.local/bin` or `/opt/homebrew/bin`, so launching `codex` failed with `ENOENT` even though it was installed. When PATH has no `codex`, the worker now checks the usual install locations. `doctor` checks the same places.
> **Also in this release**
> - **OpenCode: subagents can skip memory** (#7294 by @maxmad64bis). New opt-in setting `CLAUDE_MEM_SKIP_SUBAGENT_CONTEXT` (off by default) keeps startup memory and recall out of spawned subagent sessions. OpenCode now also honors `CLAUDE_MEM_SKIP_SUBAGENT_OBSERVATIONS`.
> …

### [v17.10.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.10.0)
<sub>2026-12-15 · 3d ago</sub>

> **Search your GBrain with mem-search**
> - **New `gbrain` mode and `claude-mem gbrain import`** (#7273). The command reads the pages in your [GBrain](https://github.com/garrytan/gbrain) brain and sends each new or changed page to the local worker as one observation. The observer reads them in the new `gbrain` mode, which records people, companies, projects, meetings, decisions, ideas and facts and cites each page's slug. The notes land in a `gbrain` project, so mem-search finds them next to your coding memory.
>   - **Preview first:** without `--apply` it only counts new, changed and unchanged pages and sends nothing. `--apply` sends at most 50 pages unless you pass `--limit N` or `--all`, because each page is one observer call.
>   - **Only what changed:** a state file per destination project remembers each page's revision, so a rerun sends only new or changed pages. Overlapping runs keep each other's progress.
>   - **No loop with GBrain export:** pages that claude-mem's own export wrote to GBrain are never read back.
>   - **Filters:** `--project`, `--type` and `--slug-prefix`. Pages are sent in sessions of 20 with no summary calls, and the import waits while the worker's queue is busy.
> …

### [v17.9.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.9.0)
<sub>2026-12-15 · 3d ago</sub>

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
| 2026-12-18 | [fix(context): stop timed-out context readers from piling up (#7403)](https://github.com/thedotmack/claude-mem/commit/df3e9d9a15199975519565baf73a17555eca5d4f) | thedotmack |
| 2026-12-18 | [fix(prompts): allow the skip sentinel in every mode's summary prompt …](https://github.com/thedotmack/claude-mem/commit/637e5c3a74aab03d6e396cb1c29060db5600125b) | rezian33 |
| 2026-12-18 | [fix(modes): name the working_directory element in the observer instru…](https://github.com/thedotmack/claude-mem/commit/e686f91bc3771b5e6ef55bbf9e7ad7873822162b) | shu-chen-dot-ca |
| 2026-12-18 | [fix(dsh): declare createdAtEpoch in mem_timeline output schema (#7398)](https://github.com/thedotmack/claude-mem/commit/2ef7d5dfc0c19a89b5ae7ad7e7b2f180421291e7) | rezian33 |
| 2026-12-18 | [fix(transcripts): match query words inside text written without space…](https://github.com/thedotmack/claude-mem/commit/3e78a796177cd05f4053882f27196e759c96b411) | HEOJUNFO |
| 2026-12-18 | [fix(prompt-import): check compressed Codex history without blocking t…](https://github.com/thedotmack/claude-mem/commit/b9a96d9cc10736d3573c488d0cbc0384308956b9) | thedotmack |
| 2026-12-18 | [feat(memory): backfill TITANS from retained conversations after Layer…](https://github.com/thedotmack/claude-mem/commit/dac709b9f5458378e019bf4e502ffa03b2173fee) | thedotmack |
| 2026-12-18 | [feat(providers): add a Cheaper Inference preset for the OpenAI-compat…](https://github.com/thedotmack/claude-mem/commit/58225ca123c12b4653ae1513afd29c750adc1b91) | fab-keak |
| 2026-12-18 | [feat(memory): archive Layer 3 transcripts and re-observe them for new…](https://github.com/thedotmack/claude-mem/commit/784039dd79ca8bc4e6e998b183325c8e98ae15a0) | thedotmack |
| 2026-12-17 | [fix(providers): persist endpoint_pool cooldowns across failover reque…](https://github.com/thedotmack/claude-mem/commit/58b0d9c6e4a37ee79aae205a291c4c555083ed70) | VIOLETee0 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
