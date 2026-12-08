# openinterpreter/openinterpreter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openinterpreter/openinterpreter)

> A coding agent for open models like Kimi K3.1 and GLM 5.3

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | LLM that runs code on your computer to do tasks |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 69.0k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [41](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 98% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 409.2 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · yesterday</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 4d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 10d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 12d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 27d ago</sub>

> **Open Interpreter 0.0.61**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Attest Linux Open Interpreter archives and their checksum manifest in the
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Merge pull request #2043 from openinterpreter/interpreterwork/codex-u…](https://github.com/openinterpreter/openinterpreter/commit/7a61085a57d1ffd527cfeed88e953438f456e40e) | interpreterwork-automation[bot] |
| 2026-12-08 | [Merge Codex upstream at a288a05d](https://github.com/openinterpreter/openinterpreter/commit/eeaa402516befb10434e09a60135757e5f7b9a85) | interpreterwork |
| 2026-12-08 | [Allow loopback HTTP for the gateway base URL (#66319)](https://github.com/openinterpreter/openinterpreter/commit/a288a05db820a4e4fa414141f69f8c1a3902d6b4) | arnavpatidar-OAI |
| 2026-12-08 | [Support launcher-provided MCP named pipes on Windows (#66317)](https://github.com/openinterpreter/openinterpreter/commit/fd7b067b5f953869e75cb57731c2eb39e802bc9e) | charliemarsh-oai |
| 2026-12-08 | [Fix exit resume hints for parent-owned sub-agents (#66316)](https://github.com/openinterpreter/openinterpreter/commit/fc25227dffbd75fe46576caef41a060c25bf310b) | dkovalenko-oai |
| 2026-12-08 | [Streamline consecutive Dot replies in the TUI (#66315)](https://github.com/openinterpreter/openinterpreter/commit/c717c518c50fa5cec8102e44372cb7fdb47ca483) | fcoury-oai |
| 2026-12-08 | [Retain delivered async messages in Guardian review history (#66314)](https://github.com/openinterpreter/openinterpreter/commit/dd9b0cdca7cfc05d12c4b9700e602f7abe8f83b3) | felixxia-oai |
| 2026-12-08 | [Merge pull request #2042 from openinterpreter/interpreterwork/codex-u…](https://github.com/openinterpreter/openinterpreter/commit/25bd2c69dfb4f6018bed270eee3eb19e190e298f) | interpreterwork-automation[bot] |
| 2026-12-08 | [Share local plugin manifest loading across marketplace operations (#6…](https://github.com/openinterpreter/openinterpreter/commit/e1bf98a10c839e1da5e8badc1921c2a9a4bedfbe) | zm-oai |
| 2026-12-08 | [Preserve source paths for image generation inputs (#66311)](https://github.com/openinterpreter/openinterpreter/commit/35ae9bdf40fad5d8c58f449bfa48c3aab0af1613) | sayan-oai |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
