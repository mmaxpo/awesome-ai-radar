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
| 🐞 **Open issues + PRs** | [610](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.64.0](https://github.com/aaif-goose/goose/releases/tag/v1.64.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 986.2 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.64.0](https://github.com/aaif-goose/goose/releases/tag/v1.64.0)
<sub>2026-12-17 · today</sub>

> **✨ Features**
> - Pass the tool result and the error to PostToolUse hooks [#13624](https://github.com/aaif-goose/goose/pull/13624)
> - One provider list backed by the models.dev catalog [#14122](https://github.com/aaif-goose/goose/pull/14122)
> **🐛 Bug Fixes**
> - Deepseek: send thinking disabled when thinking is off [#14258](https://github.com/aaif-goose/goose/pull/14258)
> - OpenAI: keep encrypted reasoning include after request params [#14014](https://github.com/aaif-goose/goose/pull/14014)
> …

### [v1.63.0](https://github.com/aaif-goose/goose/releases/tag/v1.63.0)
<sub>2026-12-10 · 7d ago</sub>

> **🐛 **Bug Fixes****
> - Deliver subdirectory hints in tool results to preserve the prompt cache [#14144](https://github.com/aaif-goose/goose/pull/14144)
> - Avoid reloading ancestor hints [#13223](https://github.com/aaif-goose/goose/pull/13223)
> - Default to Claude Sonnet 5.5 for Anthropic provider [#14126](https://github.com/aaif-goose/goose/pull/14126)
> - Preserve reasoning item id in ThinkingContentBlock and replay [#13683](https://github.com/aaif-goose/goose/pull/13683)
> - Omit description field when MCP tool has no description [#14079](https://github.com/aaif-goose/goose/pull/14079)
> …

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 13d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 22d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 23d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [feat(providers): use native ACP for Cursor Agent (#14336)](https://github.com/aaif-goose/goose/commit/99c56969385554571924b911f1fff135955a9480) | DOsinga |
| 2026-12-17 | [upgrade hf crates (#14335)](https://github.com/aaif-goose/goose/commit/a01ae3bfea981d41203661bf0b06c0e9440e2ad5) | jamadeo |
| 2026-12-17 | [fix(providers): identify goose with a User-Agent on provider requests…](https://github.com/aaif-goose/goose/commit/2ed11161f96c82377ace80a646222e2fbb6beb69) | TheSeydiCharyyev |
| 2026-12-17 | [feat(providers): let custom provider auth configure its header (#14223)](https://github.com/aaif-goose/goose/commit/f942d1521303ffae1478c68aafb46ec65877481f) | jramnani |
| 2026-12-17 | [fix(desktop): limit chat content width (#14318)](https://github.com/aaif-goose/goose/commit/afe4c557a42b8fc4cfd1988144942cc92439556c) | vedantvijay |
| 2026-12-17 | [fix(desktop): skip Windows shims and PATH change in unpackaged builds…](https://github.com/aaif-goose/goose/commit/842600edf002d35c5368fbfd2796b87a6067d190) | MohitGoyal09 |
| 2026-12-17 | [fix(desktop): add a dark variant of the macOS app icon (#14322)](https://github.com/aaif-goose/goose/commit/6befe015c6ce16ade09f723b532b454d30fbf19f) | SogoKato |
| 2026-12-17 | [refactor(providers): replace hardcoded model lists and defaults with …](https://github.com/aaif-goose/goose/commit/226be8123a8a63535189bd543d1c6b056ec495b5) | jamadeo |
| 2026-12-17 | [fix(google): emit placeholder functionCall for unparseable tool calls…](https://github.com/aaif-goose/goose/commit/0f3b222856d6545cdd719181dfa7f0e67e91bc38) | zeroslope |
| 2026-12-17 | [docs(acp): note that MCP Apps don't render with claude-acp (#14301)](https://github.com/aaif-goose/goose/commit/7d25eb3b7c2a9ca1b65598950e5475281aa2edb2) | TheSeydiCharyyev |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
