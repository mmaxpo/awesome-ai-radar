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
| ⭐ **Stars** | 80.7k |
| 🍴 **Forks** | 7.6k |
| 🐞 **Open issues + PRs** | [684](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 22% · PowerShell 1% · Shell 1% · Rust 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 820.2 MB |
| 🌐 **Website** | https://unsloth.ai/docs |

## 📦 Recent releases

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · 2d ago</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

### [v0.1.925-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Inkling finetuning + perf fixes
<sub>2026-11-25 · 7d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Bug fixes for finetuning Inkling 2 Mini** + other bugs, MXC sandbox upgraded
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> …

### [v0.1.924-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Inkling finetuning + perf fixes
<sub>2026-11-24 · 8d ago</sub>

> **Inkling Fine-tuning**
> You can now fine-tune Inkling 2 Mini 1.8 to 3.1x faster and use 50% less VRAM in Unsloth with LoRA or QLoRA, then export it to GGUF or a merged 16-bit model. It trains on Kaggle's free 2x T4 and now supports tensor, pipeline and context parallel across GPUs. Also new: faster `adamw_8bit` steps, faster Z-Image LoRA training on T4 and fixes for thinking models in chat.
> **Highlights**
> - **Fine-tune Inkling 2 Mini 3x faster + 50% less VRAM** in Unsloth Desktop. [Guide](https://unsloth.ai/docs/models/inkling-2-mini/finetuning-inkling-2-mini)
> - **Faster Inkling 2 Mini inference** Fixed incorrect max context length (2-3x faster inference)
> - **Faster `adamw_8bit`** up to 12% less time per step on small batches
> …

### [v0.1.923-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.923-beta) — Inkling 1.9x faster inference + Training
<sub>2026-11-23 · 9d ago</sub>

> Inkling 2 Mini runs up to 1.9x faster on all GPUs for decoding + RTX Spark improvements. Also new: faster GRPO and AsyncGRPO training, Qwen-Image-Flash and FastWan, a Knowledge page in Settings and audio, subtitle and image translation.
> **Highlights**
> - **Inkling 2 Mini on 8 to 12 GB GPUs** up to 1.9x faster decoding [guide](https://unsloth.ai/docs/models/inkling-2-mini#id-23rd-november-update)
> - Fine-tuning for Inkling in Unsloth is now available
> - **Multi-GPU diffusion LoRA training** about 2x the samples per second on two GPUs
> - **Qwen-Image-Flash + FastWan** 4-step images about 14x faster than Qwen-Image, 3-step video up to 3x faster
> …

### [v0.1.922-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.922-beta) — Inkling Mini + Bug fixes
<sub>2026-11-20 · 12d ago</sub>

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
| 2026-12-03 | [Studio: let scheduled tasks read the files attached in their chat (#2…](https://github.com/unslothai/unsloth/commit/4a4d8b4382c1a403601778f34cda966733b12362) | NilayYadav |
| 2026-12-03 | [Studio resume: accept native FSDP2 checkpoints whose optimizer state …](https://github.com/unslothai/unsloth/commit/25e5a744b86accd8c89e125e22c6b9056b4a6364) | danielhanchen |
| 2026-12-03 | [Studio: make the seed decide which image captions are trained on (#20…](https://github.com/unslothai/unsloth/commit/71c5fe294b6b5561cac1e1733bd215aa16cccd8c) | NilayYadav |
| 2026-12-03 | [Studio VRAM estimate: count LFM2-MoE and LFM2 weights and LoRA from t…](https://github.com/unslothai/unsloth/commit/f141d37bd6360905225d6b1b23be58f973a42194) | danielhanchen |
| 2026-12-03 | [Studio sd.cpp: refuse a Vulkan bundle whose ggml-vulkan module cannot…](https://github.com/unslothai/unsloth/commit/bbb957b98323cb0bb3320e870f6eaec8d0914647) | danielhanchen |
| 2026-12-03 | [Studio pretokenized datasets: validate the Arrow table a slice at a t…](https://github.com/unslothai/unsloth/commit/eea140405f08f501f39220ae4e33950bb0cc61b5) | danielhanchen |
| 2026-12-03 | [Studio: pick DeepSeek-OCR training from the loaded architecture, not …](https://github.com/unslothai/unsloth/commit/3405d0dd5d804f8cfb724e3d24ec34ab23da08e6) | danielhanchen |
| 2026-12-03 | [Studio video batching: key clips on the steps and guidance they run (…](https://github.com/unslothai/unsloth/commit/ae7a67c93636201d9e22f4d8df3d8e4e1c31f911) | danielhanchen |
| 2026-12-03 | [Studio: keep each scatter series' own X values in PowerPoint charts (…](https://github.com/unslothai/unsloth/commit/af062d091cee54996964b39e106d99445849a234) | oobabooga |
| 2026-12-03 | [Studio: keep original names when translating subtitles (#20963)](https://github.com/unslothai/unsloth/commit/2f52be5b717119045959cac95d639cfb7142d0eb) | NilayYadav |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
