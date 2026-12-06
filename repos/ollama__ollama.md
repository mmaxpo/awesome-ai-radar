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
| ⭐ **Stars** | 189.3k |
| 🍴 **Forks** | 19.4k |
| 🐞 **Open issues + PRs** | [5.0k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 77% · C 16% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 97.2 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.22-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.22-rc0) — v0.40.22 _(pre-release)_
<sub>2026-12-05 · today</sub>

> **What's Changed**
> * renderers: advertise only Qwen4's reasoning effort levels by @dhiltgen in https://github.com/ollama/ollama/pull/20178
> * inkling2: speed up Inkling 2 Mini on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/20127
> * mlxrunner: persist inactive conversation caches by @dhiltgen in https://github.com/ollama/ollama/pull/19745
> * llm: give EmbeddingGemma 2 images the reference 280-token budget by @jaingaurav in https://github.com/ollama/ollama/pull/20157
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.21...v0.40.22-rc0

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 2d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 7d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 9d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 12d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [llm: give EmbeddingGemma 2 images the reference 280-token budget (#20…](https://github.com/ollama/ollama/commit/5823000cfc7ce4f4d30b291503eeedd0441a9510) | jaingaurav |
| 2026-12-04 | [mlxrunner: persist inactive conversation caches (#19745)](https://github.com/ollama/ollama/commit/34806436b3d9a7fc0772526eef073535a299bc2e) | dhiltgen |
| 2026-12-04 | [inkling2: speed up Inkling 2 Mini on Metal (#20127)](https://github.com/ollama/ollama/commit/0171099db251312e8f9c169d8acee51194338439) | dhiltgen |
| 2026-12-04 | [renderers: advertise only Qwen4's reasoning effort levels (#20178)](https://github.com/ollama/ollama/commit/6565c9fc813a994934bc003be9a312d3e4b25e0f) | dhiltgen |
| 2026-12-04 | [llama.cpp: version bump b12973 (#20145)](https://github.com/ollama/ollama/commit/e0e730131950d51c7a75b4381237212d9d1652e1) | dhiltgen |
| 2026-12-04 | [New model (#20144)](https://github.com/ollama/ollama/commit/5b221ce2b025a60c8cd7f5ac511792c3e1379615) | dhiltgen |
| 2026-12-03 | [add sm120 to preset (#20138)](https://github.com/ollama/ollama/commit/e4db7510a115b712fc4142fc57b72262e825a048) | sarahwu185 |
| 2026-12-03 | [docs: document licenses field in show api (#20125)](https://github.com/ollama/ollama/commit/cee14658c8cf689700de647ed8e23359bc3248eb) | mintlify[bot] |
| 2026-12-03 | [int: log thinking on failure (#20133)](https://github.com/ollama/ollama/commit/6d9b5e76be094a2c85afe29a4da29bed4cc2b20b) | dhiltgen |
| 2026-12-03 | [server: add molmo3 grounding support (#20131)](https://github.com/ollama/ollama/commit/641fe1b18fbf6187c1ad88c72637747ed91c0c01) | pdevine |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
