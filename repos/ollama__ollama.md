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
| ⭐ **Stars** | 190.0k |
| 🍴 **Forks** | 19.5k |
| 🐞 **Open issues + PRs** | [5.1k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 16% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 98.9 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 6d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 7d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 12d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 15d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

### [v0.40.18](https://github.com/ollama/ollama/releases/tag/v0.40.18)
<sub>2026-11-24 · 17d ago</sub>

> **What's Changed**
> * mlx: fuse Inkling residual mixing on Metal by @dhiltgen in https://github.com/ollama/ollama/pull/19808
> * mlxrunner: share tensor helpers and model setup across architectures by @jaingaurav in https://github.com/ollama/ollama/pull/19805
> * llama.cpp: version bump b12651 + remove jetpack5 support by @pdevine in https://github.com/ollama/ollama/pull/19865
> * inkling2: faster Metal decode, prefill and draft rounds by @dhiltgen in https://github.com/ollama/ollama/pull/19843
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.17...v0.40.18-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [docs: add missing fields to ChatStreamEvent in openapi.yaml (#16218)](https://github.com/ollama/ollama/commit/bc494be5029457f3dc44d502e07ba9ac5cc7b60e) | ltianyi992 |
| 2026-12-11 | [mlxrunner: stage Qwen4 and 3.8 flash next PLE rows from host files of…](https://github.com/ollama/ollama/commit/7b7327838a2fb1f97187845444d099b28c8c9b0e) | dhiltgen |
| 2026-12-11 | [Merge pull request #20368 from ollama/api_error_docs_improvement](https://github.com/ollama/ollama/commit/41f5fe100f885aee7cf57b4b88292525d1e1739a) | anra8571 |
| 2026-12-11 | [docs: adding context about errors from a local cloud proxy during str…](https://github.com/ollama/ollama/commit/3cfa238e3ae1bd41681ad6fd05bcfcb3a143788d) | anra8571 |
| 2026-12-10 | [mlx: expire unused disk caches and clarify disk limits (#20323)](https://github.com/ollama/ollama/commit/e6d2dbc2842c67bbb5d5c3fa84139e7c226fe694) | dhiltgen |
| 2026-12-10 | [mlxrunner: speed up batched speculative decoding (#20344)](https://github.com/ollama/ollama/commit/3234c6b3e1a8155c33ac0b87616fa8218c1d7f03) | jaingaurav |
| 2026-12-10 | [docs: add 6 additional errors and improve context for openai/anthropi…](https://github.com/ollama/ollama/commit/a1a1a28f4aa28014d1ded2ad7f51bc3bab9c29bd) | anra8571 |
| 2026-12-10 | [mlxrunner: batched DFlash2 serving with packed Qwen4 and 3.8 flash ne…](https://github.com/ollama/ollama/commit/fc0e77e9218a26803cb6662cf3870fcbcbd78e7b) | dhiltgen |
| 2026-12-10 | [inkling2: faster relative attention (#20356)](https://github.com/ollama/ollama/commit/1f304ef994e5357ee6f05e2261a9f87faefbb8f9) | jaingaurav |
| 2026-12-10 | [test: skip compute-heavy MLX tests on CPU under the race detector (#2…](https://github.com/ollama/ollama/commit/a72fb7a909728c49db6c7de5d71ddedb868b152e) | dhiltgen |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
