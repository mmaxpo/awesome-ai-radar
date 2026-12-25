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
| ⭐ **Stars** | 124.1k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [123](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.20.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.5) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1234.0 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.20.5](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.5)
<sub>2026-12-25 · today</sub>

> **claude-mem no longer stops other programs**
> - **Stopping, restarting or updating claude-mem could close an unrelated program.** After a reboot or a crash, claude-mem still had the process numbers of its old helpers on file. If your system had since given one of those numbers to another program, claude-mem stopped that program, on Windows together with everything it had started. It now checks when a process started, and leaves alone any that started after its own record was written. (#8077, reported by @doosexpressy-dev in #8075)
> **OMP saves your work again behind an HTTP proxy**
> - The OMP hook reaches the worker on your own machine directly when a proxy is set. If the proxy could not reach your machine, no prompt, tool call or summary was saved and no memory was added. (#8076 by @socaseinpoint)
> **Hooks stay current on every host**
> - Codex, T3 Code and the other hosts now replace an outdated hook launcher when a session starts, as Claude Code already did. `doctor` compares against the installed plugin, and `teambrain status` shows your local versions. (#8064 by @Screddyice)
> …

### [v17.20.4](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.4)
<sub>2026-12-24 · today</sub>

> **Pi saves your work again behind an HTTP proxy**
> - **Pi reaches the local worker directly when a proxy is set.** With `HTTP_PROXY` or Pi's own `httpProxy` setting, the Pi extension asked the proxy for the worker on your own machine. If the proxy could not reach it, no prompt, tool call or summary was saved and no memory was added. Requests to this machine now skip the proxy; everything else still uses it. This is the Pi side of the fix in 17.20.3. (#8037 by @socaseinpoint)
> **More secrets are redacted before they are stored**
> - Replicate API tokens. (#8029 by @KhadeerBasha1232)
> - RubyGems API keys. (#8025 by @KhadeerBasha1232)
> - Netlify tokens. (#8027 by @KhadeerBasha1232)
> …

### [v17.20.3](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.3)
<sub>2026-12-24 · today</sub>

> **Prompts are saved again when HTTP_PROXY is set**
> - **Hooks reach the local worker directly behind a proxy.** With `HTTP_PROXY` set and `NO_PROXY` missing `127.0.0.1`, the hooks asked the proxy for the worker on your own machine. No prompt was saved, and Claude was told to restart a worker that was running fine. The hooks, the worker commands and the transcript watcher now keep requests to this machine off the proxy; everything else still uses it. This needs Bun 1.3.12 or newer. On an older Bun, set `NO_PROXY=127.0.0.1` in your shell. (#7967 by @karthikodes)
> - The `owner-goals` skill also sends its local worker requests past the proxy. (#7933 by @Aashutosh-Mahajan)
> **Capture keeps going**
> - Pi keeps recording a turn after it compacts in the middle of a long run, and the summary carries the final answer. (#7963 by @socaseinpoint)
> - When writing to the Codex app-server fails, the next turn starts a fresh process instead of failing against the broken one. (#7962 by @VIOLETee0)
> …

### [v17.20.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.2)
<sub>2026-12-24 · yesterday</sub>

> **MiniMax models work again through a gateway or alias**
> - **The observer no longer fails on every request to MiniMax M3.1 or M4.** These models always think, so they refuse a request that turns reasoning off with "requires adaptive thinking". Claude-Mem did not recognize that wording, treated it as a fatal error and dropped every observation. It now resends the request once without the reasoning setting, the same recovery it already used for OpenRouter models whose reasoning cannot be turned off. (#7929 by @mcgrapeng)
> - The Pi extension now honors `CLAUDE_MEM_SESSION_START_INCLUDE_ALL_SOURCES`. With it on, a Pi session starts with memories recorded in your other tools too, as Claude Code, OpenCode and OMP already did. (#7929 by @mcgrapeng)
> **Providers and sync**
> - New Sidehop preset for the OpenAI-compatible provider. The guide notes that Sidehop passes requests on to other model companies, some of which may keep request content under their own terms. (by @hotairbag)
> - An IPv6 address only counts as a private local server, which needs no API key, when its whole first group matches a private prefix. (#7875 by @xqnode)
> …

### [v17.20.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.1)
<sub>2026-12-23 · yesterday</sub>

> **Search Claude-Mem before looking elsewhere**
> - **Start with past work, even for an ordinary lookup.** Claude-Mem now asks connected agents to check memory before searching code, files, apps, the web or another memory system. Agents review the index, check the timeline around relevant hits and read only selected records. They can continue if memory is unavailable or has no relevant hits, and should verify current facts against live sources. (#7805)
> - **Carry the rule across agents.** Shared MCP instructions, native integrations and the copy-paste setup prompts include the same search order. Existing settings for MCP memory guidance and user-edited Antigravity rules are preserved. This is guidance for the host agent. It does not block host tools.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(repo-index): trace extensionless indexed filenames without hiding…](https://github.com/thedotmack/claude-mem/commit/fc8bce38de0d36d6ac1d154faaf1f839c625b773) | liuyinchu |
| 2026-12-25 | [fix(redaction): cover Azure CLI commands that print access keys (#8113)](https://github.com/thedotmack/claude-mem/commit/feb58442ae72024d0884a0b6abd25b57ff4b1fc4) | KhadeerBasha1232 |
| 2026-12-25 | [fix(smart-explore): list the associated types of a Swift protocol (#8…](https://github.com/thedotmack/claude-mem/commit/89072b1d1b3fda12b363665a3be853547ec8d865) | KhadeerBasha1232 |
| 2026-12-25 | [fix(redaction): redact Square access tokens and application secrets (…](https://github.com/thedotmack/claude-mem/commit/f11b2a535cc221a58a4f84bf81d07052eef3c5f7) | KhadeerBasha1232 |
| 2026-12-25 | [fix(smart-explore): list Haskell instances with their methods (#8093)](https://github.com/thedotmack/claude-mem/commit/4fd65278190c73ad33e4762255916ce1a5f3bbd7) | KhadeerBasha1232 |
| 2026-12-25 | [fix(redaction): cover more commands that print secrets (#8111)](https://github.com/thedotmack/claude-mem/commit/75e394de4cbc8d9733b77d8e1bf6889f5d8e7830) | KhadeerBasha1232 |
| 2026-12-25 | [fix(smart-explore): list CSS @scope blocks (#8099)](https://github.com/thedotmack/claude-mem/commit/31d001b87403f1079bb3ab2250a4992d939d43b1) | KhadeerBasha1232 |
| 2026-12-25 | [fix(smart-explore): read .pyi stubs and .hxx headers (#8105)](https://github.com/thedotmack/claude-mem/commit/8793a9c1dd1f7d16ab9903d90caed1843db4d9d1) | KhadeerBasha1232 |
| 2026-12-25 | [fix(smart-explore): list Swift macro declarations (#8101)](https://github.com/thedotmack/claude-mem/commit/ec4affb4b2e243043c349b4000426472610c7937) | KhadeerBasha1232 |
| 2026-12-25 | [fix(redaction): redact Vercel tokens (#8115)](https://github.com/thedotmack/claude-mem/commit/0aa97de2703c2b761ceac17cfda354b2eeadf9b5) | KhadeerBasha1232 |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
