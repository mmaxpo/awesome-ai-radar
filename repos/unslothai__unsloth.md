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
| ⭐ **Stars** | 86.4k |
| 🍴 **Forks** | 8.1k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/unslothai/unsloth/issues) |
| 💻 **Languages** | Python 74% · TypeScript 23% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `fine-tuning` `llama` `llms` `gemma` `unsloth` `llm` `deepseek` `text-to-speech` `tts` `qwen` `agent` `openai` `reinforcement-learning` `self-hosted` `ui` `image-generation` `stable-diffusion` `chatgpt` `ai` `python` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-11-29 |
| 📦 **Latest release** | [v0.1.945-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.945-beta) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1661.7 MB |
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
<sub>2026-12-30 · 2d ago</sub>

> Signed copies of the Windows libraries that Unsloth installs. This is not a version of Unsloth, there is nothing to install from here.
> Windows with Smart App Control can refuse a library without a signature, and most Python packages ship theirs unsigned. Versions of Unsloth after v0.1.943-beta take the same file with the Unsloth certificate from this page. A copy is used only when it is byte for byte the installed file plus the certificate. PCs without Smart App Control download nothing from here.
> `signed_files.json` is the list that Unsloth reads, `SOURCES.md` names the package, version and address of every file.

### [v0.1.943-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.943-beta) — Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video
<sub>2026-12-28 · 3d ago</sub>

> Images, Video and Audio are now one creative studio, with a new design and all your favorites in one place. Edit any picture in place, turn it into a video, or make podcasts, stories, songs and sound effects in the new Audio page. Unsloth is also faster on NVIDIA, AMD and Windows. There's lots more coming!
> **Highlights**
> - Introducing new [Unsloth Dynamic v3.5](https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs) Qwen4: the strongest GGUFs overall on Terminal Bench 4.1
> - **1,000+ improvements and fixes** across reliability, UI, speed, training and installation
> - **New [Audio](https://unsloth.ai/docs/desktop#transcribe-generate-audio) page** for speech, podcasts, stories, voices, music, sound effects and transcripts
> - **New [Images + Video](https://unsloth.ai/docs/basics/diffusion-image) pages** with one gallery, one prompt bar, favorites and starter models that fit your computer
> …

### [v0.1.942-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.942-beta) — Git in Chat + New Side Panel + Folders
<sub>2026-12-24 · 8d ago</sub>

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
| 2027-01-01 | [Studio: one chat set as an extra argument gets its full context again…](https://github.com/unslothai/unsloth/commit/de8d4e9c492c3bd5d064171509cd1a09cf04dc83) | danielhanchen |
| 2027-01-01 | [Tests: four checks no longer depend on test order or timing (#29470)](https://github.com/unslothai/unsloth/commit/92404e74ad50be17f070ce64bac6cbbe91e14ce0) | danielhanchen |
| 2027-01-01 | [Studio: NemoChonk on 24, 16 and 6 GB NVIDIA cards shared with other p…](https://github.com/unslothai/unsloth/commit/6c4b5df1b37dff19e4d99998097786d155e0a8f6) | danielhanchen |
| 2027-01-01 | [GLM-5.3-Flash accepts pictures again and Qwen3.6 tool calls write tru…](https://github.com/unslothai/unsloth/commit/f7dfc3d4aebb8645b0ffb849dcac700c7489abc0) | danielhanchen |
| 2027-01-01 | [Tests: launch plans of a chip with shared memory are skipped where Py…](https://github.com/unslothai/unsloth/commit/d330b587bb5d00b68e82d11a6ba74c4c8fd70c5d) | danielhanchen |
| 2027-01-01 | [Studio: NemoChonk, Flash-Next and Qwen3.6 35B keep free memory on 16 …](https://github.com/unslothai/unsloth/commit/7144bbf456cfa3c5cdf2bca59274419d2d240906) | danielhanchen |
| 2027-01-01 | [Tests: the Docker model cache tests end their background loop (#29497)](https://github.com/unslothai/unsloth/commit/a3a1ce26a3918fe652c5fe537fc31ef2e7b23bbb) | danielhanchen |
| 2027-01-01 | [Studio on Linux: Qwen4 keeps its speed after a long chat on a 16 GB R…](https://github.com/unslothai/unsloth/commit/4de193bf6befff4ae9000f6acb709f5b486d2d0c) | danielhanchen |
| 2027-01-01 | [Studio on Linux: Inkling 2 Mini reads prompts about twice as fast on …](https://github.com/unslothai/unsloth/commit/3b77f9596c3d6af350a72172f8fdea0e79453a6e) | danielhanchen |
| 2027-01-01 | [Studio: MiniMax-H3 clips work on a Linux PC with 48 GB of RAM and lit…](https://github.com/unslothai/unsloth/commit/7ce952ac857af4a088d49d669dc21519ea0951af) | danielhanchen |

[See all commits ↗](https://github.com/unslothai/unsloth/commits)

## ⬇️ Get it

```bash
git clone https://github.com/unslothai/unsloth.git
```
