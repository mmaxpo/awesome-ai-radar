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
| ⭐ **Stars** | 57.4k |
| 🍴 **Forks** | 6.8k |
| 🐞 **Open issues + PRs** | [643](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 982.1 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.62.0](https://github.com/aaif-goose/goose/releases/tag/v1.62.0)
<sub>2026-12-04 · 3d ago</sub>

> **✨ Features**
> - Show verified elicitation requesters in CLI [#13926](https://github.com/aaif-goose/goose/pull/13926)
> - Show verified elicitation requester in desktop [#13922](https://github.com/aaif-goose/goose/pull/13922)
> - Reuse existing window for recipe deep links [#12919](https://github.com/aaif-goose/goose/pull/12919)
> - Report the active run in session info (ACP) [#12095](https://github.com/aaif-goose/goose/pull/12095)
> - Add OPENAI_DAYBREAK to send access_programs.cyber [#13854](https://github.com/aaif-goose/goose/pull/13854)
> …

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 12d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 13d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 18d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

### [v1.60.1](https://github.com/aaif-goose/goose/releases/tag/v1.60.1)
<sub>2026-11-18 · 20d ago</sub>

> **🐛 Bug Fixes**
> - Compaction: drop the `<analysis>` scratchpad that Claude models refuse [#13572](https://github.com/aaif-goose/goose/pull/13572)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(responses): preserve reasoning item id in ThinkingContentBlock an…](https://github.com/aaif-goose/goose/commit/f49f860f4be727bec73925dd2609510da8bdeae0) | tang-ontheway |
| 2026-12-08 | [fix(anthropic): omit description field when MCP tool has no descripti…](https://github.com/aaif-goose/goose/commit/45322b404a2f017c3d78139f672975684fe19b4f) | tang-ontheway |
| 2026-12-07 | [Update serde_json to 1.0.157 (#14099)](https://github.com/aaif-goose/goose/commit/0b4066a83b3cec5893e9faeb66b8982cde0d4cd0) | jbg |
| 2026-12-07 | [fix(hints): avoid reloading ancestor hints (#13223)](https://github.com/aaif-goose/goose/commit/a4a4edd92e170979f97617ec5fcad3357d74b2a4) | DOsinga |
| 2026-12-07 | [docs(allowlist): clarify Desktop-only scope (#13576)](https://github.com/aaif-goose/goose/commit/a8f185a5cfddd3e5ed36f4d66a183512df376dac) | DOsinga |
| 2026-12-04 | [chore(release): bump version to 1.62.0 (minor) (#13929)](https://github.com/aaif-goose/goose/commit/fa09753f35bfbfc42686c79b2f7e59268ceb9e56) | github-actions[bot] |
| 2026-12-03 | [chore(deps): bump curve25519-dalek and pin-project-lite to fix cargo …](https://github.com/aaif-goose/goose/commit/52b3d71647a196cfc6148759ae94505f42720f76) | michaelneale |
| 2026-12-02 | [fix(providers): drop shut-down Groq models and default to gpt-oss-120…](https://github.com/aaif-goose/goose/commit/60ff58bfce225d74828bf45834d1f8a4e221e67c) | QuantIntellect |
| 2026-12-02 | [fix(shell): cap capture memory in real-time with concurrent drain tas…](https://github.com/aaif-goose/goose/commit/c56d53e53e3ad917f10c23493b83168c5c13113e) | Abhijay007 |
| 2026-12-02 | [feat(desktop): reuse existing window for recipe deep links (#12919)](https://github.com/aaif-goose/goose/commit/b4eda20b2275c3829ad0241d851ce99fa7dd2392) | Abhijay007 |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
