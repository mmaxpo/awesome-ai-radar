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
| ⭐ **Stars** | 86.8k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.945-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1688.8 MB |
| 🌐 **Website** | https://unsloth.ai |

## 📦 Recent releases

### [v0.1.945-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta) — Creative Studio Fixes + Faster Qwen4
<sub>2026-12-31 · yesterday</sub>

> This is a follow-up to [Unsloth Creative Studio](https://unsloth.ai/creative) with 350+ improvements and fixes. Models start faster the first time, your work on the Images, Video and Audio pages is kept, and Qwen4 is faster on more GPUs.
> https://github.com/user-attachments/assets/bb962a30-ba1f-4339-9bb3-44f294c793ef
> **Highlights**
> - **350+ improvements, bug fixes** across images, video, audio, chat, training, inference
> - **Faster first load** - Models no longer wait for a full file check before they start
> - **API Usage** - Local API, ChatGPT, Claude and other models now have usage tracking
> …

### [v0.1.944-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.944-beta) — Meet Unsloth Creative Studio
<sub>2026-12-30 · 2d ago</sub>

> Images, Video and Audio creation are now in [Unsloth's Creative Studio](https://unsloth.ai/creative) - a unified interface for image, video editing & generation, music, voice cloning, audio generation and much more!
> https://github.com/user-attachments/assets/bb962a30-ba1f-4339-9bb3-44f294c793ef
> **Highlights**
> - **Creative Studio** - unified interface to generate images, videos, audio. Blog: https://unsloth.ai/creative
> - MiniMax-H3 & Image, FLUX-3, Qwen-Image-2.1, LTX-2.5, Kokoro, Qwen TTS
> - **GGUF safety scanner** - Scans chat templates before executing them
> …

### [Windows-signed-files](https://github.com/unslothai/unsloth/releases/tag/Windows-signed-files) — Windows: signed library files
<sub>2026-12-30 · 3d ago</sub>

> Signed copies of the Windows libraries that Unsloth installs. This is not a version of Unsloth, there is nothing to install from here.
> Windows with Smart App Control can refuse a library without a signature, and most Python packages ship theirs unsigned. Versions of Unsloth after v0.1.943-beta take the same file with the Unsloth certificate from this page. A copy is used only when it is byte for byte the installed file plus the certificate. PCs without Smart App Control download nothing from here.
> `signed_files.json` is the list that Unsloth reads, `SOURCES.md` names the package, version and address of every file.

### [v0.1.943-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta) — Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video
<sub>2026-12-28 · 4d ago</sub>

> Images, Video and Audio are now one creative studio, with a new design and all your favorites in one place. Edit any picture in place, turn it into a video, or make podcasts, stories, songs and sound effects in the new Audio page. Unsloth is also faster on NVIDIA, AMD and Windows. There's lots more coming!
> **Highlights**
> - Introducing new [Unsloth Dynamic v3.5](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs) Qwen4: the strongest GGUFs overall on Terminal Bench 4.1
> - **1,000+ improvements and fixes** across reliability, UI, speed, training and installation
> - **New [Audio](https://unsloth.ai/docs/desktop#transcribe-generate-audio) page** for speech, podcasts, stories, voices, music, sound effects and transcripts
> - **New [Images + Video](https://unsloth.ai/docs/basics/diffusion-image) pages** with one gallery, one prompt bar, favorites and starter models that fit your computer
> …

### [v0.1.942-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.942-beta) — Git in Chat + New Side Panel + Folders
<sub>2026-12-24 · 9d ago</sub>

> You can now work in your own folders, then commit, push and browse your Git history without leaving the chat. A new side panel keeps your files, changes and side chats next to the conversation, and Activity brings everything about a chat together in one place. There's lots more coming!
> https://github.com/user-attachments/assets/d40b20e3-50e7-42ea-ba3c-2f58d82fb4de
> **Highlights**
> - **200+ Bug fixes** Reliability, UI, UX, speed and installation fixes
> - **Git in chat** lets you commit, push, switch branches & browse commit histories
> - **2.8x Faster [Muse Glimmer](https://unsloth.ai/docs/models/muse-glimmer)** on AMD and 1.5x on Mac
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Studio on Radeon cards with ROCm: DeepSeek V4.1 keeps more video memo…](https://github.com/unslothai/unsloth/commit/47495710cfb424b7ecbda5b5dde2862de9d45f19) | danielhanchen |
| 2027-01-02 | [Studio: pictures with a transparent palette keep their transparency w…](https://github.com/unslothai/unsloth/commit/1f4232d006f0740dfb79ee339407f3fe11b1b259) | danielhanchen |
| 2027-01-02 | [SFT no longer trains the padding of rows that were padded before trai…](https://github.com/unslothai/unsloth/commit/143556b5ca0edc5ccfb411fa716fb672979ce7e1) | danielhanchen |
| 2027-01-02 | [Studio Images: Ideogram 4 loads from a single .safetensors or GGUF fi…](https://github.com/unslothai/unsloth/commit/b9b8354a9b7915e56caa5e93d4f283ad753a496a) | danielhanchen |
| 2027-01-02 | [Studio Embeddings: an evaluation file whose scores are called `score`…](https://github.com/unslothai/unsloth/commit/ec082cdc8f810a76d0bf5d175f32948c724ad33e) | danielhanchen |
| 2027-01-02 | [Studio Video: refuse upscalers, Ovi and audio-only files before the d…](https://github.com/unslothai/unsloth/commit/c53c3270a80cc21f5933dd73414a75de96b3d1f6) | danielhanchen |
| 2027-01-02 | [Keep the installer launcher test out of the real home folder (#29484)](https://github.com/unslothai/unsloth/commit/f5746d68514745db51775f026cd68f4adfc50db1) | shimmyshimmer |
| 2027-01-02 | [Mac: UnslothVisionDataCollator(train_on_responses_only = True) works …](https://github.com/unslothai/unsloth/commit/9acb7c5c6b1924e0b0cb874bebcac95aecfa3f70) | danielhanchen |
| 2027-01-02 | [Studio Images: Qwen-Image-2.1 without PyTorch reads the prompt with a…](https://github.com/unslothai/unsloth/commit/82853abd104d61440c6a4cbe6981fc762cb7c34f) | danielhanchen |
| 2027-01-02 | [Studio: tools and JSON schemas no longer halve the speed of drafts wh…](https://github.com/unslothai/unsloth/commit/6cf15a24bd59f3a6d8e89a958e0a6c2f87e3bb6c) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
