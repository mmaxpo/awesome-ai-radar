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
| ⭐ **Stars** | 83.8k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [841](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 929.8 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — Qwen4 Fixes + Monitor
<sub>2026-12-12 · yesterday</sub>

> Hey guys, we're doing a small patch to fix some issues you all have been having with Qwen4. Along with other improvements/bug fixes.
> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - Patch to fix some Qwen4 **performance issues**, along with other improvements and bug fixes.
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> …

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · 2d ago</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · 3d ago</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 5d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 6d ago</sub>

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
| 2026-12-13 | [Native FSDP2: decode packed AdamW4bit optimizer_dcp moments when resu…](https://github.com/unslothai/unsloth/commit/de3c1f0f960bd20b6b57ca85a20eb80018fd974d) | danielhanchen |
| 2026-12-13 | [int8 LoRA: compute the LoRA term inside the int8 forward GEMM epilogu…](https://github.com/unslothai/unsloth/commit/e4125c1c723718000eecaaf855869d5e2e38b664) | danielhanchen |
| 2026-12-13 | [Studio: enable the CUDA Gemma Q8 split-D reserve and MoE down-bank ov…](https://github.com/unslothai/unsloth/commit/95688ac94c24ab10ab36dfb51082dd8508d09ab9) | danielhanchen |
| 2026-12-13 | [Studio: release the Wan VAE causal cache when a decode fails with a n…](https://github.com/unslothai/unsloth/commit/42f5efa9dd605f60c51b16a6a75c82e2f7b733a9) | danielhanchen |
| 2026-12-13 | [Expert parallel CPU: resume and save float32 LoRA of lora_dtype = bfl…](https://github.com/unslothai/unsloth/commit/6ee41d74df64f43812b1962177310ee045078223) | danielhanchen |
| 2026-12-13 | [Studio tests: supply the gemma MTP drop flag to the spec-mode restore…](https://github.com/unslothai/unsloth/commit/f3b49d82d19ca8e0f15d23edde527d93a08df01b) | danielhanchen |
| 2026-12-13 | [Studio: size the VAE decode release from usable allocator cache so qu…](https://github.com/unslothai/unsloth/commit/9ee558963ee34c20051c73dd1321d1f076c283e8) | danielhanchen |
| 2026-12-13 | [CPU pipeline parallel: upcast bf16 LoRA requests before resume restor…](https://github.com/unslothai/unsloth/commit/6a2b037a89c1f5063b807aef3fc0d79715f0fd1f) | danielhanchen |
| 2026-12-13 | [Studio: keep the LTX-2.5 first-frame constraint off the audio sampler…](https://github.com/unslothai/unsloth/commit/822be24af4fd891bc2d9315262f4c36991e3a7fd) | danielhanchen |
| 2026-12-13 | [Studio: draft ubatch 128 for spilled dense Qwen3.8 embedded MTP (#23378)](https://github.com/unslothai/unsloth/commit/41b4f8ad8db32bf206a6f8d076ddfc83a3f2a7df) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
