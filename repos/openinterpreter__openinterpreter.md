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
| 🕒 **Last activity** | 2026-12-09 (yesterday) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 419.1 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · 4d ago</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 7d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 13d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 15d ago</sub>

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
| 2026-12-09 | [Merge pull request #2056 from openinterpreter/interpreterwork/brand-d…](https://github.com/openinterpreter/openinterpreter/commit/95fba1197093e999e29109ed7646ee67fcc5d1ed) | interpreterwork-automation[bot] |
| 2026-12-09 | [Merge protected main into tracked branding update](https://github.com/openinterpreter/openinterpreter/commit/798602897c448be9a1237a6dbb6ec0ec4c8a894b) | interpreterwork |
| 2026-12-09 | [Validate consumed branding inputs for package candidates](https://github.com/openinterpreter/openinterpreter/commit/7511249671ff990af795940cb44429e0038e2eaf) | interpreterwork |
| 2026-12-09 | [Merge pull request #2055 from openinterpreter/interpreterwork/readme-…](https://github.com/openinterpreter/openinterpreter/commit/cae37595ac5927b9d634358054949de8c9efb5bc) | interpreterwork-automation[bot] |
| 2026-12-09 | [Bind candidate builds to the reviewed brand inputs](https://github.com/openinterpreter/openinterpreter/commit/4ae7f510b163daf6fb5bf93b70fa7c97c4c90680) | interpreterwork |
| 2026-12-09 | [Add build-time branding and brand the CLI help and version](https://github.com/openinterpreter/openinterpreter/commit/e77f896cb2ebe909ab03a501785c03cd77a824a7) | interpreterwork |
| 2026-12-09 | [Remove broken README translation links](https://github.com/openinterpreter/openinterpreter/commit/bbff264c5facdce24c84c0372020526752ffc915) | interpreterwork |
| 2026-12-09 | [Merge pull request #2054 from openinterpreter/interpreterwork/oix-p28…](https://github.com/openinterpreter/openinterpreter/commit/687514017d9272416af620513cb7c484c3c4d862) | interpreterwork-automation[bot] |
| 2026-12-09 | [Bind the Open Interpreter package alias to its entrypoint](https://github.com/openinterpreter/openinterpreter/commit/c3ebf89e3368fd9f47bba6718d306676f8caefd5) | interpreterwork |
| 2026-12-09 | [Merge pull request #2053 from openinterpreter/interpreterwork/oix-p28…](https://github.com/openinterpreter/openinterpreter/commit/8f2c9e183decffb3934aa7d06099a7a8f06ae6ff) | interpreterwork-automation[bot] |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
