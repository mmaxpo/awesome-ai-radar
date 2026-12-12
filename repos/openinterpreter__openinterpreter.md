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
| ⭐ **Stars** | 69.1k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [40](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 98% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 429.0 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · 5d ago</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 8d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 14d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 16d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 1mo ago</sub>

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
| 2026-12-12 | [Merge pull request #2059 from openinterpreter/interpreterwork/codex-m…](https://github.com/openinterpreter/openinterpreter/commit/0f082b0a87be9c402ce38aaaf0ba19424987af7e) | interpreterwork-automation[bot] |
| 2026-12-12 | [Merge official Codex main and update the model discovery compatibilit…](https://github.com/openinterpreter/openinterpreter/commit/9d906a4a88f48352160024d51a40df0b73ef04f2) | interpreterwork |
| 2026-12-12 | [Merge pull request #2058 from openinterpreter/interpreterwork/codex-m…](https://github.com/openinterpreter/openinterpreter/commit/ee54f7a60c0023503ad46ae4befff122640b9515) | interpreterwork-automation[bot] |
| 2026-12-12 | [Build sandboxed V8 with Bazel for Cargo builds of the Code Mode host …](https://github.com/openinterpreter/openinterpreter/commit/640a5d9e2442628656617620ff45059c2c2aacc2) | seanh-oai |
| 2026-12-12 | [Merge verified Codex main 5b90b8b9](https://github.com/openinterpreter/openinterpreter/commit/100720d4e7f57b419b3739cb5eeed7a1bdab1b86) | interpreterwork |
| 2026-12-12 | [Select TUI model defaults by plan and honor upgrade opt-outs (#67380)](https://github.com/openinterpreter/openinterpreter/commit/cc02805fc5bdf6690c3aae14678d5785c55909f8) | bc-openai |
| 2026-12-12 | [Offer a thread-only GPT-6.3 Astra trial in the TUI (#67370)](https://github.com/openinterpreter/openinterpreter/commit/2c8b08b2f00536508cef8f4cc494e56ca9ac7f33) | bc-openai |
| 2026-12-12 | [Track visible Cloud threads for Command Center subscriptions (#67365)](https://github.com/openinterpreter/openinterpreter/commit/2855ee11f484195eea3871c8b8382f030b8c88d6) | bc-openai |
| 2026-12-12 | [Keep TUI drafts editable while connecting to Cloud (#67361)](https://github.com/openinterpreter/openinterpreter/commit/9d8d6f85c1c25272d520e23647e5275e0ab99b70) | bc-openai |
| 2026-12-12 | [Page older history on demand for preloaded Cloud threads in the TUI (…](https://github.com/openinterpreter/openinterpreter/commit/befa78fb803307efd5dd7f01d12b435a0da5c390) | bc-openai |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
