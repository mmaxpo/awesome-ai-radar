# unslothai/unsloth

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen3.8, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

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
| ⭐ **Stars** | 80.6k |
| 🍴 **Forks** | 7.5k |
| 🐞 **Open issues + PRs** | [666](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 22% · PowerShell 1% · Shell 1% · Rust 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 799.4 MB |
| 🌐 **Website** | https://unsloth.ai/docs |

## 📦 Recent releases

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · yesterday</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

### [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Inkling finetuning + perf fixes
<sub>2026-11-25 · 6d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Bug fixes for finetuning Inkling 2 Mini** + other bugs, MXC sandbox upgraded
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> …

### [v0.1.924-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Inkling finetuning + perf fixes
<sub>2026-11-24 · 7d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> - **Faster `adamw_8bit`** up to 12% less time per step on small batches
> …

### [v0.1.923-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.923-beta) — Inkling 1.9x faster inference + Training
<sub>2026-11-23 · 8d ago</sub>

> Inkling 2 Mini runs up to 1.9x faster on all GPUs for decoding + RTX Spark improvements. Also new: faster GRPO and AsyncGRPO training, Qwen-Image-Flash and FastWan, a Knowledge page in Settings and audio, subtitle and image translation.
> **Highlights**
> - **Inkling 2 Mini on 8 to 12 GB GPUs** up to 1.9x faster decoding [guide](https://unsloth.ai/docs/models/inkling-2-mini#id-23rd-november-update)
> - Fine-tuning for Inkling in Unsloth is now available
> - **Multi-GPU diffusion LoRA training** about 2x the samples per second on two GPUs
> - **Qwen-Image-Flash + FastWan** 4-step images about 14x faster than Qwen-Image, 3-step video up to 3x faster
> …

### [v0.1.922-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.922-beta) — Inkling Mini + Bug fixes
<sub>2026-11-20 · 11d ago</sub>

> Run the new Inkling 2 Mini model, the strongest 26.4B model that runs on 16GB RAM.
> This release makes image generation faster and lighter on small GPUs. Macs with Apple Silicon can now restyle videos, and chats that use MCP tools no longer reprocess the whole conversation on every message.
> **Highlights**
> - **Inkling 2 Mini** - less memory usage and faster. New 26B (5.4 active) 1M context - [Guide](https://unsloth.ai/docs/models/inkling-2-mini)
> - **MiniMax-H3-Image on 8GB GPUs** renders a new prompt in 36.7 s (prev 82.7 s)
> - **GGUF image models load with 52-66% less RAM** on Linux and macOS
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Expert parallel: layout note and ep planner read every MoE block's ex…](https://github.com/unslothai/unsloth/commit/e8a309a59961b2fc4398e2ac3813d0595392e9df) | danielhanchen |
| 2026-12-01 | [Expert parallel: vLLM rollouts with a per-rank expert parallel engine…](https://github.com/unslothai/unsloth/commit/dca1f4226db40991ea74b9622f4ae13837c6ef80) | danielhanchen |
| 2026-12-01 | [gguf_packed: load DeepSeek-V4.1 GGUFs (deepseek41) (#20544)](https://github.com/unslothai/unsloth/commit/ee81d2362b18061f9282bf258a8964e44dc4fc67) | danielhanchen |
| 2026-12-01 | [Studio images: run the post-load Python heap collection while idle, n…](https://github.com/unslothai/unsloth/commit/12246ae18ef679acc71fcd1ca69254d71e49de05) | danielhanchen |
| 2026-12-01 | [Studio images: opt-in UniPC 2M sampler for Qwen-Image-2.1 (#20644)](https://github.com/unslothai/unsloth/commit/4cca872ccc3c55cb2b2586e17f3b024f887a1ac3) | danielhanchen |
| 2026-12-01 | [Write Trainer checkpoints in the background (UNSLOTH_ASYNC_CHECKPOINT…](https://github.com/unslothai/unsloth/commit/2634992cfb083763b749399756810efd0819cb68) | danielhanchen |
| 2026-12-01 | [Tests: undo the LoRA addmm patch after each test and compare int8 LoR…](https://github.com/unslothai/unsloth/commit/636b735f062f5b98cee9945f7e035172df9a795e) | danielhanchen |
| 2026-12-01 | [PrefixGrouper and tree packing: follow the conv through transformers …](https://github.com/unslothai/unsloth/commit/997ccb160958641e6da6c19f9b556a1129e445fb) | danielhanchen |
| 2026-12-01 | [FSDP2: reset an abandoned gradient accumulation window so partial gra…](https://github.com/unslothai/unsloth/commit/1871562b504544cdebd4bd91ce37e09e4dca9fe6) | danielhanchen |
| 2026-12-01 | [Packed experts: keep NVFP4 / MXFP8 experts packed when the device_map…](https://github.com/unslothai/unsloth/commit/b4c0fb06dcebee9d89ae21a532bfdb6a32e8c660) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
