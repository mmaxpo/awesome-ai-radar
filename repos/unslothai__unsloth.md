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
| ⭐ **Stars** | 85.8k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [Windows-signed-files](https://github.com/unslothai/unsloth/releases/tag/Windows-signed-files) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1524.2 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [Windows-signed-files](https://github.com/unslothai/unsloth/releases/tag/Windows-signed-files) — Windows: signed library files
<sub>2026-12-30 · today</sub>

> Signed copies of the Windows libraries that Unsloth installs. This is not a version of Unsloth, there is nothing to install from here.
> Windows with Smart App Control can refuse a library without a signature, and most Python packages ship theirs unsigned. Versions of Unsloth after v0.1.943-beta take the same file with the Unsloth certificate from this page. A copy is used only when it is byte for byte the installed file plus the certificate. PCs without Smart App Control download nothing from here.
> `signed_files.json` is the list that Unsloth reads, `SOURCES.md` names the package, version and address of every file.

### [v0.1.943-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta) — Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video
<sub>2026-12-28 · yesterday</sub>

> Images, Video and Audio are now one creative studio, with a new design and all your favorites in one place. Edit any picture in place, turn it into a video, or make podcasts, stories, songs and sound effects in the new Audio page. Unsloth is also faster on NVIDIA, AMD and Windows. There's lots more coming!
> **Highlights**
> - Introducing new [Unsloth Dynamic v3.5](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs) Qwen4: the strongest GGUFs overall on Terminal Bench 4.1
> - **1,000+ improvements and fixes** across reliability, UI, speed, training and installation
> - **New [Audio](https://unsloth.ai/docs/desktop#transcribe-generate-audio) page** for speech, podcasts, stories, voices, music, sound effects and transcripts
> - **New [Images + Video](https://unsloth.ai/docs/basics/diffusion-image) pages** with one gallery, one prompt bar, favorites and starter models that fit your computer
> …

### [v0.1.942-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.942-beta) — Git in Chat + New Side Panel + Folders
<sub>2026-12-24 · 6d ago</sub>

> You can now work in your own folders, then commit, push and browse your Git history without leaving the chat. A new side panel keeps your files, changes and side chats next to the conversation, and Activity brings everything about a chat together in one place. There's lots more coming!
> https://github.com/user-attachments/assets/d40b20e3-50e7-42ea-ba3c-2f58d82fb4de
> **Highlights**
> - **200+ Bug fixes** Reliability, UI, UX, speed and installation fixes
> - **Git in chat** lets you commit, push, switch branches & browse commit histories
> - **2.8x Faster [Muse Glimmer](https://unsloth.ai/docs/models/muse-glimmer)** on AMD and 1.5x on Mac
> …

### [v0.1.941-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta) — Git in Chat + New Side Panel + Folders _(pre-release)_
<sub>2026-12-23 · 6d ago</sub>

> You can now work in your own folders, then commit, push and browse your Git history without leaving the chat. A new side panel keeps your files, changes and side chats next to the conversation, and Activity brings everything about a chat together in one place. There's lots more coming!
> https://github.com/user-attachments/assets/d40b20e3-50e7-42ea-ba3c-2f58d82fb4de
> **Highlights**
> - **Git in chat** lets you commit, push, switch branches & browse commit histories
> - **2.8x Faster [Muse Glimmer](https://unsloth.ai/docs/models/muse-glimmer)** on AMD and 1.5x on Mac
> - **New side panel** with your files, changes, side chats and a live GPU and memory monitor
> …

### [v0.1.940-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) — Compaction Improvements
<sub>2026-12-21 · 8d ago</sub>

> You can now choose auto-compaction thresholds, and compaction has greately improved allowing graceful recovery across running tool calls, file edits and reasoning,. Also connect Claude Desktop and Claude CLI to your local model via Unsloth
> **Highlights**
> - **More accurate + adjustable Auto-compact**: tools, writes, reasoning resumes smoothly + set manually
> - **Claude Desktop**: Settings > Agents or `unsloth start claude --app`
> - **Muse Glimmer 1.5 + vision** - 17GB RAM [Guide](https://unsloth.ai/docs/models/muse-glimmer) · [GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) 200-300 tok/s RTX 5090
> - **Faster NemoChonk**: about 2x faster replies for small GPUs - [Guide](https://unsloth.ai/docs/models/mistral-5-nemochonk) · [GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Studio: a short question for PyTorch, and the full list of image and …](https://github.com/unslothai/unsloth/commit/1c354516c3b93c6c4bbcc48fabf717a77d1a51a5) | danielhanchen |
| 2026-12-30 | [Studio: surface audio sub-modes with intent strip and quick switcher …](https://github.com/unslothai/unsloth/commit/ffc4c14b258b7eea7750e6039bca496b079165c7) | Etherll |
| 2026-12-30 | [Versioning](https://github.com/unslothai/unsloth/commit/2b4810ff7fd0042285ef34b39b1ed5a909496afa) | danielhanchen |
| 2026-12-30 | [INT8 models with layers on disk load on Transformers 5 (#28564)](https://github.com/unslothai/unsloth/commit/855ea05ea91419986c27ff07f2071bfa61471a92) | danielhanchen |
| 2026-12-30 | [16-bit linears of offloaded layers can train in int8 (opt-in): up to …](https://github.com/unslothai/unsloth/commit/1a52d5272896025db1e177c0d978481799094b1c) | danielhanchen |
| 2026-12-30 | [Studio images and video: open on the grid again, click pictures on ev…](https://github.com/unslothai/unsloth/commit/7b0301bae9cf47bf1cf0eb31a93a2172c70ed807) | shimmyshimmer |
| 2026-12-30 | [CI tests no longer depend on test order, free memory or the Hub (#28533)](https://github.com/unslothai/unsloth/commit/84d6f2edab8ea9cdf8148bec842eb54cc03838d3) | danielhanchen |
| 2026-12-30 | [Backend CI: a pull request runs only the test files its change can af…](https://github.com/unslothai/unsloth/commit/2c639cc7cffefda47e9cc889c68500cb39e173b9) | danielhanchen |
| 2026-12-30 | [Studio Video: MiniMax-H3 settings that can never draw on this card ar…](https://github.com/unslothai/unsloth/commit/109d546082fc6fe566d7822b8822507fa1c9ae55) | danielhanchen |
| 2026-12-30 | [Studio images and video: the step count of a running picture is large…](https://github.com/unslothai/unsloth/commit/fe15907245c47bb27786799b6b2c50cad96283c7) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
