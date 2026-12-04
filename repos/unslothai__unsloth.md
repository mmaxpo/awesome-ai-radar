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
| ⭐ **Stars** | 80.7k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [708](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% · Shell 1% · Rust 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 825.0 MB |
| 🌐 **Website** | https://unsloth.ai/docs |

## 📦 Recent releases

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · today</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · today</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> - **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
> …

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · 3d ago</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

### [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Inkling finetuning + perf fixes
<sub>2026-11-25 · 8d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Bug fixes for finetuning Inkling 2 Mini** + other bugs, MXC sandbox upgraded
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> …

### [v0.1.924-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Inkling finetuning + perf fixes
<sub>2026-11-24 · 9d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> - **Faster `adamw_8bit`** up to 12% less time per step on small batches
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Count the partial expert-spill raise in the micro-batch re-derivation…](https://github.com/unslothai/unsloth/commit/d001cabace3c67689b1a2607521e0e25ea3e959c) | danielhanchen |
| 2026-12-04 | [Studio on Windows: warn before launch when GPU commit would exhaust t…](https://github.com/unslothai/unsloth/commit/621dd71c825a58c4021192149eb06bd0d2e6a225) | danielhanchen |
| 2026-12-04 | [fix(studio): convert mlx-lm Qwen4-MoE MLX checkpoints on mlx-vlm with…](https://github.com/unslothai/unsloth/commit/2769530a519a0c3719b32b4c20782676ea0d09c0) | Lyxot |
| 2026-12-04 | [Studio: add a little left padding to the composer permission pill (#2…](https://github.com/unslothai/unsloth/commit/aaf7cfe4786a941d220258610000d50352bab8cb) | shimmyshimmer |
| 2026-12-04 | [Studio: keep the thread scrollbar's end visible below the composer (#…](https://github.com/unslothai/unsloth/commit/2c1cc5a60e5fddc8b16ac3a71944e3a7ab7dc019) | shimmyshimmer |
| 2026-12-04 | [Studio: sort Recent models by the newer of last download and last loa…](https://github.com/unslothai/unsloth/commit/416848ed4645074cddb79dcf7e8ebb836b5420d6) | shimmyshimmer |
| 2026-12-04 | [Studio: an out-of-memory startup abort is not a flash-attention crash…](https://github.com/unslothai/unsloth/commit/a05fdec9ea9e53caabf3b53a198a9d733b2729f2) | danielhanchen |
| 2026-12-04 | [Studio: keep vision tower keys out of the mlx-lm Qwen4 layout convers…](https://github.com/unslothai/unsloth/commit/d333e5566e74ebdd1d25613c6160dd2f1317415c) | danielhanchen |
| 2026-12-04 | [Qwen4-35B-A3B: VLM processor and chat template without remote code, q…](https://github.com/unslothai/unsloth/commit/5dd7b0c25e3df8da0d765a08bafd8c616e6d5b16) | danielhanchen |
| 2026-12-04 | [LoRA GGUF export: target the base GGUF's fused tensors (attn_qkv_gate…](https://github.com/unslothai/unsloth/commit/dfb0608fe1c557230f56547d6d0425016e2b38ec) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
