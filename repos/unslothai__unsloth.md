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
| ⭐ **Stars** | 83.2k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [751](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 75% · TypeScript 22% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 891.4 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · today</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 2d ago</sub>

> Qwen updated the MTP weights for Qwen4-35B-A3B, and we re-uploaded every [Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with the new MTP layer. Unsloth now drafts 3 tokens at a time with it on NVIDIA and AMD GPUs.
> Also new: Qwen4 stays fully on the GPU more often in Auto, chats that use tools keep their prompt cache, and the composer can rewrite your draft before you send it.
> **Highlights**
> - **Updated Qwen4 MTP** 269 to 298 tokens/s on an RTX 5090 with the new GGUF
> - **Qwen4 Auto context** stays on the GPU, 130 to 204 tokens/s with 22.4 GB of VRAM free
> - **Tool chats** stop re-processing an earlier tool turn on the next message
> …

### [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) — Qwen4 Optims + GGUF Training
<sub>2026-12-07 · 3d ago</sub>

> Qwen4 GGUF training is here and general GGUF training works in Unsloth! LoRAs trained on Qwen4 now load on its GGUF in llama.cpp. Also new: a GGUF int8 base for faster LoRA training, INT8 full fine-tuning, an Import & export page and faster Qwen4 on Mac.
> **Highlights**
> - **Qwen4 2x faster** <24GB GPUs, 2x faster Q4, Q8_0 KV cache decode
> - **Qwen4 on Mac** up to 33% faster on MLX with MTP + Mac optims
> - **Qwen4 on Windows** follow-up chats 9x faster (remove cache misses)
> - **GGUF training** for Qwen4 & others - UD-IQ1_S works to BF16
> …

### [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) — Qwen4 is here!
<sub>2026-12-04 · 6d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX vision support + Mac fixes, Windows fixes, training fixes, preserve thinking by default
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

### [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) — Qwen4 _(pre-release)_
<sub>2026-12-04 · 6d ago</sub>

> Qwen4 35B-A3B is here!  [Qwen4 35B-A3B](https://unsloth.ai/docs/models/qwen4) is a new 35B MoE model (3B active) with vision and 1M context. Run locally in Unsloth via our Dynamic GGUFs, starting at ~9.3 GB of RAM / VRAM.
> Also, train LoRA directly on GGUFs, two more inference engines, and image and video search in knowledge bases.
> **Highlights**
> - **Run Qwen4-35B-A3B**: with vision + 1M context. Unsloth automatically setups engram for optimal performance. [Guide](https://unsloth.ai/docs/models/qwen4)
> - **Qwen4 Fixes** MLX fixes, preserve thinking by default, other fixes
> - **New engines**: ExLlamaV3 for EXL3 models and Strata for GGUFs
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Comment the SCALE_PTR constexpr on both Adam kernels (#22656)](https://github.com/unslothai/unsloth/commit/9b79118dddc66400211cc8850975adc16a842b7c) | danielhanchen |
| 2026-12-10 | [Own 8-bit kernels for paged_adamw_8bit / paged_adamw_32bit (#22652)](https://github.com/unslothai/unsloth/commit/572e01100d0dd3843fface73bd0d8d6316c893eb) | danielhanchen |
| 2026-12-10 | [Studio: size video compile workers to leave the text encoder pin its …](https://github.com/unslothai/unsloth/commit/fcf332792eac23777d40bdc51f5b4d79c1050d56) | danielhanchen |
| 2026-12-10 | [Studio training: warn when FP8 base precision is not applied to a pre…](https://github.com/unslothai/unsloth/commit/806a080f88046592ee146a6471c483ff9d8ea0da) | danielhanchen |
| 2026-12-10 | [generate after model.eval(): bring back gradient checkpointing and us…](https://github.com/unslothai/unsloth/commit/c262bff81f6aed93339b42d562ed696ae4a5080a) | danielhanchen |
| 2026-12-10 | [bitsandbytes stand-in clipping: seed history on FSDP2 resume, validat…](https://github.com/unslothai/unsloth/commit/ffb09c0c5c230e6690f7bd79f1bd9be765d85404) | danielhanchen |
| 2026-12-10 | [Studio: keep the Qwen-Image text encoder text layers resident ahead o…](https://github.com/unslothai/unsloth/commit/297f2c52e8cda2bb7b0cdd2ec651ff8821c25a90) | danielhanchen |
| 2026-12-10 | [CPU backend: NF4 keeps the architecture skip list, offload_layers is …](https://github.com/unslothai/unsloth/commit/dbcd7a3d756e02464d5c53ba026568ba39171e8b) | danielhanchen |
| 2026-12-10 | [Studio: FLUX.3, FLUX.2 and Qwen-Image-2.1 keep the fused ConvRot rota…](https://github.com/unslothai/unsloth/commit/95570ad93d2edb95f26675374bf827dd06435444) | danielhanchen |
| 2026-12-10 | [Studio: draft Qwen4 MTP at depth 3 on Metal (#22619)](https://github.com/unslothai/unsloth/commit/d23c991f5d7211f4fc9ae009c61c581d39590d2c) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
