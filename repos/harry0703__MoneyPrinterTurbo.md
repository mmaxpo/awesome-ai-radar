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
| ⭐ **Stars** | 148.9k |
| 🍴 **Forks** | 24.1k |
| 🐞 **Open issues + PRs** | [107](https://github.com/harry0703/MoneyPrinterTurbo/issues) |
| 💻 **Languages** | Python 98% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `tiktok` `ai-video-generator` `content-creation` `ffmpeg` `instagram-reels` `llm` `short-video` `subtitles` `text-to-speech` `video-automation` `video-workflow` `workflow-automation` `youtube-shorts` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2024-03-11 |
| 📦 **Latest release** | [v1.3.12](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.12) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 531.3 MB |

## 📦 Recent releases

### [v1.3.12](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.12)
<sub>2026-12-08 · 4d ago</sub>

> [English](#en-v1.3.12) | [中文](#cn-v1.3.12)
> <h2 id="en-v1.3.12">Highlights</h2>
> - Added the **MoneyPrinterTurbo desktop app** for macOS 14 or later (Apple Silicon), Windows x64, and Ubuntu 22.04 x64. The app runs the existing WebUI and bundles Python, project dependencies, FFmpeg, and ffprobe. Open or change the storage folder from Settings → General.
> - Added **Modelflare text-to-video** as an AI material source in the WebUI, API, and CLI. It defaults to Wan 3.0 Prime and asks for confirmation before submitting paid clip generation.
> - Added **Modelflare, ModelGo, TeamoRouter, TrustedRouter, LLMTR, WorldRouter, and Impact Relay** as LLM providers.
> - Added **Fish Audio S3 Pro** and switched its default voice model to `s3-pro-free`. Existing configurations can still use `s2.1-pro-free`.
> …

### [v1.3.11](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.11)
<sub>2026-11-23 · 19d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [feat(llm): add airub provider](https://github.com/harry0703/MoneyPrinterTurbo/commit/d2a6c3d8c96a98626b860bdf322c05ac0c416ab7) | airub-ru |
| 2026-12-11 | [fix(subtitle): preserve zero-duration Whisper words](https://github.com/harry0703/MoneyPrinterTurbo/commit/d498a7606355b7c816745bf9cadd48a79a1e1a93) | dsmolchanov |
| 2026-12-11 | [docs: update WebUI screenshots](https://github.com/harry0703/MoneyPrinterTurbo/commit/934352ea1250c886b45c616c7b0f539614bcf61b) | harry0703 |
| 2026-12-11 | [refactor: modernize the core and WebUI (#1905)](https://github.com/harry0703/MoneyPrinterTurbo/commit/ab566a2129f54bf7322336db095a933ef5833daa) | harry0703 |
| 2026-12-09 | [feat(llm): add Inference.net provider](https://github.com/harry0703/MoneyPrinterTurbo/commit/b70e72ce8a2e1952e67de190d739acfdd39d8078) | atbe |
| 2026-12-09 | [fix(deps): raise filelock floor to patched 4.3.0](https://github.com/harry0703/MoneyPrinterTurbo/commit/026358667bd6906f01bdb76d241db64511cab610) | kingjethro999 |
| 2026-12-09 | [feat(llm): add Brocoding provider](https://github.com/harry0703/MoneyPrinterTurbo/commit/e3084008757742421ff8f3f3f65bcf040017476e) | jukeloxx |
| 2026-12-09 | [chore: update project resources](https://github.com/harry0703/MoneyPrinterTurbo/commit/b2658e142500b5708ea6725eb6ce8126e2f453cd) | harry0703 |
| 2026-12-09 | [fix(upload): report detected image format in extension mismatch](https://github.com/harry0703/MoneyPrinterTurbo/commit/2dd1150b69b3ca4abf1175a366053f49fc719e99) | kingjethro999 |
| 2026-12-09 | [fix(deps): raise PyJWT floor to patched 2.15.0 (#1874)](https://github.com/harry0703/MoneyPrinterTurbo/commit/092d154eaf5a6297bd0b2b4e85a2545ea2469e25) | kingjethro999 |

[See all commits ↗](https://github.com/harry0703/MoneyPrinterTurbo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
```
