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
| ⭐ **Stars** | 57.7k |
| 🍴 **Forks** | 6.8k |
| 🐞 **Open issues + PRs** | [651](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 984.5 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0)
<sub>2026-12-10 · 5d ago</sub>

> **🐛 **Bug Fixes****
> - Deliver subdirectory hints in tool results to preserve the prompt cache [#14144](https://github.com/aaif-goose/goose/pull/14144)
> - Avoid reloading ancestor hints [#13223](https://github.com/aaif-goose/goose/pull/13223)
> - Default to Claude Sonnet 5.5 for Anthropic provider [#14126](https://github.com/aaif-goose/goose/pull/14126)
> - Preserve reasoning item id in ThinkingContentBlock and replay [#13683](https://github.com/aaif-goose/goose/pull/13683)
> - Omit description field when MCP tool has no description [#14079](https://github.com/aaif-goose/goose/pull/14079)
> …

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 11d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 20d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 21d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 26d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [fix(cli): honor thinking visibility for redacted thinking and termina…](https://github.com/aaif-goose/goose/commit/51fcac77fa0993b2e862105a30ab2322b1a059cd) | murphysean |
| 2026-12-16 | [fix(session): count Claude Code reply usage once per message id on im…](https://github.com/aaif-goose/goose/commit/aef2817a3b4c8262d8eac9ccd93948bebc571a88) | four1er |
| 2026-12-15 | [fix(desktop): give each MCP launcher run its own log file (#13712)](https://github.com/aaif-goose/goose/commit/c9605c738564da7cdf2c4409a01faefa4587a08c) | TheSeydiCharyyev |
| 2026-12-15 | [fix(agent): yield on exhausted empty and thinking recovery (#14016)](https://github.com/aaif-goose/goose/commit/0edbcaf949fb50e480ad13c2231d2d7c98434a4f) | xiaoyuCR7 |
| 2026-12-15 | [chore(release): bump version to 1.64.0 (minor) (#14242)](https://github.com/aaif-goose/goose/commit/829188786f50ea85eaee649454575f85739bf258) | github-actions[bot] |
| 2026-12-15 | [fix(deepseek): send thinking disabled when thinking is off (#14258)](https://github.com/aaif-goose/goose/commit/4c232f09d3515127b11c9a9a772a4a62b505ad8d) | github-actions[bot] |
| 2026-12-15 | [fix(openai): keep encrypted reasoning include after request params (#…](https://github.com/aaif-goose/goose/commit/502761d7e6d7f3ce33e61ef5ae55acb73a9e4690) | antoniodvk |
| 2026-12-15 | [fix(cli): handle self-update on Windows ARM64 (#13949)](https://github.com/aaif-goose/goose/commit/0bef1e406f81076c6ae1ef6b943dc9fa38297350) | 0204zll |
| 2026-12-15 | [fix(google): sign only the first parallel function call (#14013)](https://github.com/aaif-goose/goose/commit/9bcbc7ea28f9d40a4c8856492ed8dfd633440f19) | antoniodvk |
| 2026-12-15 | [fix(code-mode): clarify automatic run invocation (#13951)](https://github.com/aaif-goose/goose/commit/436b38bdb03c628fd058f784dc9d3f2c093e25e0) | 0204zll |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
