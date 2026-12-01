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
| ⭐ **Stars** | 57.2k |
| 🍴 **Forks** | 6.7k |
| 🐞 **Open issues + PRs** | [580](https://github.com/aaif-goose/goose/issues) |
| 💻 **Languages** | Rust 72% · TypeScript 23% · Python 1% · JavaScript 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `mcp` `acp` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2024-08-23 |
| 📦 **Latest release** | [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 981.0 MB |
| 🌐 **Website** | https://goose-docs.ai/ |

## 📦 Recent releases

### [v1.61.1](https://github.com/aaif-goose/goose/releases/tag/v1.61.1)
<sub>2026-11-26 · 5d ago</sub>

> **🐛 **Bug Fixes****
> - Drop tool approval state from imported sessions to prevent automatic tool execution on session load
> - Import sessions with local extensions and goose mode, dropping recipe retry, recipe values, container and provider session IDs
> - Remove recipe template re-rendering on session load and fork
> - Remove dotenv from desktop app to prevent unintended environment variable loading
> **🔧 **Improvements****
> …

### [v1.61.0](https://github.com/aaif-goose/goose/releases/tag/v1.61.0)
<sub>2026-11-25 · 6d ago</sub>

> **✨ Features**
> - Show the provider before the model on the model button [#13491](https://github.com/aaif-goose/goose/pull/13491)
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> - Treat all headers as secret in mcpServers configs over ACP [#13435](https://github.com/aaif-goose/goose/pull/13435)
> - MCP extension operation for goose-agent [#13620](https://github.com/aaif-goose/goose/pull/13620)
> - Import MCP's server.json format into goose config [#11934](https://github.com/aaif-goose/goose/pull/11934)
> …

### [v1.60.2](https://github.com/aaif-goose/goose/releases/tag/v1.60.2)
<sub>2026-11-20 · 11d ago</sub>

> **✨ Features**
> - Gemini 4 Neon added to the model catalog [#13684](https://github.com/aaif-goose/goose/pull/13684)
> **🐛 Bug Fixes**
> - Thinking levels now sent to Gemini 4 and later, including xhigh [#13673](https://github.com/aaif-goose/goose/pull/13673)

### [v1.60.1](https://github.com/aaif-goose/goose/releases/tag/v1.60.1)
<sub>2026-11-18 · 13d ago</sub>

> **🐛 Bug Fixes**
> - Compaction: drop the `<analysis>` scratchpad that Claude models refuse [#13572](https://github.com/aaif-goose/goose/pull/13572)

### [v1.60.0](https://github.com/aaif-goose/goose/releases/tag/v1.60.0)
<sub>2026-11-17 · 14d ago</sub>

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
| 2026-12-01 | [fix(google): handle output token limit stops (#13947)](https://github.com/aaif-goose/goose/commit/8c075f52d5142f95a274ff8e737705682dd3a7dc) | jbg |
| 2026-12-01 | [fix(acp): compare mcp_app_proxy secrets in constant time (#13778)](https://github.com/aaif-goose/goose/commit/f9c5a498baa398c610926d92864e14f714b041a1) | freedom2132 |
| 2026-11-30 | [fix(desktop): prevent startup crash from invalid saved themes (#13925)](https://github.com/aaif-goose/goose/commit/d7c357e31ae53d389abecc2b1204c61bcfab8dbf) | Abhijay007 |
| 2026-11-30 | [feat(providers): add OPENAI_DAYBREAK to send access_programs.cyber (#…](https://github.com/aaif-goose/goose/commit/09f368c9e6f3b6c3b0d450cfd07d04907e28fd9f) | wpfleger96 |
| 2026-11-30 | [feat(acp): report the active run in session info (#12095)](https://github.com/aaif-goose/goose/commit/150d8398e0f0ff5467c07e71e6d767d8420277a1) | ccgauvin94 |
| 2026-11-30 | [Warn when reasoning consumes the output-token budget (#11551)](https://github.com/aaif-goose/goose/commit/3f455b0fc2efdd4caecd926a85ed367890d6c443) | vincenzopalazzo |
| 2026-11-30 | [feat(desktop): show verified elicitation requester (#13922)](https://github.com/aaif-goose/goose/commit/ff2b29d7ef92acdf1d296a024731810410c35f6d) | Abhijay007 |
| 2026-11-30 | [fix(openai): emit buffered tool call on [DONE] (fixes #13785) (#13788)](https://github.com/aaif-goose/goose/commit/61d77abc2ff9e19328e7376b29c541328663cdc1) | four1er |
| 2026-11-26 | [fix(desktop): stop usage-chip tooltip from flickering on hover (#13845)](https://github.com/aaif-goose/goose/commit/c546eaa1cd02696e4cd628e203df51429e158175) | nako-ruru |
| 2026-11-26 | [chore(deps-dev): bump typescript from 5.9.3 to 6.0.3 in /ui (#13796)](https://github.com/aaif-goose/goose/commit/fc176803fc22385d267fddea958cc8cf1b459f28) | dependabot[bot] |

[See all commits ↗](https://github.com/aaif-goose/goose/commits)

## ⬇️ Get it

```bash
git clone https://github.com/aaif-goose/goose.git
```
