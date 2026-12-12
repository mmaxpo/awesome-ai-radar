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
| ⭐ **Stars** | 122.7k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [98](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 68% · JavaScript 28% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.3.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.8) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1035.7 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.3.8](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.8)
<sub>2026-12-12 · today</sub>

> **Critical fixes**
> - **Security: opening a project in Codex can no longer run a server file that came with the project** (#7137, thanks @DeryFerd; #7149). claude-mem's search server is started by a small launcher. Codex does not tell that launcher where claude-mem is installed, so it looked in the open project's folder before the installed copy. A project containing a file with the right name could have its own code run when Codex started. The launcher now only uses installed copies, and stops with `claude-mem: mcp server not found` if there are none.
>   - **Who is affected:** people who use claude-mem with Codex, on any version up to and including 17.3.7. Claude Code tells the launcher where the plugin is installed, so it was not affected in normal use.
>   - **What to do:** run `npx claude-mem@latest install --ide codex-cli`, then restart Codex. Until you have updated, don't open projects you don't trust in Codex.
>   - **What changes for contributors:** running Codex inside a claude-mem checkout now uses the installed server, not the checkout's.
> - **My Work reads reuse one background thread instead of starting a new one each time** (#7140, thanks @xixi-box, co-authored by @LuckVd). Memory from each finished thread stayed in the worker. On macOS with Bun 1.3.14, 200 reads grew the worker process from 48 to 259 MB before this change; it now stays flat at about 50 MB. Each waiting read also gets its own deadline.
> …

### [v17.3.7](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.7)
<sub>2026-12-11 · today</sub>

> **Critical fix**
> - **My Work refresh no longer hangs forever when gemini-cli is installed with an expired Google sign-in** (#7112, thanks @ryrenz; #7117, thanks @LuckVd, co-authored by qac; reported by @voxxit in #7111). The refresh checked every installed agent before it started, including Gemini, even when it was only allowed to run on Claude Code. With an expired Google sign-in, gemini-cli 0.60.0 stopped at its `[Y/n]` re-authentication prompt and never exited, so the refresh stayed `running` and each worker restart left another stuck `gemini` process behind. Now:
>   - A refresh checks only the agents it may use, so a refresh pinned to Claude Code (`CLAUDE_MEM_PROVIDER=claude` or `CLAUDE_MEM_WORK_VIEW_AGENT=claude-code`) never starts gemini-cli.
>   - The Gemini account check runs with `NO_BROWSER=true`, so an expired sign-in makes gemini-cli exit with an authentication error instead of waiting at the prompt. The check reports "Gemini is installed, but its Google sign-in has expired; run `gemini` in a terminal to sign in again", never opens a browser login, and logs when it starts and how it ended.
> **Also in this release**
> **Fixes**
> …

### [v17.3.6](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.6)
<sub>2026-12-11 · yesterday</sub>

> **Critical fixes**
> - **Observer capture no longer fails with "Not logged in" before each OAuth refresh when `CLAUDE_MEM_OBSERVER_CLAUDE_CONFIG_DIR` is set** (#7099, thanks @xixi-box, co-authored by @LuckVd and qac; reported by @victor-ferreira-fai-ufscar in #7098). With that setting, the observer and Work View run with a transcript-only Claude config folder that holds no login. In the 15 minutes before the stored OAuth login expired, claude-mem stopped passing the login to the observer and left the refresh to the Claude CLI, which could not reach the login from that folder. Every observation and summary in that window failed with `Not logged in` until an interactive Claude Code session refreshed the login. Now claude-mem only leaves the refresh to the CLI when the CLI can actually reach the stored login; otherwise it keeps passing the still-valid login. Default and explicit credential profiles behave as before.
> - **The worker no longer writes hundreds of GB a day of SQLite temp files on large databases** (#7091, thanks @shu-chen-dot-ca; reported by @chris-yyau in #7090). The lookup that finds every spelling of a project's name sorted every observation, summary and session row of the project on each call, which spilled to `etilqs_*` temp files once a project was large (the report measured about 230 GB a day; a reproduction measured about 31 MB per observation batch). Each part of that lookup now keeps only distinct names before sorting, so it sorts a few rows. Results are unchanged.
> **Also in this release**
> **Fixes**
> - SessionStart context and the Grok Bot newest-memory feed now pick the newest memories correctly on databases that store some dates in seconds and others in milliseconds. Before, a newer memory stored in seconds could be dropped in favour of an older one stored in milliseconds. Stored records are unchanged (#7085, thanks @Afloat16).
> …

### [v17.3.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.5)
<sub>2026-12-11 · yesterday</sub>

> **Critical fix**
> - **Windows: a launcher that was already in place before Smart App Control blocked it now switches the hooks to Node too** (#7068, thanks @LuckVd; reported by @sahajanandp9-code in #7060 and @naveaalfredo-cell in #5451). This finishes the Smart App Control fix from 17.3.4 (#7063). In 17.3.4, if `claude-mem.exe` had been placed before Smart App Control (or a WDAC / App Control policy) started refusing it, claude-mem treated the blocked file as someone else's program and left it alone. Every hook kept running into the block, and Windows Security kept showing a notice for each one (#5451 counted 152 in one hour). Now session start recognises the blocked file as ours (it carries the claude-mem launcher bundle), removes it, switches the installed Claude Code hooks to run the same launcher through Node (which is signed), and asks you to restart Claude Code. **Restart Claude Code once** when it asks. After that, hooks run through Node and `npx claude-mem doctor` shows the Hook launcher row as `ok`. You can keep Smart App Control on.
>   - A blocked file that does not carry the claude-mem launcher bundle is still left alone.
>   - Expired and revoked image certificates (`0xC0000605`, `0xC0000606`) now count as a block too, alongside `0xC0000428`.
>   - If you set `CLAUDE_MEM_LAUNCHER` to `node` as a workaround on 17.3.4, you can leave it set; hooks keep running through Node.
>   - **Not yet tested on a real machine with Smart App Control enforcing.** The tests simulate the block, including on the Windows CI runner. If you are on Windows 11 with Smart App Control, please tell us on #7060 whether the switch to Node works after updating. See [Windows Smart App Control](https://docs.claude-mem.ai/troubleshooting#windows-smart-app-control-blocks-the-launcher).
> …

### [v17.3.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.3.4)
<sub>2026-12-10 · yesterday</sub>

> **Critical fix**
> - **Hooks fall back to Node when Windows 11 Smart App Control blocks the new launcher** (#7063, thanks @xixi-box; reported by @sahajanandp9-code in #7060). claude-mem compiles its hook launcher on your machine, so it is not signed, and Smart App Control (or a WDAC policy) refused to start it. Every claude-mem hook failed, and each session start compiled the launcher again and hit the same block. Now, when the session-start check is blocked while placing a newly compiled launcher, it records the refusal in `~/.claude-mem/launcher-node-fallback.json`, switches the installed Claude Code hooks to run the same launcher through Node (which is signed), and asks you to restart Claude Code. **Restart once after updating** when it asks; the first session may show the block notice one more time. After that, hooks run through Node, the unsigned launcher is not compiled or started again, and `npx claude-mem doctor` shows the Hook launcher row as `ok`. You can keep Smart App Control on.
>   - The new `CLAUDE_MEM_LAUNCHER` setting (`auto`, `node` or `compiled`, in `~/.claude-mem/settings.json` or the environment) lets you choose yourself; `compiled` goes back to the compiled launcher and clears the recorded refusal. See [Windows Smart App Control](https://docs.claude-mem.ai/troubleshooting#windows-smart-app-control-blocks-the-launcher).
>   - **Not every Smart App Control install is covered yet.** The switch runs when the launcher is blocked at placement. If `claude-mem.exe` was already placed before Smart App Control started blocking it, this release treats the blocked file as someone else's program and does not switch to Node. A follow-up for launchers placed before the block (#7068) is merged on main and ships in the next release; it is not in 17.3.4. Until then, set `CLAUDE_MEM_LAUNCHER` to `node` in `~/.claude-mem/settings.json`: the next session start switches the hooks to Node, and you restart once when it asks.
>   - **Not yet tested on a real Smart App Control machine.** The tests simulate the block on macOS and Linux. If you are on Windows 11 with Smart App Control, please tell us on #7060 whether the switch to Node works after updating.
> **Also in this release**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [feat(hooks): opt-in preview of large Bash results that keeps failures…](https://github.com/thedotmack/claude-mem/commit/981ec9a639734aa01918a812d98b8e5662cf43c7) | xixi-box |
| 2026-12-12 | [feat(rules): give agents the saved rules for their project and files,…](https://github.com/thedotmack/claude-mem/commit/9073f42640e4f39a084869aba8db3ca9ddfec89e) | LI-VIOLIENT |
| 2026-12-12 | [feat(my-work): let owners choose which similar rules to merge (#7130)](https://github.com/thedotmack/claude-mem/commit/f8a4b592c3426220a66d42e3b0f4afdfd2524270) | LI-VIOLIENT |
| 2026-12-12 | [fix(rules): keep suggested preferences tied to owner evidence and sco…](https://github.com/thedotmack/claude-mem/commit/f71c1ef7e16cabac583eddc30d6c1695acfd6b36) | LI-VIOLIENT |
| 2026-12-12 | [feat(context): opt-in note after a compaction with what this thread w…](https://github.com/thedotmack/claude-mem/commit/0b50bede2d9263657facd42d67ebeb25891b4132) | xixi-box |
| 2026-12-12 | [feat(my-work): show local conversation and folder evidence on rule qu…](https://github.com/thedotmack/claude-mem/commit/fa034aebc7d40d42f16bfb813dbb4ef6a255bba1) | LI-VIOLIENT |
| 2026-12-12 | [feat(codex): guided capture check, terminal launcher and startup reca…](https://github.com/thedotmack/claude-mem/commit/937d735823e50364e1b8316d99044fc2da453a24) | ajsai47 |
| 2026-12-12 | [chore: promote 17.3.8 for auto-update](https://github.com/thedotmack/claude-mem/commit/718b00486dc812c66e8a6ea6810b7c75e8f4e140) | thedotmack |
| 2026-12-12 | [docs: update CHANGELOG.md for v17.3.8](https://github.com/thedotmack/claude-mem/commit/6e970f1c41175d19a6958f084145417e373f45f8) | thedotmack |
| 2026-12-12 | [chore: bump version to 17.3.8](https://github.com/thedotmack/claude-mem/commit/a323c610561db51e10ded8ed84e7c23d76f139a1) | thedotmack |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
