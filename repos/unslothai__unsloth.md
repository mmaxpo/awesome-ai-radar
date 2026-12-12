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
| ⭐ **Stars** | 83.6k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [830](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 912.0 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — Qwen4 Fixes + Monitor
<sub>2026-12-12 · today</sub>

> Hey guys, we're doing a small patch to fix some issues you all have been having with Qwen4. Along with other improvements/bug fixes.
> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - Patch to fix some Qwen4 **performance issues**, along with other improvements and bug fixes.
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> …

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · yesterday</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · 2d ago</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 4d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 5d ago</sub>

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
| 2026-12-12 | [Studio: Trim comments in the browser Changes view (#23181)](https://github.com/unslothai/unsloth/commit/5ba6ae8d1a20bbff45ddc435ecf8818c9abcfbd5) | shimmyshimmer |
| 2026-12-12 | [Studio LTX-2 deferred VAE columns: read the per-thread compiling flag…](https://github.com/unslothai/unsloth/commit/7f026a4a5dbbf533effc18250eb7ef699927ec73) | danielhanchen |
| 2026-12-12 | [Studio: put a streamed group back on its host copies when its upload …](https://github.com/unslothai/unsloth/commit/b920e06356023631b794f1ea80613fda4ceecc8c) | danielhanchen |
| 2026-12-12 | [Expert parallel grouped local experts: release the packed gate/up out…](https://github.com/unslothai/unsloth/commit/69ed348d2681bf13eb3b39e1387491c31f4808f9) | danielhanchen |
| 2026-12-12 | [bnb stand-in FSDP2 clipping test: skip worker teardown after a clean …](https://github.com/unslothai/unsloth/commit/0d1c2cca7998799a2d1cb70904b0522e08280206) | danielhanchen |
| 2026-12-12 | [Studio LTX-2.5: return a partially moved Gemma encoder home before th…](https://github.com/unslothai/unsloth/commit/ac62f8f658d9267a8c8b66b5bf11e5be9a83e367) | danielhanchen |
| 2026-12-12 | [TP RL scorer: reuse softmax row statistics on checkpoint replay (#23169)](https://github.com/unslothai/unsloth/commit/af56588cdc38ae5c649647992b5e132f2274655e) | danielhanchen |
| 2026-12-12 | [AdamW4bit: tile the CPU float32-state step and skip the unused roundi…](https://github.com/unslothai/unsloth/commit/108955088f756ef3d740d4d10a4fff59e6785440) | danielhanchen |
| 2026-12-12 | [Studio: keep the CPU experts for a spilled Qwen4 on a weak PCIe link …](https://github.com/unslothai/unsloth/commit/3e54669d91b28bd8833d12d9d0c441122c405b9d) | danielhanchen |
| 2026-12-12 | [Studio: keep the expert cache share for Auto-promoted DFlash on spill…](https://github.com/unslothai/unsloth/commit/8aacec9a0ea5661d118e97b44f369fec179b43cc) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
