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
| ⭐ **Stars** | 81.5k |
| 🍴 **Forks** | 7.7k |
| 🐞 **Open issues + PRs** | [790](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 841.2 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 2d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · 2d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · 2d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> - **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
> …

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · 5d ago</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

### [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Inkling finetuning + perf fixes
<sub>2026-11-25 · 11d ago</sub>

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
| 2026-12-06 | [Pipeline parallel: free sent stage outputs and stale receive buffers …](https://github.com/unslothai/unsloth/commit/6a123d4167cd80f807b4529597288e1cfa1b8050) | danielhanchen |
| 2026-12-06 | [Studio sd.cpp: decode the offload VAE on Apple Metal when host RAM ho…](https://github.com/unslothai/unsloth/commit/c267d8df336d0f7bee46004220597765c186138d) | danielhanchen |
| 2026-12-06 | [Studio video batching: key batches on the resolved frames and fps so …](https://github.com/unslothai/unsloth/commit/6b5f277b5e025388cd3ed8a60b7892b3ea681df2) | danielhanchen |
| 2026-12-06 | [Unsloth Studio: respawn a Windows HIP graphs crash with graphs off be…](https://github.com/unslothai/unsloth/commit/68aace3e1ea7ec274b7690c7c12a92230b6c8445) | LeoBorcherding |
| 2026-12-06 | [fix(studio): keep Qwen4 MoE MLX layout checks off the MTP head (#21362)](https://github.com/unslothai/unsloth/commit/6c9131fd58dcb3ad313c51ff4a7a17a69df9db30) | Lyxot |
| 2026-12-06 | [Studio: count a Windows APU's BIOS carve-out in its usable GPU memory…](https://github.com/unslothai/unsloth/commit/12fb0b8352f2301c7acd23bf7b66c24f3a9dee47) | debojyoti-dev |
| 2026-12-06 | [DSV4.1 indexer kernel: stop specializing ratio, chunk offset and batc…](https://github.com/unslothai/unsloth/commit/94390bb28e96243a9633b336fae800c789d5368f) | danielhanchen |
| 2026-12-06 | [FSDP2: restore offloaded replicated GGUF blocks straight to the shard…](https://github.com/unslothai/unsloth/commit/4649015df1c2db1024252992fc6ae1528e825966) | danielhanchen |
| 2026-12-06 | [Muon 8-bit: LoRA-sized weights keep full momentum and the CUDA graph …](https://github.com/unslothai/unsloth/commit/63f4d568edc83d0bd986f0d9667506ccfb5787dd) | danielhanchen |
| 2026-12-06 | [Studio INT8 CUTLASS race: no give-and-restart for requests of 4 image…](https://github.com/unslothai/unsloth/commit/cc392cc07aa75cd484b647dbf454bf5b65f138e9) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
