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
| ⭐ **Stars** | 124.0k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [124](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.20.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.2) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1227.5 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.20.2](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.2)
<sub>2026-12-24 · today</sub>

> **MiniMax models work again through a gateway or alias**
> - **The observer no longer fails on every request to MiniMax M3.1 or M4.** These models always think, so they refuse a request that turns reasoning off with "requires adaptive thinking". Claude-Mem did not recognize that wording, treated it as a fatal error and dropped every observation. It now resends the request once without the reasoning setting, the same recovery it already used for OpenRouter models whose reasoning cannot be turned off. (#7929 by @mcgrapeng)
> - The Pi extension now honors `CLAUDE_MEM_SESSION_START_INCLUDE_ALL_SOURCES`. With it on, a Pi session starts with memories recorded in your other tools too, as Claude Code, OpenCode and OMP already did. (#7929 by @mcgrapeng)
> **Providers and sync**
> - New Sidehop preset for the OpenAI-compatible provider. The guide notes that Sidehop passes requests on to other model companies, some of which may keep request content under their own terms. (by @hotairbag)
> - An IPv6 address only counts as a private local server, which needs no API key, when its whole first group matches a private prefix. (#7875 by @xqnode)
> …

### [v17.20.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.1)
<sub>2026-12-23 · today</sub>

> **Search Claude-Mem before looking elsewhere**
> - **Start with past work, even for an ordinary lookup.** Claude-Mem now asks connected agents to check memory before searching code, files, apps, the web or another memory system. Agents review the index, check the timeline around relevant hits and read only selected records. They can continue if memory is unavailable or has no relevant hits, and should verify current facts against live sources. (#7805)
> - **Carry the rule across agents.** Shared MCP instructions, native integrations and the copy-paste setup prompts include the same search order. Existing settings for MCP memory guidance and user-edited Antigravity rules are preserved. This is guidance for the host agent. It does not block host tools.

### [v17.20.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.0)
<sub>2026-12-23 · today</sub>

> **Top of mind: your standing rules, checked on every prompt**
> - **Mark a rule or a tool once, and Claude-Mem brings it up when it fits.** Top of mind is a short ranked list of the rules you keep repeating and the tools you name for a job. Before each prompt, Claude-Mem asks your memory model one quick question, "does anything here apply to this prompt?", and adds only the lines that fit, or nothing. If the check fails or runs out of time, the prompt goes through unchanged. With nothing marked, no model call is made. (#7724)
> - **Agents can read and mark the list.** Two new MCP tools, `top_of_mind` and `top_of_mind_mark`, and a new `top-of-mind` skill. An item rises when it is marked, repeated or opened, drops when it is corrected, and fades with time. (#7724)
> - **The same list on every computer.** Top of mind travels through Cloud Sync alongside your synced to-do lists, and reaches the Claude Cowork plugin through cmem.ai. To turn the per-prompt check off, set `CLAUDE_MEM_TOP_OF_MIND` to `false`. (#7724)
> - **Older computers are left alone.** Computers on earlier versions never receive these rows, so they never show up there as to-dos. cmem.ai, the self-hosted sync API and the self-hosted sync hub all hold them back, and a computer that upgrades catches up once on its own. (#7724, #7732)
> - A top-of-mind check stops as soon as the prompt that asked for it is gone or out of time, instead of running on in the background. (#7760 by @VIOLETee0)
> …

### [v17.19.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.19.0)
<sub>2026-12-23 · yesterday</sub>

> **Your secrets stay out of memory**
> - **Recognized secrets are now redacted by default.** API keys, tokens and private keys that claude-mem recognizes are removed before notes and logs are written. To go back, set `CLAUDE_MEM_REDACT_ENABLED` to `false`. (#7650 by @DeryFerd)
> - Commands that print a bare credential, such as reading a Kubernetes secret, have their output left out of memory. (#7698 by @vinirib)
> - Pages from other local sites can no longer read My Work, setup or TeamBrain data from the worker. (#7638 by @DeryFerd, #7670 by @dark13b)
> **Codex settings are safe during install**
> - Installing claude-mem for Codex no longer deletes unrelated settings that sit below the old `mcp-search` server in `config.toml`. (#7710 by @MaxUaLLM)
> …

### [v17.18.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.1)
<sub>2026-12-21 · 2d ago</sub>

> **Memory capture reliability**
> - `npx claude-mem doctor` now distinguishes intentionally disabled capture from a refused observer login, even when the worker answers health checks. It gives targeted repair advice without printing the provider response. (#7640)
> - Session startup skips a redundant probe when the worker version already matches and readiness is confirmed. This leaves more time for the first prompt to reach the worker. (#7641)
> - Claude stream authentication refusals now use the existing access-failure handling and cooldown. This keeps the session available for fresh work after access is restored. (#7642)
> - Observer setup failures now point to the correct dependency, including an unavailable working directory. Existing opt-in aggregate error reports distinguish failed starts from inference attempts. (#7643)
> If sessions appear without observations, run `npx claude-mem doctor`, resolve any reported setup or access issue, then try a new session. This patch does not re-enable disabled capture or replay missed activity.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [perf(git): dedupe stamped commit shas before the UNION sort (#7944)](https://github.com/thedotmack/claude-mem/commit/0e0672ab62b48767fd6e0329e2814f27887b8e1b) | nanami7777777 |
| 2026-12-24 | [fix(cowork): strip a private region whole when it holds another one (…](https://github.com/thedotmack/claude-mem/commit/052dd7dc166a115e21a432f3f9768d91035fc968) | Aashutosh-Mahajan |
| 2026-12-24 | [fix(import): leave out the replies to a private prompt (#7940)](https://github.com/thedotmack/claude-mem/commit/2929e0cd79af2a3c94db3d334f05658bdba58303) | tanmaythanvi |
| 2026-12-24 | [fix(worker): keep the Claude credential profile out of HTTP writes (#…](https://github.com/thedotmack/claude-mem/commit/7df7db32e0cf717b07649f001faf1cbe032c488c) | mcgrapeng |
| 2026-12-24 | [feat(provider): add a Flatkey preset for the openai-compatible provid…](https://github.com/thedotmack/claude-mem/commit/378eca9949506ff2483e3b1d908fc21dedcf908f) | AM-young-fun |
| 2026-12-24 | [fix(worker): strictly parse origin and host URLs in origin-policy (#7…](https://github.com/thedotmack/claude-mem/commit/f96dafa780424def70c7aafe980d488247b63cda) | xqnode |
| 2026-12-24 | [ci: skip the unused CUDA download in every Linux job (#7941)](https://github.com/thedotmack/claude-mem/commit/a7d5feb92fae2c16c9c3ff4b93e9d47eb6ac931c) | Aashutosh-Mahajan |
| 2026-12-24 | [fix(owner-goals): send local worker requests past HTTP_PROXY (#7933)](https://github.com/thedotmack/claude-mem/commit/b5e9a8fe1fc8f9e444fbafa42f597b1ec3ff1e86) | Aashutosh-Mahajan |
| 2026-12-24 | [fix(screenpipe): save when the worker listens on every address (#7934)](https://github.com/thedotmack/claude-mem/commit/4c7e939ec852d2eb1eaf82b0166c13f1663ea6c2) | Aashutosh-Mahajan |
| 2026-12-24 | [fix(hermes): reach a worker that listens on every address on Windows …](https://github.com/thedotmack/claude-mem/commit/6ca71547f8147ba013cc0d1e71ea9c1529dfafae) | Aashutosh-Mahajan |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
