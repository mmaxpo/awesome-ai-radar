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
| ⭐ **Stars** | 83.4k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [778](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 904.5 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · today</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · yesterday</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 3d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 4d ago</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> …

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 7d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Studio Krea 2: do not arm CUDA graphs under the prefix K/V plan (they…](https://github.com/unslothai/unsloth/commit/c167e8001bf268a88fb5b8c8308ef4adf3d41177) | danielhanchen |
| 2026-12-11 | [Studio: let Max Tokens reach the window a vLLM, llama.cpp or Remote U…](https://github.com/unslothai/unsloth/commit/6c5d78a13dcb5f60d12f94f19729a8c25ce7f403) | shimmyshimmer |
| 2026-12-11 | [int8 decode: written-out Triton error imports instead of __import__ (…](https://github.com/unslothai/unsloth/commit/33241dcae03a0f75b42e5e8887ac6fb4c4b57653) | danielhanchen |
| 2026-12-11 | [FSDP2: prefetch the next executed unit for Inkling 2 looped decoder l…](https://github.com/unslothai/unsloth/commit/b77f62b961a8e92d1ed268a9f516740c6b6c578d) | danielhanchen |
| 2026-12-11 | [Studio: row-sharded embedding toggle for FSDP2 training (#22905)](https://github.com/unslothai/unsloth/commit/4d817fee37ea0b87740c37a0cb369e1452b9a3eb) | danielhanchen |
| 2026-12-11 | [adamw_4bit_unsloth: 28% faster Triton step and one launch for float32…](https://github.com/unslothai/unsloth/commit/b96ac6ca9ebb20559b242a342d02e57f26b09e1f) | danielhanchen |
| 2026-12-11 | [Inkling 2: faster packed expert reader; opt-in experts-only NF4 (UNSL…](https://github.com/unslothai/unsloth/commit/2024e9813386d469e2e7b22277fe52535a10e92c) | danielhanchen |
| 2026-12-11 | [GDN op: run a pending dense check while a dense call is traced; prune…](https://github.com/unslothai/unsloth/commit/23117c2be0f975970ee3f997318414b406a2c77a) | danielhanchen |
| 2026-12-11 | [nvfp4: keep the FlashInfer W4A16 route after a cold shape during CUDA…](https://github.com/unslothai/unsloth/commit/7ae72d870ab992a83566d42e9ba7b73cdca8a225) | danielhanchen |
| 2026-12-11 | [GRPO rollout parking: reuse codes only for the master they were quant…](https://github.com/unslothai/unsloth/commit/e0851b06dcf2ffacc26d5b6fbc2de38fa87ae800) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
