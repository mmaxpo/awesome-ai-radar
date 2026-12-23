# JuneYaooo/rea-video

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/JuneYaooo/rea-video)

> Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | Reverse-engineer any video shot by shot |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 21.3k |
| 🍴 **Forks** | 3.0k |
| 🐞 **Open issues + PRs** | [8](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-22 (yesterday) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.8 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 1mo ago</sub>

> **视频拆解标准包 Reel，报告重写，音效单独分离**
> 这一版定下了视频拆解的标准包格式：拆片包（Reel）。拆一条视频现在得到两样东西：给人看的报告（HTML / PDF），和给模型、下游项目读的拆片包。格式介绍和规范见 [docs/reel.md](https://github.com/JuneYaooo/rea-video/blob/v0.1.0/docs/reel.md)。
> **拆片包 Reel**
> - 四层逐级展开：卡片 → 概览和地图 → 时间线（一行一镜）→ 单镜文件，最后才是完整数据。一条 3 分钟口播读到概览约 2k token，完整数据约 19 万 token。
> - 每个文件开头写着自己的 token 数；看到的和推断的分开写，时间线里推断的键名带 `~`。
> - 字段有 JSON Schema（`rea_video/reel.schema.json`）。`rea-video reel out/ref --check` 检查一个目录是否合格，`reel.read()` 读出结构化数据。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Keep local paths out of packages and accept looser review answers](https://github.com/JuneYaooo/rea-video/commit/80deb2b46c09242aa3bf20fcd2ba65beb84c0345) | JuneYaooo |
| 2026-12-22 | [Use UTF-8 with agent readers](https://github.com/JuneYaooo/rea-video/commit/3bed5e3fe47b2c3184e589d4f8b4c8d393df9315) | JuneYaooo |
| 2026-12-22 | [Cache Gemini answers and wait out rate limits](https://github.com/JuneYaooo/rea-video/commit/f217d46201f1ecc4e6373b608b1a53db65029c7b) | JuneYaooo |
| 2026-12-22 | [Skip finished jobs in remake-run](https://github.com/JuneYaooo/rea-video/commit/05c2972c11608623104c618ecd438b9dc0174343) | JuneYaooo |
| 2026-12-22 | [Let image review choose between AI video and avatar](https://github.com/JuneYaooo/rea-video/commit/bddc7a0e828dd9b6083506da8c51dfb4bfabd390) | JuneYaooo |
| 2026-12-22 | [Read JSON files that start with a byte order mark](https://github.com/JuneYaooo/rea-video/commit/68ca1d48362f8123d885bf41e8d9bc59bdabe4c4) | JuneYaooo |
| 2026-12-22 | [fix(util): read .env files that start with a byte order mark](https://github.com/JuneYaooo/rea-video/commit/39281da3f64a4c4717d2a54a8ac8383f48f25459) | kwy404 |
| 2026-12-19 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/951275620a906f2aa16bd071af1c50aecc89be0d) | JuneYaooo |
| 2026-12-17 | [Shorten README docs list](https://github.com/JuneYaooo/rea-video/commit/f3069512874086cb3f98d94c87a9e64300a61396) | JuneYaooo |
| 2026-12-17 | [Add English help for asr](https://github.com/JuneYaooo/rea-video/commit/ce7750a854e1509b8813b5370341b13d84bafe6d) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
