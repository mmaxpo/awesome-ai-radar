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
| ⭐ **Stars** | 82.0k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [696](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 856.8 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · today</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> …

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 3d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · 3d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · 3d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> - **Top Qwen4 GGUF performance**: `UD-Q4_K_XL` scores 95.0% top-1% in our quant evaluation. MTP is enabled.
> …

### [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Memory + Personalization
<sub>2026-11-30 · 7d ago</sub>

> Unsloth gets over 200+ new updates with the introduction of Memory and personalization features! Toggle Memory directly from chat, distinguish between personal and project memory. Chat preferences, compaction and model settings are also better preserved across conversations.
> **Highlights**
> - **2x better MoE perf** - better LRU MoE offloading logic for Inkling-2 esp <16GB GPUs
> - **Memory controls:** Toggle Memory from the chat composer with personal vs project based.
> - **Faster image + video:** Major FLUX.3, Qwen-Image, Wan and LTX optimizations.
> - **Better conversations:** Improved chat compaction, attachment handling and context preservation.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [Studio: GGUF pin checks count the default prompt cache on Windows and…](https://github.com/unslothai/unsloth/commit/bdc02d61076fddea8c113cb1f6a620c04c06ce4e) | danielhanchen |
| 2026-12-07 | [CI: move diffusion, kaggle and test_m* files from Repo tests (CPU, re…](https://github.com/unslothai/unsloth/commit/c0cf7c09269d47f743dc235da58244c9e437cb94) | danielhanchen |
| 2026-12-07 | [Studio FLUX.3: VAE-encode an edit's references once per request (#22055)](https://github.com/unslothai/unsloth/commit/d6b8736b74569cd37ac689f851421b7082218411) | danielhanchen |
| 2026-12-07 | [Studio: price GGUF runs with the offload planner's training reserve (…](https://github.com/unslothai/unsloth/commit/923e2ed5f35eb745930f880899a8b21ba554e82e) | danielhanchen |
| 2026-12-07 | [Muon fused-block CUDA graph test: skip on the recorded real CUDA, not…](https://github.com/unslothai/unsloth/commit/fc6fa0e7ed974fb1468ed5c8b700f8c13d0a9c71) | danielhanchen |
| 2026-12-07 | [FSDP2 gloo tests: read the layout agreement, not the last _agree_over…](https://github.com/unslothai/unsloth/commit/fdda7ec3e3c047d5ce6f31e82973cc747803a893) | danielhanchen |
| 2026-12-07 | [Studio: a cached Qwen4 spill keeps MTP only from a 0.3 resident exper…](https://github.com/unslothai/unsloth/commit/82a97d280027c5d58b685476e642445cea22ae92) | danielhanchen |
| 2026-12-07 | [Studio: keep another quant of a loaded repo on that quant's GPUs, els…](https://github.com/unslothai/unsloth/commit/821b6e6b2220cbfaea55a97c8c650b9e2a37e3b8) | danielhanchen |
| 2026-12-07 | [Studio: tool calling for Python chat renderers on MLX (Qwen4) (#21480)](https://github.com/unslothai/unsloth/commit/b97ed6569b860db9f0a339df8b577fb6a3e34936) | kpulik |
| 2026-12-07 | [Muon: keep the fused-block split traceable under torch.compile and sk…](https://github.com/unslothai/unsloth/commit/e817e9767956029926b705a4e46a5c40a6d115c0) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
