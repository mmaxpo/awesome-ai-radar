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
| ⭐ **Stars** | 188.6k |
| 🍴 **Forks** | 19.3k |
| 🐞 **Open issues + PRs** | [4.9k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 75% · C 17% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 96.0 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.20-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.20-rc0) — v0.40.20 _(pre-release)_
<sub>2026-11-28 · yesterday</sub>

> **What's Changed**
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19953
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.19...v0.40.20-rc0

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 3d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 6d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

### [v0.40.17](https://github.com/ollama/ollama/releases/tag/v0.40.17)
<sub>2026-11-10 · 19d ago</sub>

> **Inkling 2 Mini**
> [Inkling 2 Mini](https://ollama.com/library/inkling-2-mini) from Thinking Machines is a 26B parameter model with 5.4B active.
> Its looped layers give it more computation per token than its size suggests, and it still fits on a Mac at about 20GB. It handles text and images, tool calls, and thinking, and scores 79.2% on SWE-Bench Verified).
> ```
>   ollama run inkling-2-mini
> ```
> …

### [v0.40.16](https://github.com/ollama/ollama/releases/tag/v0.40.16)
<sub>2026-11-09 · 20d ago</sub>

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
| 2026-11-29 | [mlxrunner: keep a chat's restore points unless memory is short (#20012)](https://github.com/ollama/ollama/commit/d0e848237e61ea0b4c2a66f825752103abb12b63) | jmorganca |
| 2026-11-29 | [go: update toolchain and dependencies (#19992)](https://github.com/ollama/ollama/commit/05414188a752f26d61d5303fce5846fcdd4bc894) | pdevine |
| 2026-11-27 | [bump llama-server (#19953)](https://github.com/ollama/ollama/commit/d227b7e210b569e9e01c6b4b0c40748e73dcd01a) | pdevine |
| 2026-11-26 | [bump llama-server (#19917)](https://github.com/ollama/ollama/commit/8ae8acb81afba9c3c67adf08190964eb7d1207ef) | pdevine |
| 2026-11-26 | [mlxrunner: compact Engram history buffers (#19913)](https://github.com/ollama/ollama/commit/b207a5a319ba8bd21d5ca607cfb460b46ad6f946) | pdevine |
| 2026-11-25 | [inkling2: faster short histories, draft proposals and conv snapshots …](https://github.com/ollama/ollama/commit/784dd544291825e8f5f064672dc2bd7f4d9345ed) | dhiltgen |
| 2026-11-24 | [inkling2: faster Metal decode, prefill and draft rounds (#19843)](https://github.com/ollama/ollama/commit/924cc286cc592f49c481fa84e15fa60dbc75989e) | dhiltgen |
| 2026-11-24 | [llama.cpp: version bump b12651 + remove jetpack5 support (#19865)](https://github.com/ollama/ollama/commit/900e1469fbb8c78ac9be0b22e2ccf77927195eec) | pdevine |
| 2026-11-22 | [mlxrunner: share tensor helpers and model setup across architectures …](https://github.com/ollama/ollama/commit/318ee284aa3b5558de57efefff730ea33c4a9bef) | jaingaurav |
| 2026-11-21 | [mlx: fuse Inkling residual mixing on Metal (#19808)](https://github.com/ollama/ollama/commit/2bd4d6aabdf4caa39e7095e201dcda4cc1a3a406) | dhiltgen |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
