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
| ⭐ **Stars** | 190.2k |
| 🍴 **Forks** | 19.6k |
| 🐞 **Open issues + PRs** | [5.2k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 100.3 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.23-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.23-rc0) — v0.40.23 _(pre-release)_
<sub>2026-12-14 · today</sub>

> **What's Changed**
> * docs: add 5 additional errors and improve context by @anra8571 in https://github.com/ollama/ollama/pull/20368
> * mlxrunner: stage Qwen4 and 3.8 flash next PLE rows from host files off the MLX thread by @dhiltgen in https://github.com/ollama/ollama/pull/20343
> * docs: add missing fields to ChatStreamEvent in openapi.yaml by @ltianyi992 in https://github.com/ollama/ollama/pull/16218
> * docs: adding Teams documentation by @anra8571 in https://github.com/ollama/ollama/pull/20395
> * docs: adding Audio capability page by @anra8571 in https://github.com/ollama/ollama/pull/20369
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 9d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 10d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 15d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 18d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [mlxrunner: fix checkpoint test timing flake (#20385)](https://github.com/ollama/ollama/commit/44d73022700baa29e84d41d2e73b28972cbe95e2) | dhiltgen |
| 2026-12-14 | [llama.cpp: version bump b13269 (#20489)](https://github.com/ollama/ollama/commit/49c304e6be2147c017e0e392277e0128dec47355) | dhiltgen |
| 2026-12-14 | [MLX: version bump (#20488)](https://github.com/ollama/ollama/commit/c433eb79f519e20979d021f7bbca04be43c32619) | dhiltgen |
| 2026-12-14 | [inkling2: support Inkling 2 Small (#20371)](https://github.com/ollama/ollama/commit/de3a7df02bcd36f1747240f6155b7c3a812b5838) | jaingaurav |
| 2026-12-14 | [mlxrunner: QSA fused Metal kernels for Qwen4 and 3.8 flash next spars…](https://github.com/ollama/ollama/commit/b02e68f02fdd82ac8ec696137a16f712d5a73454) | dhiltgen |
| 2026-12-14 | [surface failed llama-server streams (#20107)](https://github.com/ollama/ollama/commit/356a6c44cecee0fae0a6cc7c2886dcf44e4dd171) | milennalim |
| 2026-12-13 | [[verified] gemma4: support Nemotron Bolt (#20464)](https://github.com/ollama/ollama/commit/6c4c2f5299689ae20fda5a140368c459159185e8) | pdevine |
| 2026-12-13 | [mlxrunner: Qwen MoE routed-expert Metal kernels (#20340)](https://github.com/ollama/ollama/commit/0befa6ed6d8915a24ea23879090bb3cceb0ae1e8) | dhiltgen |
| 2026-12-11 | [Merge pull request #20369 from ollama/document_audio_capability](https://github.com/ollama/ollama/commit/1d3e7b7cc6b70af7816cf832f30f6901d66a06bb) | anra8571 |
| 2026-12-11 | [Merge pull request #20395 from ollama/docs_teams](https://github.com/ollama/ollama/commit/7a22a0ed3551e2183c077b251232c9b274753b02) | anra8571 |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
