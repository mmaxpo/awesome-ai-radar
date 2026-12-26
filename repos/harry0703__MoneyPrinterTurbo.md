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
| ⭐ **Stars** | 150.9k |
| 🍴 **Forks** | 24.4k |
| 🐞 **Open issues + PRs** | [119](https://github.com/harry0703/MoneyPrinterTurbo/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `python` `tiktok` `ai-video-generator` `content-creation` `ffmpeg` `instagram-reels` `llm` `short-video` `subtitles` `text-to-speech` `video-automation` `video-workflow` `workflow-automation` `youtube-shorts` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2024-03-11 |
| 📦 **Latest release** | [v1.3.14](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.14) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 533.5 MB |

## 📦 Recent releases

### [v1.3.14](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.14)
<sub>2026-12-26 · today</sub>

> [English](#en-v1.3.14) | [中文](#cn-v1.3.14)
> <h2 id="en-v1.3.14">Highlights</h2>
> - Added **HotAPI** for script and video generation. Use one API key for both, or set a separate key for video. Text-to-video defaults to MiniMax H3 and also supports Seedance 2.0 Mini, Seedance 2.6 Flash, Seedance 2.6, Wan 3.0, HappyWan, and Berry 1.0. Paid video generation requires confirmation.
> - Added **Yir, ImagineArt, Pixel Router, and MartLLM** as text-to-video sources. **Jalapeno Cloud** now supports MiniMax H3 and HappyWan alongside Seedance 2.5. Selecting a model fills in its API endpoint and preserves custom proxy URLs.
> - Added **ClipCloud** as an AI image source. Generate an image for each script segment and turn it into a video clip. Choose a style or let the app pick one based on the video’s aspect ratio.
> - Added **voiceovers and AI background music via useapi.net**. Choose voices from Kling, Google Vids, MiniMax, or Mureka. Describe the music style to generate an instrumental track for each video. The CLI asks for confirmation before submitting paid audio jobs.
> …

### [v1.3.13](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.13)
<sub>2026-12-15 · 11d ago</sub>

> [English](#en-v1.3.13) | [中文](#cn-v1.3.13)
> <h2 id="en-v1.3.13">Highlights</h2>
> - Redesigned **provider settings** in the WebUI and desktop app. Open settings directly from the LLM, material source, or voiceover selector. Search providers, filter by configuration status, and see which provider is in use.
> - Added a **searchable voice picker**. Search by name, language, or model and filter by region, voice type, or gender where supported. Changing filters keeps your current voice selected.
> - Improved **generation progress and task management**. Follow each step from script generation to rendering, view logs, and copy remote task IDs. Task history now supports pagination and asks for confirmation before deleting a task and its files.
> - Added **HiAPI** for text and video generation in the WebUI, API, and CLI. Text-to-video defaults to Seedance 2.0 Mini and also supports Seedance 2.0 Fast, Seedance 2.0, Seedance 2.5, and LTX 2.5 Fast. Paid video generation requires confirmation.
> …

### [v1.3.12](https://github.com/harry0703/MoneyPrinterTurbo/releases/tag/v1.3.12)
<sub>2026-12-08 · 18d ago</sub>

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
| 2026-12-26 | [chore: release v1.3.14](https://github.com/harry0703/MoneyPrinterTurbo/commit/981eb45ad52f296f5ef04fdd34080eba1f539980) | harry0703 |
| 2026-12-26 | [feat(material): add ClipCloud image source](https://github.com/harry0703/MoneyPrinterTurbo/commit/f19cf20c0ed4afebf1f6270211fd87947223bde4) | alexmrgit |
| 2026-12-26 | [feat(llm): add Xindu gateway support](https://github.com/harry0703/MoneyPrinterTurbo/commit/a6d25513c1b5d9d5df4307cb960060bd2105a4b6) | honqusafu-eng |
| 2026-12-26 | [docs: fix HotAPI logo visibility across themes](https://github.com/harry0703/MoneyPrinterTurbo/commit/e16554a8423d8ca416bc764d86d0636586fc026d) | harry0703 |
| 2026-12-26 | [fix(subtitle): skip incomplete SRT headers](https://github.com/harry0703/MoneyPrinterTurbo/commit/de6f27fd117a772358b3328d622415be14a60d34) | volkan-creator |
| 2026-12-26 | [fix(subtitle): keep captions on empty updates](https://github.com/harry0703/MoneyPrinterTurbo/commit/b71ef89f3977eb0c7f0317daac94471bfd5f6ab0) | volkan-creator |
| 2026-12-26 | [fix(bgm): loop music without silent gaps](https://github.com/harry0703/MoneyPrinterTurbo/commit/8f06b7aeaf95e1fcd41e3bc4b85c569da3ec3d81) | clean99 |
| 2026-12-26 | [feat(tts): add Aniwaffle stereo narration](https://github.com/harry0703/MoneyPrinterTurbo/commit/b82b0ed337dcdd0cf584d63565c7890bdeb4298c) | tarafans |
| 2026-12-26 | [fix(llm): update the Scenepond gateway URL](https://github.com/harry0703/MoneyPrinterTurbo/commit/24770793ac1b2bf5d0f95ef02ab436512c59160a) | lingozhi |
| 2026-12-26 | [test(webui): align video provider order](https://github.com/harry0703/MoneyPrinterTurbo/commit/ffcb2ce5a084ff67b2384f9e02cb32f6033741e8) | harry0703 |

[See all commits ↗](https://github.com/harry0703/MoneyPrinterTurbo/commits)

## ⬇️ Get it

```bash
git clone https://github.com/harry0703/MoneyPrinterTurbo.git
```
