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
| 🐞 **Open issues + PRs** | [38](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 97% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 405.8 MB |
| 🌐 **Website** | http://openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · today</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 3d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 9d ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 11d ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

### [rust-v0.0.61](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.61) — Open Interpreter 0.0.61
<sub>2026-11-11 · 26d ago</sub>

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
| 2026-12-07 | [Merge pull request #2037 from openinterpreter/interpreterwork/release…](https://github.com/openinterpreter/openinterpreter/commit/cc09c2e27612fd23e3247d7e390d53a3a4bcb4d9) | interpreterwork-automation[bot] |
| 2026-12-07 | [Merge main into the 0.0.71 release branch](https://github.com/openinterpreter/openinterpreter/commit/e26c39584f5d004c782766f1521823f60078b240) | interpreterwork |
| 2026-12-07 | [Merge pull request #2035 from openinterpreter/interpreterwork/llama-s…](https://github.com/openinterpreter/openinterpreter/commit/5e53766bd6b57336ad294af674c531f763d9f5a5) | interpreterwork-automation[bot] |
| 2026-12-07 | [Clarify 0.0.71 model and archive availability](https://github.com/openinterpreter/openinterpreter/commit/7b02d81184306e1a190589845762caebd48a0f59) | interpreterwork |
| 2026-12-07 | [Merge current main for Open Interpreter 0.0.71](https://github.com/openinterpreter/openinterpreter/commit/b3a0f51801d297d472fd58cb3fb4b2156da6241a) | interpreterwork |
| 2026-12-07 | [Merge commit '93af71e732622898d4050e6223203bba955c2187' into interpre…](https://github.com/openinterpreter/openinterpreter/commit/51f7d1a68f43e2d5adb90da295510a531a74c914) | interpreterwork |
| 2026-12-07 | [Merge pull request #2036 from openinterpreter/interpreterwork/codex-c…](https://github.com/openinterpreter/openinterpreter/commit/93af71e732622898d4050e6223203bba955c2187) | interpreterwork-automation[bot] |
| 2026-12-07 | [Prepare Open Interpreter 0.0.71 release](https://github.com/openinterpreter/openinterpreter/commit/3bc076e51c3fe3c01f058c466210639d23eeca01) | interpreterwork |
| 2026-12-07 | [Validate Codex 0.166 model compatibility profile for OIX](https://github.com/openinterpreter/openinterpreter/commit/f2bc04c927b0a8773b2cd8b20288f667dd30de2c) | interpreterwork |
| 2026-12-06 | [Verify Windows ARM64 server feature probes](https://github.com/openinterpreter/openinterpreter/commit/9448486d45a5967528b1348f160c692ca74da8d1) | interpreterwork |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
