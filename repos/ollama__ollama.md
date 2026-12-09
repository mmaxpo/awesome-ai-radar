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
| ⭐ **Stars** | 189.7k |
| 🍴 **Forks** | 19.5k |
| 🐞 **Open issues + PRs** | [5.0k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 77% · C 16% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 98.0 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.22-rc1](https://github.com/ollama/ollama/releases/tag/v0.40.22-rc1) — v0.40.22 _(pre-release)_
<sub>2026-12-05 · 4d ago</sub>

> **What's Changed**
> * renderers: advertise only Qwen4's reasoning effort levels by @dhiltgen in https://github.com/ollama/ollama/pull/20178
> * inkling2: speed up Inkling 2 Mini on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/20127
> * mlxrunner: persist inactive conversation caches by @dhiltgen in https://github.com/ollama/ollama/pull/19745
> * llm: give EmbeddingGemma 2 images the reference 280-token budget by @jaingaurav in https://github.com/ollama/ollama/pull/20157
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.21...v0.40.22-rc0

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 5d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 10d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 13d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 15d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [ci: add automated code review using Ollama cloud models (#20326)](https://github.com/ollama/ollama/commit/6d4c6ada1504f6489e465c5159541621d04f8d9f) | dhiltgen |
| 2026-12-09 | [renderers: accept Qwen4's "off" reasoning effort (#20185)](https://github.com/ollama/ollama/commit/b9b001d4b0c725ffcfb02e5eeae6340bda8d49a0) | dhiltgen |
| 2026-12-09 | [launch: use allocated context for automatic local Claude models (#20132)](https://github.com/ollama/ollama/commit/41c6ae1b05e6586dbf1d6e4ddcec235d24c31564) | hoyyeva |
| 2026-12-09 | [inkling2: two-stage head for up to 32 rows, early submission for up t…](https://github.com/ollama/ollama/commit/c1c091a7784c441213351dad5a4f15ef061bd92d) | jaingaurav |
| 2026-12-09 | [mlxrunner: honor stop sequences (#20051)](https://github.com/ollama/ollama/commit/71716689cea7a39ea61fd0a27d4bb056c65ad001) | jaingaurav |
| 2026-12-08 | [mlx: add DeepSeek V4.1 Flash and host-backed table lifecycle (#19667)](https://github.com/ollama/ollama/commit/a100047a092d862b108006632aa4f0036c920531) | dhiltgen |
| 2026-12-08 | [server: recover panics in pull and push handler goroutines (#20285)](https://github.com/ollama/ollama/commit/3c4ad494acaf91630c300d3c749f8fd26b8e3338) | jaingaurav |
| 2026-12-08 | [MLX, MLX-C: version bump (#20283)](https://github.com/ollama/ollama/commit/f613e3a1b1c2d2331de3c916171889c971f86ccb) | dhiltgen |
| 2026-12-08 | [llama.cpp: version bump b13085 (#20284)](https://github.com/ollama/ollama/commit/95c999cdc73b461de700d5206a1bc9f48f13b5b6) | dhiltgen |
| 2026-12-08 | [server: guard bounds in registry challenge getValue (#19849)](https://github.com/ollama/ollama/commit/9401e8c06cf55ff8b721cc3b35f8412c14673780) | 1solomonwakhungu |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
