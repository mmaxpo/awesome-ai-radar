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
| ⭐ **Stars** | 57.3k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [591](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 73% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 981.7 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 8d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 9d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 13d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

### [v1.60.1](https://github.com/aaif-goose/goose/releases/tag/v1.60.1)
<sub>2026-11-18 · 16d ago</sub>

> **🐛 Bug Fixes**
> - Compaction: drop the `<analysis>` scratchpad that Claude models refuse [#13572](https://github.com/aaif-goose/goose/pull/13572)

### [v1.60.0](https://github.com/aaif-goose/goose/releases/tag/v1.60.0)
<sub>2026-11-17 · 16d ago</sub>

> **✨ Features**
> - SkillOperation and drop the Skills extension [#13574](https://github.com/aaif-goose/goose/pull/13574)
> - Executable commands and SlashCommandOperation in oi-kit [#13533](https://github.com/aaif-goose/goose/pull/13533)
> - Bang command operation in oi-kit [#13535](https://github.com/aaif-goose/goose/pull/13535)
> - Steering operation in oi-kit [#13502](https://github.com/aaif-goose/goose/pull/13502)
> - Dutch (nl) translation [#13240](https://github.com/aaif-goose/goose/pull/13240)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [chore(deps): bump curve25519-dalek and pin-project-lite to fix cargo …](https://github.com/aaif-goose/goose/commit/52b3d71647a196cfc6148759ae94505f42720f76) | michaelneale |
| 2026-12-02 | [fix(providers): drop shut-down Groq models and default to gpt-oss-120…](https://github.com/aaif-goose/goose/commit/60ff58bfce225d74828bf45834d1f8a4e221e67c) | QuantIntellect |
| 2026-12-02 | [fix(shell): cap capture memory in real-time with concurrent drain tas…](https://github.com/aaif-goose/goose/commit/c56d53e53e3ad917f10c23493b83168c5c13113e) | Abhijay007 |
| 2026-12-02 | [feat(desktop): reuse existing window for recipe deep links (#12919)](https://github.com/aaif-goose/goose/commit/b4eda20b2275c3829ad0241d851ce99fa7dd2392) | Abhijay007 |
| 2026-12-02 | [fix(gcp): preserve selected ADC source during refresh (#12105)](https://github.com/aaif-goose/goose/commit/e5bcbf154861e490290f24dbc9e36ae5e39151d8) | jbg |
| 2026-12-02 | [fix(sources): disable project Agent creation and import (#12104)](https://github.com/aaif-goose/goose/commit/a1c256ce403db65342adfe09161ceff22118a16a) | jbg |
| 2026-12-02 | [test(extensions): assert a lease starts its extensions concurrently (…](https://github.com/aaif-goose/goose/commit/009dc1c11c83e7a37c8bcfb192b747bd277821b3) | thisguycodes |
| 2026-12-02 | [fix(autovisualiser): restore the map basemap (#13721)](https://github.com/aaif-goose/goose/commit/cf147c709e7e1c98b14cf4fea4b408c4826fa102) | athoune |
| 2026-12-02 | [feat(docs): add snap installation instructions (#12856)](https://github.com/aaif-goose/goose/commit/f36165ef25bf6915b9861c171c667b2607969d14) | gabelluardo |
| 2026-12-02 | [feat(cli): show verified elicitation requesters (#13926)](https://github.com/aaif-goose/goose/commit/e70309c463fad67f584102b490b605df35033bb2) | Abhijay007 |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
