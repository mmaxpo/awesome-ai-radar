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
| ⭐ **Stars** | 151.6k |
| 🍴 **Forks** | 24.5k |
| 🐞 **Open issues + PRs** | [140](https://github.com/harry0703/MoneyPrinterTurbo/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `tiktok` `ai-video-generator` `content-creation` `ffmpeg` `instagram-reels` `llm` `short-video` `subtitles` `text-to-speech` `video-automation` `video-workflow` `workflow-automation` `youtube-shorts` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2024-03-11 |
| 📦 **Latest release** | [v1.3.14](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.14) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 534.3 MB |

## 📦 Recent releases

### [v1.3.14](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.14)
<sub>2026-12-26 · 5d ago</sub>

> [English](#en-v1.3.14) | [中文](#cn-v1.3.14)
> <h2 id="en-v1.3.14">Highlights</h2>
> - Added **HotAPI** for script and video generation. Use one API key for both, or set a separate key for video. Text-to-video defaults to MiniMax H3 and also supports Seedance 2.0 Mini, Seedance 2.6 Flash, Seedance 2.6, Wan 3.0, HappyWan, and Berry 1.0. Paid video generation requires confirmation.
> - Added **Yir, ImagineArt, Pixel Router, and MartLLM** as text-to-video sources. **Jalapeno Cloud** now supports MiniMax H3 and HappyWan alongside Seedance 2.5. Selecting a model fills in its API endpoint and preserves custom proxy URLs.
> - Added **ClipCloud** as an AI image source. Generate an image for each script segment and turn it into a video clip. Choose a style or let the app pick one based on the video’s aspect ratio.
> - Added **voiceovers and AI background music via useapi.net**. Choose voices from Kling, Google Vids, MiniMax, or Mureka. Describe the music style to generate an instrumental track for each video. The CLI asks for confirmation before submitting paid audio jobs.
> …

### [v1.3.13](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.13)
<sub>2026-12-15 · 16d ago</sub>

> [English](#en-v1.3.13) | [中文](#cn-v1.3.13)
> <h2 id="en-v1.3.13">Highlights</h2>
> - Redesigned **provider settings** in the WebUI and desktop app. Open settings directly from the LLM, material source, or voiceover selector. Search providers, filter by configuration status, and see which provider is in use.
> - Added a **searchable voice picker**. Search by name, language, or model and filter by region, voice type, or gender where supported. Changing filters keeps your current voice selected.
> - Improved **generation progress and task management**. Follow each step from script generation to rendering, view logs, and copy remote task IDs. Task history now supports pagination and asks for confirmation before deleting a task and its files.
> - Added **HiAPI** for text and video generation in the WebUI, API, and CLI. Text-to-video defaults to Seedance 2.0 Mini and also supports Seedance 2.0 Fast, Seedance 2.0, Seedance 2.5, and LTX 2.5 Fast. Paid video generation requires confirmation.
> …

### [v1.3.12](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.12)
<sub>2026-12-08 · 23d ago</sub>

> [English](#en-v1.3.12) | [中文](#cn-v1.3.12)
> <h2 id="en-v1.3.12">Highlights</h2>
> - Added the **MoneyPrinterTurbo desktop app** for macOS 14 or later (Apple Silicon), Windows x64, and Ubuntu 22.04 x64. The app runs the existing WebUI and bundles Python, project dependencies, FFmpeg, and ffprobe. Open or change the storage folder from Settings → General.
> - Added **Modelflare text-to-video** as an AI material source in the WebUI, API, and CLI. It defaults to Wan 3.0 Prime and asks for confirmation before submitting paid clip generation.
> - Added **Modelflare, ModelGo, TeamoRouter, TrustedRouter, LLMTR, WorldRouter, and Impact Relay** as LLM providers.
> - Added **Fish Audio S3 Pro** and switched its default voice model to `s3-pro-free`. Existing configurations can still use `s2.1-pro-free`.
> …

### [v1.3.11](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.11)
<sub>2026-11-23 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Merge pull request #2064 from tanecoli/fix/skip-empty-subtitle-overlay](https://github.com/harry0703/MoneyPrinterTurbo/commit/bcd9bdb78fa761ffbdb95edc864330a5a577e914) | harry0703 |
| 2026-12-30 | [fix(subtitle): render missing numeric glyphs](https://github.com/harry0703/MoneyPrinterTurbo/commit/3146d4870c988af4fca3f9cd49d062c91fee7d17) | harry0703 |
| 2026-12-30 | [fix(subtitle): render missing numeric glyphs](https://github.com/harry0703/MoneyPrinterTurbo/commit/66d58f88df358bc9f32c94ead3a6baa04858ab09) | harry0703 |
| 2026-12-30 | [Merge pull request #2072 from liugedragon/fix/webui-task-folder-uris](https://github.com/harry0703/MoneyPrinterTurbo/commit/71cff67175794ead22dc868a9cca939ccd628187) | harry0703 |
| 2026-12-30 | [Merge pull request #2075 from Aman4563/fix/webui-saved-font-size](https://github.com/harry0703/MoneyPrinterTurbo/commit/57adee5dcdae0621707de2151a1422af32e69111) | harry0703 |
| 2026-12-30 | [Merge pull request #2087 from liugedragon/fix/reject-empty-project-re…](https://github.com/harry0703/MoneyPrinterTurbo/commit/9f5bcc7e2e392539155acba02ed4770da188531e) | harry0703 |
| 2026-12-30 | [Merge pull request #2065 from liugedragon/fix/reject-partial-project-…](https://github.com/harry0703/MoneyPrinterTurbo/commit/ff83ef7cc22056566a018041d0e7bac31e1db1ce) | harry0703 |
| 2026-12-30 | [Merge pull request #2088 from iskhakovzak/fix/whisper-caption-abbrevi…](https://github.com/harry0703/MoneyPrinterTurbo/commit/b598486033561b5e9291fa30d9e8dc3d94868902) | harry0703 |
| 2026-12-30 | [Merge pull request #2085 from Jameslaim/fix/indic-abbreviations](https://github.com/harry0703/MoneyPrinterTurbo/commit/8ba1ab4699df572b9cb0565647b9a51889792e37) | harry0703 |
| 2026-12-30 | [Merge pull request #2083 from liugedragon/fix/wrap-decomposed-hangul-…](https://github.com/harry0703/MoneyPrinterTurbo/commit/85a1252df9e47675312ebae357f2dfe0fb205d67) | harry0703 |

[See all commits ↗](https://github.com/harry0703/MoneyPrinterTurbo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
```
