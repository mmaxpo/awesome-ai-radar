# ollama/ollama

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ollama/ollama)

> Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Run open models locally with one command |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 188.9k |
| 🍴 **Forks** | 19.3k |
| 🐞 **Open issues + PRs** | [4.9k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 76% · C 17% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 96.3 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.20-rc1](https://github.com/ollama/ollama/releases/tag/v0.40.20-rc1) — v0.40.20 _(pre-release)_
<sub>2026-11-28 · 4d ago</sub>

> **What's Changed**
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19953
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.19...v0.40.20-rc0

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 6d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 9d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

### [v0.40.17](https://github.com/ollama/ollama/releases/tag/v0.40.17)
<sub>2026-11-10 · 22d ago</sub>

> **Inkling 2 Mini**
> [Inkling 2 Mini](https://ollama.com/library/inkling-2-mini) from Thinking Machines is a 26B parameter model with 5.4B active.
> Its looped layers give it more computation per token than its size suggests, and it still fits on a Mac at about 20GB. It handles text and images, tool calls, and thinking, and scores 79.2% on SWE-Bench Verified).
> ```
>   ollama run inkling-2-mini
> ```
> …

### [v0.40.16](https://github.com/ollama/ollama/releases/tag/v0.40.16)
<sub>2026-11-09 · 23d ago</sub>

> **Ripple Preview**
> [Ripple Preview](https://ollama.com/library/ripple-preview) from Ricursive Intelligence is a 65B dense model built for agentic coding.
> ```sh
> ollama run ripple-preview
> ```
> **What's Changed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [app: remove Claude and ChatGPT switches from the macOS menu bar (#20015)](https://github.com/ollama/ollama/commit/bb0a02c2803f90c8cad99d7bf0d03cdbc700ae7c) | jmorganca |
| 2026-12-03 | [Merge pull request #20046 from ollama/gemma4-tool-call-parse-failures](https://github.com/ollama/ollama/commit/0f111826dd6d09d6c69d2e8f937a48b567bd5d1d) | milennalim |
| 2026-12-02 | [Merge main into gemma4-tool-call-parse-failures](https://github.com/ollama/ollama/commit/835c1322c6a44a4850d6667ec4c31474283a94c1) | milennalim |
| 2026-12-02 | [Merge pull request #20105 from ollama/fix/openai-midstream-errors](https://github.com/ollama/ollama/commit/a80c70c30ca724414fbaa6e00bac66b83e9dba6f) | milennalim |
| 2026-12-02 | [Merge pull request #20080 from ollama/refactor/shared-openai-ids](https://github.com/ollama/ollama/commit/f8f043488cd07dc8e3431dd73c4d7d0219cdf7c7) | milennalim |
| 2026-12-02 | [openai: preserve stream errors with empty messages](https://github.com/ollama/ollama/commit/c48c0c0864944fec35d17dde5603877a8cf6de8d) | Anne |
| 2026-12-02 | [fix(openai): emit SSE error frame and [DONE] on mid-stream errors](https://github.com/ollama/ollama/commit/a31008e886426d847ab5caf4b55bbed7cce23055) | DrSkyle |
| 2026-12-02 | [Merge pull request #20063 from ollama/docs/cloud-messages-api-key](https://github.com/ollama/ollama/commit/04d2019c84ff3ddda11b73cfc6c5690afed666ec) | milennalim |
| 2026-12-02 | [openai: remove redundant ID generator comments](https://github.com/ollama/ollama/commit/c841dc4be5732b97b109f27e9d8e95a58737ec85) | milennalim |
| 2026-12-02 | [openai: share response ID generators](https://github.com/ollama/ollama/commit/7496bf595f3bb07a98e6410cb49637fa0b7597bf) | milennalim |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
