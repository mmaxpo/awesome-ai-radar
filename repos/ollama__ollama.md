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
| ⭐ **Stars** | 189.0k |
| 🍴 **Forks** | 19.4k |
| 🐞 **Open issues + PRs** | [4.9k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 76% · C 17% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 96.6 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · today</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 5d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 7d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 10d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

### [v0.40.17](https://github.com/ollama/ollama/releases/tag/v0.40.17)
<sub>2026-11-10 · 23d ago</sub>

> **Inkling 2 Mini**
> [Inkling 2 Mini](https://ollama.com/library/inkling-2-mini) from Thinking Machines is a 26B parameter model with 5.4B active.
> Its looped layers give it more computation per token than its size suggests, and it still fits on a Mac at about 20GB. It handles text and images, tool calls, and thinking, and scores 79.2% on SWE-Bench Verified).
> ```
>   ollama run inkling-2-mini
> ```
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [llama.cpp: version bump b12973 (#20145)](https://github.com/ollama/ollama/commit/e0e730131950d51c7a75b4381237212d9d1652e1) | dhiltgen |
| 2026-12-04 | [New model (#20144)](https://github.com/ollama/ollama/commit/5b221ce2b025a60c8cd7f5ac511792c3e1379615) | dhiltgen |
| 2026-12-03 | [add sm120 to preset (#20138)](https://github.com/ollama/ollama/commit/e4db7510a115b712fc4142fc57b72262e825a048) | sarahwu185 |
| 2026-12-03 | [docs: document licenses field in show api (#20125)](https://github.com/ollama/ollama/commit/cee14658c8cf689700de647ed8e23359bc3248eb) | mintlify[bot] |
| 2026-12-03 | [int: log thinking on failure (#20133)](https://github.com/ollama/ollama/commit/6d9b5e76be094a2c85afe29a4da29bed4cc2b20b) | dhiltgen |
| 2026-12-03 | [server: add molmo3 grounding support (#20131)](https://github.com/ollama/ollama/commit/641fe1b18fbf6187c1ad88c72637747ed91c0c01) | pdevine |
| 2026-12-03 | [launch: pass fixed local context to Claude Code (#17058)](https://github.com/ollama/ollama/commit/ce94980ea8e4f9ef1928c65ee832efa05c5fb5b8) | hoyyeva |
| 2026-12-03 | [Add molmo3 model to MLX (#20126)](https://github.com/ollama/ollama/commit/b5f0eb268c7f159757c50490fee2b94403f509c0) | pdevine |
| 2026-12-03 | [ux: show multiple licenses (#20106)](https://github.com/ollama/ollama/commit/83931ae4ee5d076569667582edf7fc2d53491623) | dhiltgen |
| 2026-12-03 | [app: remove Claude and ChatGPT switches from the macOS menu bar (#20015)](https://github.com/ollama/ollama/commit/bb0a02c2803f90c8cad99d7bf0d03cdbc700ae7c) | jmorganca |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
