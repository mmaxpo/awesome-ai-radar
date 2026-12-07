# harry0703/MoneyPrinterTurbo

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/harry0703/MoneyPrinterTurbo)

> 利用 AI 大模型和自动化工作流，根据主题或关键词一键生成高清短视频。Generate HD short videos from a topic or keyword with an automated AI workflow.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | Generates short-form videos with AI from a topic |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 148.2k |
| 🍴 **Forks** | 23.9k |
| 🐞 **Open issues + PRs** | [94](https://github.com/harry0703/MoneyPrinterTurbo/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `tiktok` `ai-video-generator` `content-creation` `ffmpeg` `instagram-reels` `llm` `short-video` `subtitles` `text-to-speech` `video-automation` `video-workflow` `workflow-automation` `youtube-shorts` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2024-03-11 |
| 📦 **Latest release** | [v1.3.11](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.11) — 2026-11-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 530.5 MB |

## 📦 Recent releases

### [v1.3.11](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.11)
<sub>2026-11-23 · 14d ago</sub>

> [English](#en-v1.3.11) | [中文](#cn-v1.3.11)
> <h2 id="en-v1.3.11">Highlights</h2>
> - Added **[Aigei](https://www.aigei.com/?utm_source=github&utm_medium=sponsorship&utm_campaign=moneyprinterturbo)** as a stock video source.
> - Added **useapi.net** as a source for AI video and images.
> - Added **APINEBULA, APIXO Responses, AtmoRouter, and MartLLM** (formerly UberLLM) as LLM providers.
> - Improved **local rendering performance** by reducing per-frame compositing work for subtitles, letterboxing, and slide transitions.
> …

### [v1.3.10](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.10)
<sub>2026-11-07 · 1mo ago</sub>

> [English](#en-v1.3.10) | [中文](#cn-v1.3.10)
> <h2 id="en-v1.3.10">Highlights</h2>
> - Added **OpenAI Codex subscription access** with device-code sign-in and dynamic model selection, plus a separate **ChatGPT Native OAuth** provider. Native OAuth availability depends on account eligibility; existing Codex sign-in remains independent.
> - Added **Codex image generation** as a material source. Text and image generation can share the application's Codex login, and generated images support the existing static and slow zoom effects.
> - Added **Infistar and Jalapeno Cloud** for LLM and video generation, alongside **Runcrate, CloudGPU, and cheapaimodel** LLM providers.
> - Improved **long-running video generation feedback** with generation stages, elapsed time, and polling status. Task tracking survives page refreshes and temporary query failures, with protection against duplicate submissions.
> …

### [v1.3.9](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.9)
<sub>2026-10-21 · 1mo ago</sub>

> [English](#en-v1.3.9) | [中文](#cn-v1.3.9)
> <h2 id="en-v1.3.9">Highlights</h2>
> - Added official **`mpt` pip packaging**. Start the WebUI with `mpt webui` or generate videos with `mpt cli`.
> - Added **static and slow zoom image effects** for local and AI-generated images. Slow zoom remains the default.
> - Added Kimi Code subscription access with browser authorization, alongside improvements to the sign-in dialog, status updates, and cancellation.
> - Added an optional **local SDXL image server** for the OpenAI-compatible image material workflow, with idle GPU offloading.
> …

### [v1.3.8](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.8)
<sub>2026-10-03 · 2mo ago</sub>

> [English](#en-v1.3.8) | [中文](#cn-v1.3.8)
> <h2 id="en-v1.3.8">Highlights</h2>
> - Added continuous progress reporting during stock footage downloads, clip processing, and final rendering, with task logs from background helper threads visible in the WebUI.
> - Added configurable stock material and clip rendering concurrency. Stock material concurrency applies to Pexels, Pixabay, and Coverr; both settings default to **1 (serial processing)**.
> - Added VoxCPM reference-audio voice cloning and optional delivery conditioning to carry over pacing and emotion, with local Whisper transcription for editable reference transcripts.
> - Added Fluxion AI, Cheaper Inference, Requesty, FutureInfra, Y-API, and iFlytek Spark (Astron MaaS) LLM providers.
> …

### [v1.3.7](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.7)
<sub>2026-09-13 · 2mo ago</sub>

> [English](#en-v1.3.7) | [中文](#cn-v1.3.7)
> <h2 id="en-v1.3.7">Highlights</h2>
> - Added word-by-word subtitles and a pop-up spring animation, with independent controls for display mode and animation in the WebUI.
> - Added preset background music selection with in-browser audio preview, so you can listen before generating a video.
> - Added native pauses to scripts with Azure TTS V1 (Edge TTS): use `[pause: 2s]` or `[停顿: 2s]` to insert silence while keeping narration and subtitles aligned.
> - Added Kokoro and VoxCPM TTS providers. Kokoro supports a self-hosted OpenAI-compatible service and automatically loads the server's voice list.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [fix(i18n): correct and unify Korean WebUI strings](https://github.com/harry0703/MoneyPrinterTurbo/commit/79f2496a94d65d8b6ffb084997de5495f7384d4b) | CokeRoach |
| 2026-12-07 | [fix(cli): keep the subfolder of a nested subtitle font](https://github.com/harry0703/MoneyPrinterTurbo/commit/fc813171f0b4e0d9f7dfcbea539c0735ed492cef) | nurlanmnn |
| 2026-12-07 | [fix(llm): move FutureInfra and LiteLLM defaults to GPT-6 Luna](https://github.com/harry0703/MoneyPrinterTurbo/commit/ba875710939aed68eaf07abd107958508feae65a) | CodeWithEugene |
| 2026-12-07 | [feat(llm): add Modelflare and ModelGo providers](https://github.com/harry0703/MoneyPrinterTurbo/commit/b097bebe2af6384c3ef75160cdb1226c02542cc9) | harry0703 |
| 2026-12-07 | [chore: update project resources](https://github.com/harry0703/MoneyPrinterTurbo/commit/57b81b6c527122532b19ad1e0ced8b8e56a95b3c) | harry0703 |
| 2026-12-03 | [feat(tts): add Fish Audio S3 Pro and default to s3-pro-free](https://github.com/harry0703/MoneyPrinterTurbo/commit/0be66770674d811ae742798444a69544a29512fb) | lumpinif |
| 2026-12-03 | [fix(redis): recover expired worker tasks (#1811)](https://github.com/harry0703/MoneyPrinterTurbo/commit/5c6f14f370ec2aa606c02ee8e0c38603f81aeced) | HEOJUNFO |
| 2026-12-03 | [fix(voice): send speed 1.0 to SiliconFlow when voice_rate is null](https://github.com/harry0703/MoneyPrinterTurbo/commit/ce2c0984e7733b0d407c8fdaf14cd7552117890a) | nurlanmnn |
| 2026-12-01 | [fix(project): align local scenes with video frame boundaries](https://github.com/harry0703/MoneyPrinterTurbo/commit/7248b48f4ce89b1601f5aedc07b629792e0d5087) | Lanqiao-Luca |
| 2026-11-30 | [fix(video): cover the narration when clips are written a frame short](https://github.com/harry0703/MoneyPrinterTurbo/commit/d4ba1f9205a3cc4be400226a43f8f40d0f796a3c) | HEOJUNFO |

[See all commits ↗](https://github.com/harry0703/MoneyPrinterTurbo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
```
