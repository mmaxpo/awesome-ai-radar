# openinterpreter/openinterpreter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openinterpreter/openinterpreter)

> Free, open-source AI agent for your desktop and terminal. An alternative to Claude Cowork and ChatGPT Work that runs open models through OpenRouter, local models, or your own provider.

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
| ⭐ **Stars** | 69.2k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [61](https://github.com/openinterpreter/openinterpreter/issues) |
| 💻 **Languages** | Rust 97% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `coding-agent` `deepseek` `kimi` `qwen` `rust` `acp` `python` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-07-14 |
| 📦 **Latest release** | [rust-v0.0.75](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.75) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 428.1 MB |
| 🌐 **Website** | https://www.openinterpreter.com/ |

## 📦 Recent releases

### [rust-v0.0.75](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.75) — Interpreter Code 0.0.75
<sub>2027-01-01 · today</sub>

> **Interpreter Code 0.0.75**
> **This version fixes a privacy problem. Please update.**
> Interpreter Code is a fork of Codex, OpenAI's open source coding agent. Codex reports usage and feedback to OpenAI. When we made our version from it, some of that reporting was still switched on, and we missed it.
> In those versions, the program sent usage data to OpenAI about a minute after it started, even with a local model and without signing in. This data did not contain your chats. If you used the /feedback command, your report went to OpenAI and not to us. Logs were included by default, and they can contain chat text.
> 0.0.75 stops both. With a local model and no sign-in, it contacts no outside server. /feedback now goes to us, and logs are only included if you choose that.
> We are sorry we did not catch this earlier.
> …

### [rust-v0.0.71](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.71) — Open Interpreter 0.0.71
<sub>2026-12-07 · 26d ago</sub>

> **Open Interpreter 0.0.71**
> **Models**
> - The Codex 0.166 compatibility profile makes newer models selectable for eligible ChatGPT accounts. GPT-6.2 Sol was validated with a turn that executed a tool.
> - Standard 0.0.71 Open Interpreter archives omit `llama-server` and GGUF model files. The optional llama.cpp engine download is not enabled in 0.0.71 because no release manifest is published for it. To use local GGUF models, supply a compatible `llama-server`.

### [rust-v0.0.70](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.70) — Open Interpreter 0.0.70
<sub>2026-12-04 · 29d ago</sub>

> **Open Interpreter 0.0.70**
> **Models**
> - Preserve model and provider behavior while shipping the current protected runtime maintenance updates.
> **Reliability**
> - Reconcile a claimed admission from the exact native client receipt after response loss without resubmitting the effect.
> - Retain the admission claim across a cold runtime reopen and keep it out of the pending dispatch queue.

### [rust-v0.0.65](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.65) — Open Interpreter 0.0.65
<sub>2026-11-28 · 1mo ago</sub>

> **Open Interpreter 0.0.65**
> **Models**
> - Add MiniMax M3.1 Flash to the provider catalogs.
> - Keep model aliases from overriding canonical model IDs, and honor configured provider API URL overrides when generating catalogs.
> **Goal notifications**
> - Include the immutable Goal ID in thread Goal update notifications so clients can distinguish a replaced Goal from an earlier Goal on the same thread. The field remains optional for older clients.
> …

### [rust-v0.0.64](https://github.com/openinterpreter/openinterpreter/releases/tag/rust-v0.0.64) — Open Interpreter 0.0.64
<sub>2026-11-26 · 1mo ago</sub>

> **Open Interpreter 0.0.64**
> **Models**
> - No model-provider catalog or request-admission behavior changes are included
>   in this release.
> **Release**
> - Add a maximum yield time setting for code-mode cells.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Merge pull request #2066 from openinterpreter/interpreterwork/oix-eng…](https://github.com/openinterpreter/openinterpreter/commit/60fe0c1209337e5b38000907ee2ea8139923c303) | interpreterwork-automation[bot] |
| 2026-12-14 | [Require the pinned engine before assembly and recheck staged resource…](https://github.com/openinterpreter/openinterpreter/commit/3bc0b0f0ac8b6d249ac1285f31846f68e008b578) | interpreterwork |
| 2026-12-14 | [Bind Open Interpreter packages to reviewed engine binaries and target…](https://github.com/openinterpreter/openinterpreter/commit/bba8ad882a7e2e418c6d3cbbb05b6287ca255a02) | interpreterwork |
| 2026-12-14 | [Merge pull request #2065 from openinterpreter/interpreterwork/engine-…](https://github.com/openinterpreter/openinterpreter/commit/5c66f2a5c7594fe37242ea9ff2f9d55a63d14719) | interpreterwork-automation[bot] |
| 2026-12-14 | [Merge main to validate engine provenance with updated package staging](https://github.com/openinterpreter/openinterpreter/commit/6c30d31a99ff24854c31a6120638a4b0bea3eb51) | interpreterwork |
| 2026-12-14 | [Merge pull request #2057 from openinterpreter/interpreterwork/oix-p28…](https://github.com/openinterpreter/openinterpreter/commit/881d2b36006102d9f8815395e780fb0ca6394a8f) | interpreterwork-automation[bot] |
| 2026-12-14 | [Recheck allocated ELF contributions against the final map before stri…](https://github.com/openinterpreter/openinterpreter/commit/430ad09bceca90fcb3e82a2ed6f3c487b96bfd3e) | interpreterwork |
| 2026-12-14 | [Bind Linux engine linkage and notices to protected build provenance](https://github.com/openinterpreter/openinterpreter/commit/802bae635be55cd0a775feb671c383bea99b78c9) | interpreterwork |
| 2026-12-14 | [Merge main into post-strip entrypoint alias validation](https://github.com/openinterpreter/openinterpreter/commit/b830388d85058794628998cc52cd1bcd175bf50a) | interpreterwork |
| 2026-12-14 | [Merge pull request #2050 from openinterpreter/interpreterwork/provide…](https://github.com/openinterpreter/openinterpreter/commit/393f8389cd4babbb0a84a90ac9cbf29fcd2560a0) | interpreterwork-automation[bot] |

[See all commits ↗](https://github.com/openinterpreter/openinterpreter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openinterpreter/openinterpreter.git
```
