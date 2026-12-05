# unslothai/unsloth

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Run and fine-tune LLMs locally, fast and low-memory |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 81.0k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [766](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 833.3 MB |
| 🌐 **Website** | https://unsloth.ai/docs |

## 📦 Recent releases

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · yesterday</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · yesterday</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · yesterday</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> - **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
> …

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · 4d ago</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

### [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Inkling finetuning + perf fixes
<sub>2026-11-25 · 10d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Bug fixes for finetuning Inkling 2 Mini** + other bugs, MXC sandbox upgraded
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [FP8 / NVFP4 frozen bases: dtype casts keep quantized storage, fp8_lor…](https://github.com/unslothai/unsloth/commit/788aca2664173cd2c6be96f190a3b9234cf9783e) | danielhanchen |
| 2026-12-05 | [Native FSDP2: save a trust_remote_code model with its own auto_map an…](https://github.com/unslothai/unsloth/commit/26c3160316fc9f185efa2ba974152571c0b7f31c) | danielhanchen |
| 2026-12-05 | [adamw_4bit_unsloth on CPU: use unsloth_zoo's native fused step when a…](https://github.com/unslothai/unsloth/commit/c9e4008227ac1d20438eb98c344258c4e064696d) | danielhanchen |
| 2026-12-05 | [Cross entropy: reject out-of-vocabulary labels with a device-side ass…](https://github.com/unslothai/unsloth/commit/7f48b888dcf0effaac310171410c896eeedd9b07) | danielhanchen |
| 2026-12-05 | [Native FSDP2: row-shard the input embedding under partial CPU offload…](https://github.com/unslothai/unsloth/commit/2c96882f56fe7e9256131279212cb222ada1916d) | danielhanchen |
| 2026-12-05 | [adamw_4bit_unsloth on CPU: pick the 4-bit level codes without 15 full…](https://github.com/unslothai/unsloth/commit/8cdaafe6bd7fe9f1475683a2da23b3faacb373f2) | danielhanchen |
| 2026-12-05 | [AsyncDistillation fused JSD: keep TRL's loop inside torch.compile, ke…](https://github.com/unslothai/unsloth/commit/122f400b691fff09dbb21adf34bbb495acc42c00) | danielhanchen |
| 2026-12-05 | [Expert parallel: an idle rank leaves per-expert list experts without …](https://github.com/unslothai/unsloth/commit/c9c45939458a9a4ae438130f32e6c1df721a9ed9) | danielhanchen |
| 2026-12-05 | [Diffusion placement tests: expect the encoder park on the idle second…](https://github.com/unslothai/unsloth/commit/134d70a67b520e6afc82ea04abbfc3869ea040a1) | danielhanchen |
| 2026-12-05 | [Merged QAT-LoRA fused tail: reciprocals at import, per-row needs two …](https://github.com/unslothai/unsloth/commit/cc8627aa613bc96c89e18bbfb867e164058a36e7) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
