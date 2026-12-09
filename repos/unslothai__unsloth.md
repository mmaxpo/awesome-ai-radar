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
| ⭐ **Stars** | 82.8k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [749](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 21% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 880.0 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · yesterday</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 2d ago</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> …

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 5d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · 5d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · 5d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> - **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [GGUF: default oversized packed loads to offload_layers auto on discre…](https://github.com/unslothai/unsloth/commit/12a46e1e69ad13749659b38a573ca8f1a6a0428f) | danielhanchen |
| 2026-12-09 | [Tests: count only the NVFP4 cache's step hooks in the fullgraph recom…](https://github.com/unslothai/unsloth/commit/12d059073089cc357fb41496a077a4bbfe95b463) | danielhanchen |
| 2026-12-09 | [Studio CI: run the GGUF token preview worker tests where unsloth_zoo …](https://github.com/unslothai/unsloth/commit/7b3f05cd8c019d5f5995455c600de7fc27bf10c0) | danielhanchen |
| 2026-12-09 | [Studio batched training: install the packed mask position_ids hook be…](https://github.com/unslothai/unsloth/commit/8fc4e271230de144ce0cfb603a86f19a8a6a732d) | danielhanchen |
| 2026-12-09 | [Studio diffusion: say why Automatic placement runs on one card when t…](https://github.com/unslothai/unsloth/commit/2897b5b632de7de3d09c2f50435b8d18f9f3035d) | danielhanchen |
| 2026-12-09 | [Tests: the K-tail no-graph-break check runs where the fused LoRA Func…](https://github.com/unslothai/unsloth/commit/075c4bed1e601cb99246e462fa067e6f13bd5a21) | danielhanchen |
| 2026-12-09 | [Studio: move long Python and Terminal calls to the background instead…](https://github.com/unslothai/unsloth/commit/85f04bfa82860c5035f8f773aa00f5d0bc9106d7) | oobabooga |
| 2026-12-09 | [Kernels: comment the IDX64 and BF16_FMA_FP32 constexprs; the K-tail p…](https://github.com/unslothai/unsloth/commit/a4a794d0fbeed2c4e9c8eb9486c8f5e00636eb45) | danielhanchen |
| 2026-12-09 | [Studio INT8: pre-raced CUTLASS tables for RTX 3090 and RTX 6000 Ada (…](https://github.com/unslothai/unsloth/commit/366729ef03a556c28511cb51c11464f2c3fc273c) | danielhanchen |
| 2026-12-09 | [Tests: Turing int8 stubs accept exactly the real functions' calls (#2…](https://github.com/unslothai/unsloth/commit/b68795d1b9bb448ea6774da7129c9de776ba52f7) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
