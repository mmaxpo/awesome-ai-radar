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
| ⭐ **Stars** | 149.9k |
| 🍴 **Forks** | 24.2k |
| 🐞 **Open issues + PRs** | [110](https://github.com/harry0703/MoneyPrinterTurbo/issues) |
| 💻 **Languages** | Python 98% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `tiktok` `ai-video-generator` `content-creation` `ffmpeg` `instagram-reels` `llm` `short-video` `subtitles` `text-to-speech` `video-automation` `video-workflow` `workflow-automation` `youtube-shorts` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2024-03-11 |
| 📦 **Latest release** | [v1.3.13](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.13) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 532.1 MB |

## 📦 Recent releases

### [v1.3.13](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.13)
<sub>2026-12-15 · 5d ago</sub>

> [English](#en-v1.3.13) | [中文](#cn-v1.3.13)
> <h2 id="en-v1.3.13">Highlights</h2>
> - Redesigned **provider settings** in the WebUI and desktop app. Open settings directly from the LLM, material source, or voiceover selector. Search providers, filter by configuration status, and see which provider is in use.
> - Added a **searchable voice picker**. Search by name, language, or model and filter by region, voice type, or gender where supported. Changing filters keeps your current voice selected.
> - Improved **generation progress and task management**. Follow each step from script generation to rendering, view logs, and copy remote task IDs. Task history now supports pagination and asks for confirmation before deleting a task and its files.
> - Added **HiAPI** for text and video generation in the WebUI, API, and CLI. Text-to-video defaults to Seedance 2.0 Mini and also supports Seedance 2.0 Fast, Seedance 2.0, Seedance 2.5, and LTX 2.5 Fast. Paid video generation requires confirmation.
> …

### [v1.3.12](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.12)
<sub>2026-12-08 · 12d ago</sub>

> [English](#en-v1.3.12) | [中文](#cn-v1.3.12)
> <h2 id="en-v1.3.12">Highlights</h2>
> - Added the **MoneyPrinterTurbo desktop app** for macOS 14 or later (Apple Silicon), Windows x64, and Ubuntu 22.04 x64. The app runs the existing WebUI and bundles Python, project dependencies, FFmpeg, and ffprobe. Open or change the storage folder from Settings → General.
> - Added **Modelflare text-to-video** as an AI material source in the WebUI, API, and CLI. It defaults to Wan 3.0 Prime and asks for confirmation before submitting paid clip generation.
> - Added **Modelflare, ModelGo, TeamoRouter, TrustedRouter, LLMTR, WorldRouter, and Impact Relay** as LLM providers.
> - Added **Fish Audio S3 Pro** and switched its default voice model to `s3-pro-free`. Existing configurations can still use `s2.1-pro-free`.
> …

### [v1.3.11](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.11)
<sub>2026-11-23 · 27d ago</sub>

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
<sub>2026-10-21 · 2mo ago</sub>

> [English](#en-v1.3.9) | [中文](#cn-v1.3.9)
> <h2 id="en-v1.3.9">Highlights</h2>
> - Added official **`mpt` pip packaging**. Start the WebUI with `mpt webui` or generate videos with `mpt cli`.
> - Added **static and slow zoom image effects** for local and AI-generated images. Slow zoom remains the default.
> - Added Kimi Code subscription access with browser authorization, alongside improvements to the sign-in dialog, status updates, and cancellation.
> - Added an optional **local SDXL image server** for the OpenAI-compatible image material workflow, with idle GPU offloading.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [feat(webui): add Ukrainian to script languages](https://github.com/harry0703/MoneyPrinterTurbo/commit/56dcc9e853ba106611f1e9b939b73649f0c1993a) | vksmilestudio |
| 2026-12-20 | [fix(subtitle): keep list numbers with their text](https://github.com/harry0703/MoneyPrinterTurbo/commit/7790dde70e8bbf17bb949e6f92aa565f2b780380) | skssingh-source |
| 2026-12-20 | [fix(voice): parse localized pause durations](https://github.com/harry0703/MoneyPrinterTurbo/commit/d7addd48d474232a4837503a473630a26f3400dd) | nachiiiket |
| 2026-12-20 | [fix(subtitle): keep abbreviations with later words](https://github.com/harry0703/MoneyPrinterTurbo/commit/156f304790e20d25941c641c047e67295e3d7d73) | kwy404 |
| 2026-12-20 | [feat(material): support local WebP images](https://github.com/harry0703/MoneyPrinterTurbo/commit/b9ad319b796a1bd8e7ad3e34589863a16788a8b8) | vksmilestudio |
| 2026-12-20 | [fix(material): flag ImagineArt 408 as unconfirmed](https://github.com/harry0703/MoneyPrinterTurbo/commit/33144833a544479e167c6847c40fe40eaf23e686) | sx4im |
| 2026-12-19 | [feat(material): add ImagineArt video source](https://github.com/harry0703/MoneyPrinterTurbo/commit/0cf43870f54b0b67e5e1b78c9e374ec0861bb641) | sx4im |
| 2026-12-19 | [feat(subtitle): add Whisper language setting](https://github.com/harry0703/MoneyPrinterTurbo/commit/141b7f1f88adc3cfad562b5294426a9f19b645b9) | vybhvdev |
| 2026-12-19 | [feat(llm): add Hopscotch provider](https://github.com/harry0703/MoneyPrinterTurbo/commit/739e93bc28c1e70577d7e6e17f9ed14b4cd97dc6) | robpalumbowow |
| 2026-12-19 | [fix(material): reuse Yir keys on readback failure](https://github.com/harry0703/MoneyPrinterTurbo/commit/a2b269b95cbbce70a3ccd5cb38da1ec14fce0890) | GargantuaX |

[See all commits ↗](https://github.com/harry0703/MoneyPrinterTurbo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
```
