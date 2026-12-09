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
| 🍴 **Forks** | 5.9k |
| 🐞 **Open issues + PRs** | [42](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 98% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 419.0 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · 2d ago</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 5d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 11d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 13d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 28d ago</sub>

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
| 2026-12-09 | [Merge pull request #2053 from openinterpreter/interpreterwork/oix-p28…](https://github.com/openinterpreter/openinterpreter/commit/8f2c9e183decffb3934aa7d06099a7a8f06ae6ff) | interpreterwork-automation[bot] |
| 2026-12-09 | [Bind package candidates to the reviewed executable version](https://github.com/openinterpreter/openinterpreter/commit/b97acd663667641d68c085d7c86720d4df29503f) | interpreterwork |
| 2026-12-09 | [Prepare attested Open Interpreter package candidates](https://github.com/openinterpreter/openinterpreter/commit/5e7aa9089a2c12c1f8a5d19eb2bf97b812ac078a) | interpreterwork |
| 2026-12-09 | [Merge pull request #2052 from openinterpreter/interpreterwork/codex-u…](https://github.com/openinterpreter/openinterpreter/commit/aa57958268cda05a86597679020f9d0041eb9ab2) | interpreterwork-automation[bot] |
| 2026-12-09 | [Merge commit 'refs/world/verified-codex-main/90b9cdaa1fb2c4dc87af6f39…](https://github.com/openinterpreter/openinterpreter/commit/271c4e9b760633ab907ea09aa0653661927e8a78) | interpreterwork |
| 2026-12-09 | [Reuse live Cloud threads when switching views in the TUI (#66599)](https://github.com/openinterpreter/openinterpreter/commit/90b9cdaa1fb2c4dc87af6f3924aebf7eed024c1d) | bc-openai |
| 2026-12-09 | [Include steering inputs and attachments in turn metadata (#66597)](https://github.com/openinterpreter/openinterpreter/commit/de9e759d91a715791780695a54a4fcde26c6607a) | btraut-openai |
| 2026-12-09 | [Show installed ChatGPT plugins in Cloud `/plugins` (#66589)](https://github.com/openinterpreter/openinterpreter/commit/a5a21d451a9cbccae5c8221f9ecf7042b8bf7a37) | bc-openai |
| 2026-12-09 | [Add Vim normal-mode bindings for `P`, `X`, and `S` (#66588)](https://github.com/openinterpreter/openinterpreter/commit/c2ac3c5ebd16d5cb9f52b41d2cc8f93153396ef9) | bc-openai |
| 2026-12-09 | [Keep live TUI task views across Command Center switches (#66586)](https://github.com/openinterpreter/openinterpreter/commit/3b6d3cf8583df5eb9360d2c755f973f638308818) | bc-openai |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
