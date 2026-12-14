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
| 🐞 **Open issues + PRs** | [657](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 984.2 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0)
<sub>2026-12-10 · 4d ago</sub>

> **🐛 **Bug Fixes****
> - Deliver subdirectory hints in tool results to preserve the prompt cache [#14144](https://github.com/aaif-goose/goose/pull/14144)
> - Avoid reloading ancestor hints [#13223](https://github.com/aaif-goose/goose/pull/13223)
> - Default to Claude Sonnet 5.5 for Anthropic provider [#14126](https://github.com/aaif-goose/goose/pull/14126)
> - Preserve reasoning item id in ThinkingContentBlock and replay [#13683](https://github.com/aaif-goose/goose/pull/13683)
> - Omit description field when MCP tool has no description [#14079](https://github.com/aaif-goose/goose/pull/14079)
> …

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 10d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 18d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 19d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 24d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(compaction): remove all tool responses for odd counts in filter_t…](https://github.com/aaif-goose/goose/commit/6c4ab23bb97632e3a166c87c98bfd5fdb9c194a8) | xiaoyuCR7 |
| 2026-12-11 | [fix(chatgpt_codex): support GPT-6.3 Astra (#14212)](https://github.com/aaif-goose/goose/commit/b87aff279222ebf269f228651120043023c749bf) | filipkujawa |
| 2026-12-11 | [fix(desktop): keep the directory hint off the chat input (#14029)](https://github.com/aaif-goose/goose/commit/69c60d3ab9ee847acb4c61d7dabcff13b1503b4a) | TheSeydiCharyyev |
| 2026-12-11 | [fix(docs): repair the goose Docker tutorial setup (#13948)](https://github.com/aaif-goose/goose/commit/a8041fb15954f1103e1684aec21830a1b018da33) | 0204zll |
| 2026-12-11 | [fix(windows): prevent inherited pipes in shell cleanup tests (#13953)](https://github.com/aaif-goose/goose/commit/24f442d486b0d574f5dc5220d6eac1765166a184) | 0204zll |
| 2026-12-11 | [docs(oi-kit): explain unclaimed tool call handling (#14040)](https://github.com/aaif-goose/goose/commit/6a4f20cb5a622dc6dc9f859fe5b57fdf008922ff) | Abhijay007 |
| 2026-12-11 | [fix(desktop): show a steered message once when queuedSteer arrives be…](https://github.com/aaif-goose/goose/commit/a560b038aa073b4c4145d1081425c212f6303ab0) | yixuanzhong |
| 2026-12-11 | [fix(desktop): require a standalone dictation send command (#14020)](https://github.com/aaif-goose/goose/commit/22c507fdc0944e7c5ca2a0e9b6f3e9dc7fe8d0fe) | Abhijay007 |
| 2026-12-11 | [fix(skills): skip hidden directories during discovery (#13992)](https://github.com/aaif-goose/goose/commit/b2e4a92adf929ba98af3a4092ef0c175ee0b7bb8) | Abhijay007 |
| 2026-12-11 | [fix(oi-kit): key thinking cleanup and session resume on provider and …](https://github.com/aaif-goose/goose/commit/a71991cfa16751de4f583635ac94649cb5441ab3) | HusseinSKhazem |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
