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
| ⭐ **Stars** | 82.4k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [765](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 868.5 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · today</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · yesterday</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> …

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 4d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · 4d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.927-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Qwen4
<sub>2026-12-04 · 4d ago</sub>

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
| 2026-12-08 | [Studio INT8: a render check's veto holds only for the placement it ra…](https://github.com/unslothai/unsloth/commit/8fd2ff3e55fc5e781e907ecffa47a492b519708f) | danielhanchen |
| 2026-12-08 | [Studio: postpone annotations in training_defaults for the Python 3.9 …](https://github.com/unslothai/unsloth/commit/fdfc9f3f16842ea673bf6ef974818dadc8ff4ea6) | danielhanchen |
| 2026-12-08 | [Pad-row zeroing: do not decode a GGUF packed lm_head to compare stora…](https://github.com/unslothai/unsloth/commit/bd7ae6b62d24e97f3d983ce467758dff923e25d3) | danielhanchen |
| 2026-12-08 | [Studio: Qwen4's new MTP head drafts 2 tokens, 3 only for short contex…](https://github.com/unslothai/unsloth/commit/1485ad626a96fae88bfc16ca46ee4bebc68a72fb) | danielhanchen |
| 2026-12-08 | [Studio: build image text encoders without their unread decoder tail a…](https://github.com/unslothai/unsloth/commit/f5a18c669258ec9233e2cb6031cdc7507397b877) | danielhanchen |
| 2026-12-08 | [Studio: real token usage and context window for custom connections (#…](https://github.com/unslothai/unsloth/commit/36b0a0358992dc916f6b5a605917dd8b1814a2ed) | 13770129 |
| 2026-12-08 | [Studio: tok/s under replies from API providers (#16506)](https://github.com/unslothai/unsloth/commit/f4327632166c484077e2943c0bf61341d99bf2f8) | 13770129 |
| 2026-12-08 | [Studio: mid-loop tool argument compaction keeps the cached prompt pre…](https://github.com/unslothai/unsloth/commit/84ccf1c81d8a0bd5698e52fc04055f23a9d05f1c) | debojyoti-dev |
| 2026-12-08 | [Studio diffusion: a cancelled load releases its transformer again (#2…](https://github.com/unslothai/unsloth/commit/b244e7395c0f9cefd8ae86dbcc23c404ad259ff1) | danielhanchen |
| 2026-12-08 | [Studio: organize chat files by prompt and preview images (#21392)](https://github.com/unslothai/unsloth/commit/f9b9e03ecee959e455dc9e72f5ec873473dc5e2c) | joshbahk |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
