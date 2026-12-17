# aaif-goose/goose

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/aaif-goose/goose)

> an open source, extensible AI agent that goes beyond code suggestions - install, execute, edit, and test with any LLM

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Extensible open-source agent that installs, runs, edits and tests code |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 57.8k |
| 🍴 **Forks** | 6.8k |
| 🐞 **Open issues + PRs** | [621](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 985.2 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0)
<sub>2026-12-10 · 6d ago</sub>

> **🐛 **Bug Fixes****
> - Deliver subdirectory hints in tool results to preserve the prompt cache [#14144](https://github.com/aaif-goose/goose/pull/14144)
> - Avoid reloading ancestor hints [#13223](https://github.com/aaif-goose/goose/pull/13223)
> - Default to Claude Sonnet 5.5 for Anthropic provider [#14126](https://github.com/aaif-goose/goose/pull/14126)
> - Preserve reasoning item id in ThinkingContentBlock and replay [#13683](https://github.com/aaif-goose/goose/pull/13683)
> - Omit description field when MCP tool has no description [#14079](https://github.com/aaif-goose/goose/pull/14079)
> …

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 12d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 21d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 22d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 27d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [fix(config): use unique temp files and per-file lock to eliminate con…](https://github.com/aaif-goose/goose/commit/b7ebec539f664140a479a95fd3ad21945714233a) | Abhijay007 |
| 2026-12-17 | [fix(providers): read OpenAI-compatible context windows from /v1/model…](https://github.com/aaif-goose/goose/commit/e22b156db69b04e136b7eae2b53b39d89ed71417) | vincenzopalazzo |
| 2026-12-17 | [fix(tools): bind write approval to the resolved destination (#13987)](https://github.com/aaif-goose/goose/commit/4aab66deb80f98b2bb6fd2a9ee481c0fce9c30d9) | Abhijay007 |
| 2026-12-17 | [feat(desktop): test MCP extension connections before saving (#14000)](https://github.com/aaif-goose/goose/commit/8ac47226c5225c50cf4825b23371a58d5c0bc5f2) | wufei-png |
| 2026-12-17 | [feat(cli): add /rename to rename the current session (#14214)](https://github.com/aaif-goose/goose/commit/e67ae17bd2eabe91e42c51e580971e4f91d3eddb) | TheSeydiCharyyev |
| 2026-12-17 | [feat(desktop): support selecting multiple chat attachments (#13943)](https://github.com/aaif-goose/goose/commit/37fc6a991ae8d2762fdb05460e7904d6cbcfaf4f) | 0204zll |
| 2026-12-17 | [fix(ollama-cloud): preserve images for tagged vision models (#13997)](https://github.com/aaif-goose/goose/commit/f49660aab5f7462298d888cb61b66bb5a3ed0451) | Twiink |
| 2026-12-17 | [fix(responses): return tool errors for invalid arguments and filter i…](https://github.com/aaif-goose/goose/commit/669519ea9f6188b11247c121d61181d984b216b0) | xiaoyuCR7 |
| 2026-12-16 | [fix(databricks_v2): support GPT-6.3 Astra routing, prompt caching, an…](https://github.com/aaif-goose/goose/commit/1d70427b01325493cdbd074a3c1bb4a9e8ac3a24) | filipkujawa |
| 2026-12-16 | [feat: use OpenSSL for native TLS signing (#14263)](https://github.com/aaif-goose/goose/commit/6579377046fe644bc0c36807156d20582ecec32f) | omkarjoshi0304 |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
