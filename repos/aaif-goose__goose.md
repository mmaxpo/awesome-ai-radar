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
| ⭐ **Stars** | 57.5k |
| 🍴 **Forks** | 6.8k |
| 🐞 **Open issues + PRs** | [659](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 984.1 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0)
<sub>2026-12-10 · today</sub>

> **🐛 **Bug Fixes****
> - Deliver subdirectory hints in tool results to preserve the prompt cache [#14144](https://github.com/aaif-goose/goose/pull/14144)
> - Avoid reloading ancestor hints [#13223](https://github.com/aaif-goose/goose/pull/13223)
> - Default to Claude Sonnet 5.5 for Anthropic provider [#14126](https://github.com/aaif-goose/goose/pull/14126)
> - Preserve reasoning item id in ThinkingContentBlock and replay [#13683](https://github.com/aaif-goose/goose/pull/13683)
> - Omit description field when MCP tool has no description [#14079](https://github.com/aaif-goose/goose/pull/14079)
> …

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 6d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 14d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 15d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 20d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(docs): restore local documentation search (#13954)](https://github.com/aaif-goose/goose/commit/bcf21779dd7cfaa0ad5bee9c882d8de95044bd2f) | 0204zll |
| 2026-12-10 | [fix(goose-mcp): keep every memory that shares a tag set (#14173)](https://github.com/aaif-goose/goose/commit/e04fe72f40c6f69a412e5007e09a7a2457a0ad53) | MSedgeMC |
| 2026-12-09 | [chore(oi-kit): release v0.1.0-alpha.17 (#13809)](https://github.com/aaif-goose/goose/commit/1e8021b9d08d997240476e260dbf1ffa71e63626) | github-actions[bot] |
| 2026-12-09 | [chore(release): bump version to 1.63.0 (minor) (#14101)](https://github.com/aaif-goose/goose/commit/93805ef5c4746b867010e5bf8d01a3569e21cb82) | github-actions[bot] |
| 2026-12-09 | [fix(hints): deliver subdirectory hints in tool results to preserve th…](https://github.com/aaif-goose/goose/commit/f50f81c3b3cc81b22c2243f969044a784702d6fe) | filipkujawa |
| 2026-12-09 | [Reduce the lean ACP binary size (#14117)](https://github.com/aaif-goose/goose/commit/20a5a9ec57934db486aca430753877676585a998) | jbg |
| 2026-12-09 | [Update rustls and prefer post-quantum key exchange across the workspa…](https://github.com/aaif-goose/goose/commit/6240e3d8874e749020f9c9163a025ce7e1242b9a) | jbg |
| 2026-12-08 | [fix(oi-kit): enable Chrono now feature explicitly (#14124)](https://github.com/aaif-goose/goose/commit/c8a5a0be5097fac530412965dd7a004f34cf2b71) | jamadeo |
| 2026-12-08 | [fix(anthropic): default to Claude Sonnet 5.5 (#14126)](https://github.com/aaif-goose/goose/commit/9cb35ed08b11047936e5ffb9b35197d307a0fad5) | jamadeo |
| 2026-12-08 | [fix(responses): preserve reasoning item id in ThinkingContentBlock an…](https://github.com/aaif-goose/goose/commit/f49f860f4be727bec73925dd2609510da8bdeae0) | tang-ontheway |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
