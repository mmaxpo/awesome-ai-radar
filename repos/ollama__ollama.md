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
| ⭐ **Stars** | 189.9k |
| 🍴 **Forks** | 19.5k |
| 🐞 **Open issues + PRs** | [5.1k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 16% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 98.3 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.22-rc1](https://github.com/ollama/ollama/releases/tag/v0.40.22-rc1) — v0.40.22 _(pre-release)_
<sub>2026-12-05 · 5d ago</sub>

> **What's Changed**
> * renderers: advertise only Qwen4's reasoning effort levels by @dhiltgen in https://github.com/ollama/ollama/pull/20178
> * inkling2: speed up Inkling 2 Mini on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/20127
> * mlxrunner: persist inactive conversation caches by @dhiltgen in https://github.com/ollama/ollama/pull/19745
> * llm: give EmbeddingGemma 2 images the reference 280-token budget by @jaingaurav in https://github.com/ollama/ollama/pull/20157
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.21...v0.40.22-rc0

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 6d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 11d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 14d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 16d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [MLX, MLX-C: version bump (#20345)](https://github.com/ollama/ollama/commit/f834ac8af859f4a5c5ee637f6ac194c7074e30a4) | dhiltgen |
| 2026-12-10 | [mlxthread: make the QoS tests robust (#20337)](https://github.com/ollama/ollama/commit/b8711601f5ca8d65d88d7678f766a7236b829514) | jaingaurav |
| 2026-12-10 | [api: report incomplete chat and generate streams (#20109)](https://github.com/ollama/ollama/commit/ffc796e2e84ee3f36111d4f2c56c92f432914c19) | milennalim |
| 2026-12-10 | [mlxrunner: disable TF32 in gemma4embedding and lfm3audio tests (#20338)](https://github.com/ollama/ollama/commit/7db4c9e2f9b3814f2e9871a27887fa4cf4d28ff7) | jaingaurav |
| 2026-12-10 | [mlx: fall back when a Metal tensor-op kernel fails to build (#20280)](https://github.com/ollama/ollama/commit/f88ff80dc2af1c975cea5e77cd00d9e64f246ebb) | jaingaurav |
| 2026-12-10 | [mlx: handle DeepSeek developer messages and mmap pressure (#20331)](https://github.com/ollama/ollama/commit/aae8c4104084e4672a17e99f141702a94bbbe6a0) | dhiltgen |
| 2026-12-09 | [Merge pull request #20146 from ollama/docs_web_search_update](https://github.com/ollama/ollama/commit/852694dfbb5fdb7de79c57aca72334c36a5cde86) | anra8571 |
| 2026-12-09 | [api: preserve read errors for cut-off stream records (#20330)](https://github.com/ollama/ollama/commit/08781b419a27730ee0e8ea9d3d1534c0b3598051) | hoyyeva |
| 2026-12-09 | [mlx, inkling2, dflash: decline kernels that have no fallback (#20329)](https://github.com/ollama/ollama/commit/889706ac17f8284083d83dedd5fbc919d911ac2e) | jaingaurav |
| 2026-12-09 | [add sm103 to windows x64 (#20328)](https://github.com/ollama/ollama/commit/423b3e631ba4ae0d3915ec652e7569a5ec69e4e0) | sarahwu185 |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
