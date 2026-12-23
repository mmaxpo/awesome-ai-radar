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
| ⭐ **Stars** | 85.0k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.940-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1109.3 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.940-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) — Compaction Improvements
<sub>2026-12-21 · yesterday</sub>

> You can now choose auto-compaction thresholds, and compaction has greately improved allowing graceful recovery across running tool calls, file edits and reasoning,. Also connect Claude Desktop and Claude CLI to your local model via Unsloth
> **Highlights**
> - **More accurate + adjustable Auto-compact**: tools, writes, reasoning resumes smoothly + set manually
> - **Claude Desktop**: Settings > Agents or `unsloth start claude --app`
> - **Muse Glimmer 1.5 + vision** - 17GB RAM [Guide](https://unsloth.ai/docs/models/muse-glimmer) · [GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) 200-300 tok/s RTX 5090
> - **Faster NemoChonk**: about 2x faster replies for small GPUs - [Guide](https://unsloth.ai/docs/models/mistral-5-nemochonk) · [GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)
> …

### [v0.1.939-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.939-beta) — Meta Muse Glimmer 1.5
<sub>2026-12-19 · 4d ago</sub>

> Run Meta's new **[Muse Glimmer 1.5](https://unsloth.ai/docs/models/muse-glimmer)** locally in Unsloth, a 30B vision model for coding and AI agents with a 1M+ token context window.
> We also support Mistral 5's **NemoChonk Nano**, a 95B MoE model with just 6.7B active parameters.
> **Highlights**
> - **Muse Glimmer 1.5 + vision** - 17GB RAM [Guide](https://unsloth.ai/docs/models/muse-glimmer) · [GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) 200 tok/s RTX 5090
> - **Mistral 5 Nano NemoChonk** - [GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) - 172 tok/s RTX 5090
> - 250+ bug fixes training, UI, UX, reload, inference bug fixes
> …

### [v0.1.937-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.937-beta) — Connect Apps + Christmas Themes 🎄
<sub>2026-12-18 · 5d ago</sub>

> Connect 26 apps directly to Unsloth, including GitHub, Notion, Linear, Google Workspace and Telegram.
> You can also @mention skills in chat and choose from 11 Christmas and Winter themes.
> **Highlights**
> - **100+ bug fixes** training, UI, UX, reload, inference bug fixes
> - **Faster inference** 1.3x DeepSeek V4, Qwen4 prompt processing
> - **Mistral NemoChonk** Preliminary support + GGUFs
> …

### [v0.1.936-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta) — Connect Apps + Christmas Themes 🎄
<sub>2026-12-17 · 5d ago</sub>

> Connect 26 apps directly to Unsloth, including GitHub, Notion, Linear, Google Workspace and Telegram.
> You can also @mention skills in chat and choose from 11 Christmas and Winter themes.
> **Highlights**
> - **Connect 26 apps** and choose which tools your models can use
> - **Christmas and Winter themes** with snow, lights and frost
> - **@Mention skills** and features directly in chat
> …

### [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) — DeepSeek-V4.1-Flash-1214 + New Menu
<sub>2026-12-15 · 8d ago</sub>

> Unsloth now supports **[DeepSeek-V4.1-Flash-1214](https://unsloth.ai/docs/models/deepseek-v4.1-flash)** fast inference with automatic MoE + engram offloading. We also have a redesigned composer `+` menu with search, custom ordering, and in-chat image generation. Also new: Assistants, multi-model group chats, Ideogram 4.6 dev, QAT distillation, DSpark drafters, and faster FLUX.3 Klein and MiniMax-H3.
> <img width="500" alt="new menu" src="https://unsloth.ai/docs/~gitbook/image?url=https%3A%2F%2F3215535692-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxhOjnexMCB3dmuQFQ2Zq%252Fuploads%252FUfUSi6ktWgYxHqOFZthv%252FUnsloth-Winter-Glass-Prefilled-12s.gif%3Falt%3Dmedia%26token%3D4a41d1bd-8c89-45e5-87db-615047d0274d&width=768&dpr=3&quality=100&sign=e4221fd5f73363ee99706b8625876e37&sv=3" />
> **Highlights**
> * **DeepSeek-V4.1-Flash-1214:** Run locally from 64 GB RAM + VRAM with Engram on SSD - [Guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash) · [GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF)
> * **Redesigned composer `+` menu:** Sections, search, show/hide toggles, custom ordering, quick MCP access, `Cmd+U` file attach, and **Create image** straight from chat without switching off your active chat model.
> * **Assistants:** Dedicated page for reusable task helpers with templates, custom chat defaults, and preferred models.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Studio: check the recorded checksums of the Qwen-Image-2.1 Turbo and …](https://github.com/unslothai/unsloth/commit/a8ab73ec0ca24c801af33ffa5ca69bfbf68e69a9) | danielhanchen |
| 2026-12-23 | [4-bit models that land on the CPU as a whole say so at load, and are …](https://github.com/unslothai/unsloth/commit/954f0ac4f5c33b25265ade9bf22b3322e5f42469) | danielhanchen |
| 2026-12-23 | [Studio: use the DFlash drafter for Muse Glimmer in Auto on Macs (#25251)](https://github.com/unslothai/unsloth/commit/54b9c4399ad94686451372f6eae636ae9ef82ba3) | danielhanchen |
| 2026-12-23 | [Tests: gfx11 wide head tests pass on a CPU-only PyTorch (#25344)](https://github.com/unslothai/unsloth/commit/93935b8d363d2fd3c8c7ec1c41b386b86f7f853f) | danielhanchen |
| 2026-12-23 | [pip extras and auto-install support PyTorch 2.15 and 2.16, and CUDA 1…](https://github.com/unslothai/unsloth/commit/e14b2eb99c6b2e9c06e74e3a124a9620b3e803e5) | danielhanchen |
| 2026-12-23 | [Reward and classifier models: score on a T4 after training, and load …](https://github.com/unslothai/unsloth/commit/debabf6cd4fca63369a91b5c1e339e4e6b3581b2) | danielhanchen |
| 2026-12-23 | [Studio: LTX-2.3 video renders 14 to 18% faster on T4 and RTX 20 cards…](https://github.com/unslothai/unsloth/commit/5d5e0d7e7c23fedf7100dde719bcea386c3dc740) | danielhanchen |
| 2026-12-23 | [Unsloth: show Git actions, commit history and Activity in the side pa…](https://github.com/unslothai/unsloth/commit/610da1ebd7f1f4c5dea6fee84811d0307831fe58) | shimmyshimmer |
| 2026-12-23 | [Studio: MiniMax-H3-Image downloads its text encoder in the load, not …](https://github.com/unslothai/unsloth/commit/308da0d8bcfe9206114c65a3e25d6361f3d7332a) | danielhanchen |
| 2026-12-23 | [Unsloth: keep project folders connected on Docker and Colab (#25331)](https://github.com/unslothai/unsloth/commit/287a56ca39ecf26ebb597b40626c9b6bdd7a1469) | shimmyshimmer |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
