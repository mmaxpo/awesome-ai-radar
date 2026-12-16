# unslothai/unsloth

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models fast. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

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
| ⭐ **Stars** | 84.2k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [916](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 945.2 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) — DeepSeek-V4.1-Flash-1214 + New Menu
<sub>2026-12-15 · today</sub>

> Unsloth now supports **[DeepSeek-V4.1-Flash-1214](https://unsloth.ai/docs/models/deepseek-v4.1-flash)** fast inference with automatic MoE + engram offloading. We also have a redesigned composer `+` menu with search, custom ordering, and in-chat image generation. Also new: Assistants, multi-model group chats, Ideogram 4.6 dev, QAT distillation, DSpark drafters, and faster FLUX.3 Klein and MiniMax-H3.
> <img width="500" alt="new menu" src="https://unsloth.ai/docs/~gitbook/image?url=https%3A%2F%2F3215535692-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxhOjnexMCB3dmuQFQ2Zq%252Fuploads%252FUfUSi6ktWgYxHqOFZthv%252FUnsloth-Winter-Glass-Prefilled-12s.gif%3Falt%3Dmedia%26token%3D4a41d1bd-8c89-45e5-87db-615047d0274d&width=768&dpr=3&quality=100&sign=e4221fd5f73363ee99706b8625876e37&sv=3" />
> **Highlights**
> * **DeepSeek-V4.1-Flash-1214:** Run locally from 64 GB RAM + VRAM with Engram on SSD - [Guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash) · [GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF)
> * **Redesigned composer `+` menu:** Sections, search, show/hide toggles, custom ordering, quick MCP access, `Cmd+U` file attach, and **Create image** straight from chat without switching off your active chat model.
> * **Assistants:** Dedicated page for reusable task helpers with templates, custom chat defaults, and preferred models.
> …

### [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — Qwen4 Fixes + Monitor
<sub>2026-12-12 · 3d ago</sub>

> Hey guys, we're doing a small patch to fix some issues you all have been having with Qwen4. Along with other improvements/bug fixes.
> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - Patch to fix some Qwen4 **performance issues**, along with other improvements and bug fixes.
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> …

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · 4d ago</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · 5d ago</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 7d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Studio Hub tests: make the suite green and run it in backend CI (#23754)](https://github.com/unslothai/unsloth/commit/2b5f9295c8f83d71174d8e22627bebf65a182d85) | danielhanchen |
| 2026-12-16 | [GGUF: keep native Llama 3 RoPE when max_seq_length extends past the w…](https://github.com/unslothai/unsloth/commit/ff5a7a6364575cb9eb56ca8c8161aaa1a8015788) | danielhanchen |
| 2026-12-16 | [Studio area matrix: measure Reduce motion on its own and stop chargin…](https://github.com/unslothai/unsloth/commit/b17709e506a76da103ce0c6c8466ee9eeddeadd7) | danielhanchen |
| 2026-12-16 | [Tests: run test_muon_split_fused_8bit on the GPU when one is present …](https://github.com/unslothai/unsloth/commit/a6aeb9357ef7b834a2f648b61b575628a5ced56c) | danielhanchen |
| 2026-12-16 | [Tests: load loader.py helpers from standard-library-only siblings in …](https://github.com/unslothai/unsloth/commit/5427a045615ba885120d9718f215600d0e32573e) | danielhanchen |
| 2026-12-15 | [Studio: even out the left and right padding in the image model picker…](https://github.com/unslothai/unsloth/commit/ed9234e5d1cac8fedcdbd56965374e2c6b5a472f) | debojyoti-dev |
| 2026-12-15 | [Studio diffusion: load the zoo patch helpers without importing unslot…](https://github.com/unslothai/unsloth/commit/41720b1555d58b5cfa5074e42b0ab44bca77abcc) | danielhanchen |
| 2026-12-15 | [FSDP2 DCP: keep AdamW4bit codes for fused experts and narrow LoRA B (…](https://github.com/unslothai/unsloth/commit/0a518712820510b0cc02044475756917cb70d725) | danielhanchen |
| 2026-12-15 | [Studio: crop extreme-aspect LTX-2.5 start images to the canvas aspect…](https://github.com/unslothai/unsloth/commit/a4f69cf6eda1e980c19229da6fd70c50761c6877) | danielhanchen |
| 2026-12-15 | [Tests and Studio env comments: real-GPU checks, tolerant cross-model …](https://github.com/unslothai/unsloth/commit/feb6f90b256a0b0762e39c3e40f8f9568226bf7f) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
