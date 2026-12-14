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
| ⭐ **Stars** | 84.0k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [861](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 928.3 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — Qwen4 Fixes + Monitor
<sub>2026-12-12 · 2d ago</sub>

> Hey guys, we're doing a small patch to fix some issues you all have been having with Qwen4. Along with other improvements/bug fixes.
> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - Patch to fix some Qwen4 **performance issues**, along with other improvements and bug fixes.
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> …

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · 3d ago</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · 4d ago</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 6d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 7d ago</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Studio: fixed 2048 MiB MoE cache instead of auto when host RAM cannot…](https://github.com/unslothai/unsloth/commit/c8dd83073b9fe2fb166c12538fb23890a9b75265) | danielhanchen |
| 2026-12-14 | [Studio: register Ideogram 4.6 in the coverage gates and its prompt-le…](https://github.com/unslothai/unsloth/commit/850ccdb38d9207797dbfc3ae412f9b87a54a7378) | danielhanchen |
| 2026-12-14 | [Studio: keep the thin cache CPU share with an in-graph libllama (#23582)](https://github.com/unslothai/unsloth/commit/d93bb7f7aeff57b493d5df67bde429820a75b841) | danielhanchen |
| 2026-12-14 | [Studio: opt resident Gemma-4 MTP on sm_120 into the F32-activation Q8…](https://github.com/unslothai/unsloth/commit/79dddd82f6e86afde9811eee7e0fc36ab50fd185) | danielhanchen |
| 2026-12-14 | [Studio: race INT8 attention for resident MiniMax-H3 video on Linux gf…](https://github.com/unslothai/unsloth/commit/180ee3a2a67ff255fed08c61cccdff867f19892a) | danielhanchen |
| 2026-12-14 | [Studio: pre-race the MiniMax-H3 video int8 GEMM tiles on gfx1151 (#23…](https://github.com/unslothai/unsloth/commit/0a29820e24cd010a2f024d528e2397c5b84ff5dd) | danielhanchen |
| 2026-12-14 | [Studio: expand <CHAR>, <GROUP> and the CCv3 comment, hidden_key and r…](https://github.com/unslothai/unsloth/commit/4868510f660f195b5d320d4db750a69fae71de1c) | dilipna |
| 2026-12-14 | [checkpoint_skip_layers auto: plan a looped model's first step within …](https://github.com/unslothai/unsloth/commit/3592d51d586902a624943546988e4bce82dc150c) | danielhanchen |
| 2026-12-14 | [tests: read loader.py as UTF-8 in the FP8 prequantized fast_inference…](https://github.com/unslothai/unsloth/commit/be68f01aca82998f94f37b356da83b0265a7e5ea) | danielhanchen |
| 2026-12-14 | [Studio FLUX.3 Klein: lend encoder layers for any canvas above 1024x10…](https://github.com/unslothai/unsloth/commit/4a239474eda93a73c3c819fb6b82c85451dba960) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
