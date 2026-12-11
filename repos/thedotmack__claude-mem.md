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
| ⭐ **Stars** | 122.6k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [93](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 68% · JavaScript 28% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.3.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.6) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1032.9 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.3.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.6)
<sub>2026-12-11 · today</sub>

> **Critical fixes**
> - **Observer capture no longer fails with "Not logged in" before each OAuth refresh when `CLAUDE_MEM_OBSERVER_CLAUDE_CONFIG_DIR` is set** (#7099, thanks @xixi-box, co-authored by @LuckVd and qac; reported by @victor-ferreira-fai-ufscar in #7098). With that setting, the observer and Work View run with a transcript-only Claude config folder that holds no login. In the 15 minutes before the stored OAuth login expired, claude-mem stopped passing the login to the observer and left the refresh to the Claude CLI, which could not reach the login from that folder. Every observation and summary in that window failed with `Not logged in` until an interactive Claude Code session refreshed the login. Now claude-mem only leaves the refresh to the CLI when the CLI can actually reach the stored login; otherwise it keeps passing the still-valid login. Default and explicit credential profiles behave as before.
> - **The worker no longer writes hundreds of GB a day of SQLite temp files on large databases** (#7091, thanks @shu-chen-dot-ca; reported by @chris-yyau in #7090). The lookup that finds every spelling of a project's name sorted every observation, summary and session row of the project on each call, which spilled to `etilqs_*` temp files once a project was large (the report measured about 230 GB a day; a reproduction measured about 31 MB per observation batch). Each part of that lookup now keeps only distinct names before sorting, so it sorts a few rows. Results are unchanged.
> **Also in this release**
> **Fixes**
> - SessionStart context and the Grok Bot newest-memory feed now pick the newest memories correctly on databases that store some dates in seconds and others in milliseconds. Before, a newer memory stored in seconds could be dropped in favour of an older one stored in milliseconds. Stored records are unchanged (#7085, thanks @Afloat16).
> …

### [v17.3.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.5)
<sub>2026-12-11 · today</sub>

> **Critical fix**
> - **Windows: a launcher that was already in place before Smart App Control blocked it now switches the hooks to Node too** (#7068, thanks @LuckVd; reported by @sahajanandp9-code in #7060 and @naveaalfredo-cell in #5451). This finishes the Smart App Control fix from 17.3.4 (#7063). In 17.3.4, if `claude-mem.exe` had been placed before Smart App Control (or a WDAC / App Control policy) started refusing it, claude-mem treated the blocked file as someone else's program and left it alone. Every hook kept running into the block, and Windows Security kept showing a notice for each one (#5451 counted 152 in one hour). Now session start recognises the blocked file as ours (it carries the claude-mem launcher bundle), removes it, switches the installed Claude Code hooks to run the same launcher through Node (which is signed), and asks you to restart Claude Code. **Restart Claude Code once** when it asks. After that, hooks run through Node and `npx claude-mem doctor` shows the Hook launcher row as `ok`. You can keep Smart App Control on.
>   - A blocked file that does not carry the claude-mem launcher bundle is still left alone.
>   - Expired and revoked image certificates (`0xC0000605`, `0xC0000606`) now count as a block too, alongside `0xC0000428`.
>   - If you set `CLAUDE_MEM_LAUNCHER` to `node` as a workaround on 17.3.4, you can leave it set; hooks keep running through Node.
>   - **Not yet tested on a real machine with Smart App Control enforcing.** The tests simulate the block, including on the Windows CI runner. If you are on Windows 11 with Smart App Control, please tell us on #7060 whether the switch to Node works after updating. See [Windows Smart App Control](https://docs.claude-mem.ai/troubleshooting#windows-smart-app-control-blocks-the-launcher).
> …

### [v17.3.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.4)
<sub>2026-12-10 · today</sub>

> **Critical fix**
> - **Hooks fall back to Node when Windows 11 Smart App Control blocks the new launcher** (#7063, thanks @xixi-box; reported by @sahajanandp9-code in #7060). claude-mem compiles its hook launcher on your machine, so it is not signed, and Smart App Control (or a WDAC policy) refused to start it. Every claude-mem hook failed, and each session start compiled the launcher again and hit the same block. Now, when the session-start check is blocked while placing a newly compiled launcher, it records the refusal in `~/.claude-mem/launcher-node-fallback.json`, switches the installed Claude Code hooks to run the same launcher through Node (which is signed), and asks you to restart Claude Code. **Restart once after updating** when it asks; the first session may show the block notice one more time. After that, hooks run through Node, the unsigned launcher is not compiled or started again, and `npx claude-mem doctor` shows the Hook launcher row as `ok`. You can keep Smart App Control on.
>   - The new `CLAUDE_MEM_LAUNCHER` setting (`auto`, `node` or `compiled`, in `~/.claude-mem/settings.json` or the environment) lets you choose yourself; `compiled` goes back to the compiled launcher and clears the recorded refusal. See [Windows Smart App Control](https://docs.claude-mem.ai/troubleshooting#windows-smart-app-control-blocks-the-launcher).
>   - **Not every Smart App Control install is covered yet.** The switch runs when the launcher is blocked at placement. If `claude-mem.exe` was already placed before Smart App Control started blocking it, this release treats the blocked file as someone else's program and does not switch to Node. A follow-up for launchers placed before the block (#7068) is merged on main and ships in the next release; it is not in 17.3.4. Until then, set `CLAUDE_MEM_LAUNCHER` to `node` in `~/.claude-mem/settings.json`: the next session start switches the hooks to Node, and you restart once when it asks.
>   - **Not yet tested on a real Smart App Control machine.** The tests simulate the block on macOS and Linux. If you are on Windows 11 with Smart App Control, please tell us on #7060 whether the switch to Node works after updating.
> **Also in this release**
> …

### [v17.3.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.3)
<sub>2026-12-10 · yesterday</sub>

> **Critical fixes**
> - **Long relevance-search prompts no longer freeze the worker** (#7021, thanks @Afloat16; reported by @GitBakko in #7019). After Chroma answered, relevance fusion still ran its SQLite keyword query on the worker's main thread, so a long prompt could stall `/api/health` and every session's hooks. Fusion keyword reads, and the empty-category top-up, now go through the existing read-only context worker, with its queue bound and timeout.
> - **My Work auto-refresh no longer blocks the worker on large databases** (#7012, thanks @LuckVd, and #7050; reported by @godslive in #7003). On a multi-GiB database the "what is due" check and the refresh run itself walked the database on the worker's event loop for minutes, so health checks timed out, hooks reclaimed the worker as wedged and it rebooted into the same read. Both now read in a separate read-only thread with a 20-minute deadline. A Refresh now that lands during a scheduled check no longer starts a second run, and a scheduled refresh cut off by a restart counts as a failed run instead of starting again on every boot.
> - **Scheduled My Work refreshes stop after 3 failed runs in a row** (#6993, thanks @xixi-box; reported by @gianzortea in #6992). Failed background runs used to retry forever, every 10 minutes up to every 4 hours, and could use up a Claude subscription's session limit while you were away. After 3 failures in a row scheduled refresh pauses; a timer, restart or quota reset does not resume it. Pressing Refresh tries once, and a success clears the pause.
> - **The Claude observer gets its instructions as the system prompt** (#7042, thanks @xixi-box; reported by @fizzpopmedia-bvd in #7041). Since 17.3.0, Claude Haiku refused many end-of-session summary batches because the summary request arrived as a user turn next to the observed session's text, which it read as an injected instruction. The observer's framing is now the Claude SDK system prompt, and the observed assistant message is wrapped and marked as data.
> - **Windows Codex copy-mode login stays in sync after a token refresh** (#7051, thanks @LuckVd, and #7046, thanks @xixi-box; reported by @ea2399 in #7044). On Windows without Developer Mode, the observer keeps a copy of `~/.codex/auth.json`. Codex refresh tokens work only once, so whichever side refreshed first left the other with a spent token, and either the observer or your own Codex sessions failed until a new `codex login`. The two files are now reconciled around every turn, newer wins, written atomically, and a refresh is published back before the observer's private home is removed.
> …

### [v17.3.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.2)
<sub>2026-12-09 · 2d ago</sub>

> **Critical fixes**
> - **Shared My Work refreshes work again for multi-device Cloud Sync users** (#6953, thanks @xixi-box; reported by @ljishen in #6952). When two synced devices wrote different display copy or build story for the same record, the shared ledger marked it as a conflict that nothing could resolve, and then refused every later refresh that touched it, so `save_goals` failed on every device. Copy and story are machine-written, so these heads now resolve automatically and refreshes go through.
> - **Pi and DSH capture again when the data directory is set in `settings.json`** (#6942, thanks @xinxuxin). With `CLAUDE_MEM_DATA_DIR` set in `~/.claude-mem/settings.json`, the Pi and DSH helper read the local API token from the old directory, so a token-protected worker answered 401 and capture stopped. The helper, the request-progress CLI and the `save_goals` and agent-cost-report scripts now find the data directory the same way the worker does.
> - **A full-history export can no longer overwrite your archive with an empty one** (#6951, thanks @Afloat16). When the running worker was older than the CLI, a full-history export accepted the worker's unsupported-format reply, wrote an empty archive over the existing file and reported success. Every export now checks the reply and stops with "update the worker" before touching the file.
> **Also in this release**
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(agent-runner): detect only the allowed agents so a stuck gemini c…](https://github.com/thedotmack/claude-mem/commit/19efd03253ce257e78ea64a4f1ec575f26f106d6) | ryrenz |
| 2026-12-11 | [fix(worker): close the MCP loopback transport when the self-check tim…](https://github.com/thedotmack/claude-mem/commit/3e5c646542d0e3b867efa2f6982dff41e9e0952f) | DeryFerd |
| 2026-12-11 | [fix(launcher): quote the fish PATH line the installer appends (#7113)](https://github.com/thedotmack/claude-mem/commit/a483bfd62ebc684c940829cf05a480372486467d) | DeryFerd |
| 2026-12-11 | [perf(sqlite): dedup the project merge-map arms before the UNION (#7092)](https://github.com/thedotmack/claude-mem/commit/f7f3295719c24640fac48b3c93fd3a46dc3a9786) | LuckVd |
| 2026-12-11 | [chore: promote 17.3.6 for auto-update](https://github.com/thedotmack/claude-mem/commit/5a01535702a92a648390e236aad008cb76ea514a) | thedotmack |
| 2026-12-11 | [fix(timeline): keep plain-string stored facts and files (#7080)](https://github.com/thedotmack/claude-mem/commit/977764d2cbe9a8112edb939755c6a910057da04c) | rtmalikian |
| 2026-12-11 | [docs: update CHANGELOG.md for v17.3.6](https://github.com/thedotmack/claude-mem/commit/ff9eaa1ff11a463c3f86e430fcbf01fc6a97d8f6) | thedotmack |
| 2026-12-11 | [chore: bump version to 17.3.6](https://github.com/thedotmack/claude-mem/commit/215cf9075e83ca3d85f770d6311a43cf62b5ce0b) | thedotmack |
| 2026-12-11 | [fix(chroma): do not restart chroma-mcp on queue wait; add CLAUDE_MEM_…](https://github.com/thedotmack/claude-mem/commit/c54e4b64e93951f0a9188e7f4e26fdbd7f3eeb1b) | joeblackwaslike |
| 2026-12-11 | [fix(context): select newest memories across historical timestamp unit…](https://github.com/thedotmack/claude-mem/commit/0207098bfbf8ec9bda6e1d05b6e29cabf0439878) | Afloat16 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
