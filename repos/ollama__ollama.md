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
| ⭐ **Stars** | 190.3k |
| 🍴 **Forks** | 19.6k |
| 🐞 **Open issues + PRs** | [5.2k](https://github.com/ollama/ollama/issues) |
| 💻 **Languages** | Go 78% · C 15% · TypeScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `llm` `llms` `go` `golang` `ollama` `mistral` `gemma` `deepseek` `qwen` `gpt-oss` `glm` `minimax` `muse` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-06-26 |
| 📦 **Latest release** | [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 100.8 MB |
| 🌐 **Website** | https://ollama.com |

## 📦 Recent releases

### [v0.40.23-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.23-rc0) — v0.40.23 _(pre-release)_
<sub>2026-12-14 · yesterday</sub>

> **What's Changed**
> * docs: add 5 additional errors and improve context by @anra8571 in https://github.com/ollama/ollama/pull/20368
> * mlxrunner: stage Qwen4 and 3.8 flash next PLE rows from host files off the MLX thread by @dhiltgen in https://github.com/ollama/ollama/pull/20343
> * docs: add missing fields to ChatStreamEvent in openapi.yaml by @ltianyi992 in https://github.com/ollama/ollama/pull/16218
> * docs: adding Teams documentation by @anra8571 in https://github.com/ollama/ollama/pull/20395
> * docs: adding Audio capability page by @anra8571 in https://github.com/ollama/ollama/pull/20369
> …

### [v0.40.22](https://github.com/ollama/ollama/releases/tag/v0.40.22)
<sub>2026-12-05 · 10d ago</sub>

> **Conversation paging**
> Ollama's MLX runtime now pages inactive conversations to disk and restores them when you come back. Returning to a long chat after the model was unloaded, another model was used, or Ollama restarted, picks up from the last saved checkpoint instead of reprocessing the prompt.
> Paging is automatic and bounded: unused conversations expire after 24 hours and can use up to 10% of the filesystem, while Ollama keeps at least 5% of the disk free. To change the size, expiration, or location, or to turn paging off, see the [FAQ](https://docs.ollama.com/faq#how-do-i-control-the-mlx-conversation-cache).
> **DeepSeek V4.1 Flash**
> DeepSeek's [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) is now supported locally in Ollama on Apple hardware. It is a multimodal mixture-of-experts model with a one-million-token context window, and requires at least 300 GB of VRAM.  (512G Mac Studio recommended)
> ```sh
> …

### [v0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21)
<sub>2026-12-04 · 11d ago</sub>

> **Qwen4-35B-A3B**
> Alibaba's new Qwen4-35B-A3B is now available.
> <img width="5400" height="3600" alt="image" src="https://github.com/user-attachments/assets/fe42b0b2-1f65-43e9-ab1e-0030bd3a13d6" />
> **What's Changed**
> * build: add sm120 to cuda woa preset by @sarahwu185 in https://github.com/ollama/ollama/pull/20138
> * llama.cpp: version bump b12973 by @dhiltgen in https://github.com/ollama/ollama/pull/20145
> …

### [v0.40.20](https://github.com/ollama/ollama/releases/tag/v0.40.20)
<sub>2026-11-28 · 17d ago</sub>

> **Medgemma 2**
> Medgemma 2 is Google's most advanced open model for health AI, built for real-world clinical workflows.
> ```sh
> ollama run medgemma2
> ```
> **Molmo 3**
> …

### [v0.40.19](https://github.com/ollama/ollama/releases/tag/v0.40.19)
<sub>2026-11-26 · 19d ago</sub>

> **What's Changed**
> * inkling2: faster short histories, draft proposals and conv snapshots by @dhiltgen in https://github.com/ollama/ollama/pull/19881
> * mlxrunner: compact Engram history buffers by @pdevine in https://github.com/ollama/ollama/pull/19913
> * bump llama-server by @pdevine in https://github.com/ollama/ollama/pull/19917
> **Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.18...v0.40.19-rc0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [mlxrunner: add Cloudflare Clef 2 support (#20436)](https://github.com/ollama/ollama/commit/394921ec7e9b5ddff7ca169a41b90fdd26703a67) | dhiltgen |
| 2026-12-15 | [gemma4: preserve tool parameters named after schema keywords (#20507)](https://github.com/ollama/ollama/commit/7f4a910a944002148aa8a26edb64cb7959319d21) | pdevine |
| 2026-12-15 | [inkling2: split long prefill attention into 4,096-key launches (#20546)](https://github.com/ollama/ollama/commit/2f3f4b4dd77ea6a5f694e655442aa12a6d078db5) | jaingaurav |
| 2026-12-15 | [inkling2: faster short products (#20545)](https://github.com/ollama/ollama/commit/dcf10c03d909ec6efcd2fd3bfd5b97539d6bbbec) | jaingaurav |
| 2026-12-15 | [openai: honor max_completion_tokens (#20513)](https://github.com/ollama/ollama/commit/e8dafdb558951755838c6de4e396a15052e2ce84) | milennalim |
| 2026-12-15 | [openai: restate the compaction instruction after the transcript (#20162)](https://github.com/ollama/ollama/commit/b3b8fd4cda7569426d7371dbe97d5d39ba1993a2) | milennalim |
| 2026-12-15 | [qwen4: keep sorted expert batches on MLX's per-expert kernel (#20494)](https://github.com/ollama/ollama/commit/d39d880cf1b3223993fb83033cff4f31885e9bb9) | jaingaurav |
| 2026-12-15 | [Add D3.1 nano prefix bidirectional MLX scoring (#19729)](https://github.com/ollama/ollama/commit/7b81c2a3fa9fb73627095c11271a2ed4f6d334b6) | dhiltgen |
| 2026-12-14 | [mlxrunner: fix checkpoint test timing flake (#20385)](https://github.com/ollama/ollama/commit/44d73022700baa29e84d41d2e73b28972cbe95e2) | dhiltgen |
| 2026-12-14 | [llama.cpp: version bump b13269 (#20489)](https://github.com/ollama/ollama/commit/49c304e6be2147c017e0e392277e0128dec47355) | dhiltgen |

[See all commits ↗](https://github.com/ollama/ollama/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ollama/ollama.git
```
