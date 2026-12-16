# unslothai/unsloth

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/unslothai/unsloth)

> Run and train LLMs and diffusion models locally. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4, FLUX and more.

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
| ⭐ **Stars** | 84.3k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [927](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% · PowerShell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 962.7 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) — DeepSeek-V4.1-Flash-1214 + New Menu
<sub>2026-12-15 · yesterday</sub>

> Unsloth now supports **[DeepSeek-V4.1-Flash-1214](https://unsloth.ai/docs/models/deepseek-v4.1-flash)** fast inference with automatic MoE + engram offloading. We also have a redesigned composer `+` menu with search, custom ordering, and in-chat image generation. Also new: Assistants, multi-model group chats, Ideogram 4.6 dev, QAT distillation, DSpark drafters, and faster FLUX.3 Klein and MiniMax-H3.
> <img width="500" alt="new menu" src="https://unsloth.ai/docs/~gitbook/image?url=https%3A%2F%2F3215535692-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxhOjnexMCB3dmuQFQ2Zq%252Fuploads%252FUfUSi6ktWgYxHqOFZthv%252FUnsloth-Winter-Glass-Prefilled-12s.gif%3Falt%3Dmedia%26token%3D4a41d1bd-8c89-45e5-87db-615047d0274d&width=768&dpr=3&quality=100&sign=e4221fd5f73363ee99706b8625876e37&sv=3" />
> **Highlights**
> * **DeepSeek-V4.1-Flash-1214:** Run locally from 64 GB RAM + VRAM with Engram on SSD - [Guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash) · [GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF)
> * **Redesigned composer `+` menu:** Sections, search, show/hide toggles, custom ordering, quick MCP access, `Cmd+U` file attach, and **Create image** straight from chat without switching off your active chat model.
> * **Assistants:** Dedicated page for reusable task helpers with templates, custom chat defaults, and preferred models.
> …

### [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) — Qwen4 Fixes + Monitor
<sub>2026-12-12 · 4d ago</sub>

> Hey guys, we're doing a small patch to fix some issues you all have been having with Qwen4. Along with other improvements/bug fixes.
> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - Patch to fix some Qwen4 **performance issues**, along with other improvements and bug fixes.
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> …

### [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) — Qwen4 GGUF training + Monitor
<sub>2026-12-11 · 5d ago</sub>

> [Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) now runs on Kaggle's two T4s and is about 1.4x faster on 22 GB GPUs. Also new: a live Monitor page, character voices and ten new characters, up to 72% faster Qwen4 on Mac and faster QLoRA on RTX GPUs.
> **Highlights**
> - **New Monitor page** live tokens/s, CPU, GPU, memory and recent requests
> - **NOTE:** If you experience **SLOWER** inference after new update, please **RESTART** Unsloth, it should be much faster
> - **[Qwen4 GGUF training](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)** works on Kaggle T4 x2, 1.4x faster on 22 GB GPUs
> - **Character voices** each character speaks, plus ten new starter characters
> …

### [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) — More Qwen4 Optims
<sub>2026-12-10 · 6d ago</sub>

> Qwen4 now runs faster on NVIDIA, AMD and Mac, with better speculative decoding and faster long prompts on MoE models. This release also adds **Characters**, **Remote Unsloth** connections, background tool tasks, and faster image and video generation on AMD.
> **Highlights**
> - **Faster Qwen4 chats** new kernels and better spec dec on NVIDIA, AMD, Mac
> - **Qwen4 5090 & >=32GB faster** up to 400-450 token/s from 250 token/s
> - **Characters** chat with characters alone or in groups, and import cards
> - **Remote Unsloth** run chat tools on another machine that runs Unsloth
> …

### [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) — Qwen4 MTP Update
<sub>2026-12-08 · 8d ago</sub>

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
| 2026-12-16 | [Distributed CPU CI: native FSDP2 sub-mesh save and gloo tests on tran…](https://github.com/unslothai/unsloth/commit/7b4c10017fdf1bf942e836880dcaf6013d436f19) | danielhanchen |
| 2026-12-16 | [GRPO No-Positive-Resampling: keep pass history across resume and per …](https://github.com/unslothai/unsloth/commit/4520539e7980b4a54cf041a4982ba7e1dd110d74) | danielhanchen |
| 2026-12-16 | [transformers 5.27: gradient checkpoint offload owner from partial(for…](https://github.com/unslothai/unsloth/commit/4e8a4ee64b611ada1475051479ef63b295af9414) | danielhanchen |
| 2026-12-16 | [Keep the PiSSA residual base when TRL copies the adapter into a ref a…](https://github.com/unslothai/unsloth/commit/9da84014f30a316017c0f9816d1698762276c110) | danielhanchen |
| 2026-12-16 | [Studio video: seam-free tiles for the Wan, Cosmos3 and HunyuanVideo-1…](https://github.com/unslothai/unsloth/commit/7421454e984d12b4904f5e858e806310e98203b5) | danielhanchen |
| 2026-12-16 | [device_map="unsloth" / "unsloth_balanced": plan each card from the pr…](https://github.com/unslothai/unsloth/commit/4cb9debe29c3006975cc53a61ea0c667d3b8f944) | danielhanchen |
| 2026-12-16 | [Expert parallel: start every expert replica from the first replica's …](https://github.com/unslothai/unsloth/commit/26faf0c171ebfd449a4d1aa8da8fa3c9d94d77c1) | danielhanchen |
| 2026-12-16 | [QAT: warn when qat_scheme fake-quantizes no layer instead of training…](https://github.com/unslothai/unsloth/commit/d5b41c38433e6e1742ae878b52b1d55d5e18ac8a) | danielhanchen |
| 2026-12-16 | [Studio: 48K Qwen4 Q4 context on 8-10 GB CUDA cards with a 28K residen…](https://github.com/unslothai/unsloth/commit/130c8d9c81957ae208a478b160880b95b65dd6f9) | danielhanchen |
| 2026-12-16 | [Studio: keep model-generated chat titles after leading blank lines (#…](https://github.com/unslothai/unsloth/commit/6d17f6dcfd6ca06a7738e2261d9c6785fd7a9ec7) | airworlds44 |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
