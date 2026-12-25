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
| ⭐ **Stars** | 21.8k |
| 🍴 **Forks** | 3.0k |
| 🐞 **Open issues + PRs** | [7](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-24 (yesterday) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.9 MB |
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
| 2026-12-24 | [Tag English lines in H3 dialogue as English](https://github.com/JuneYaooo/rea-video/commit/f5226aeb83968d03dc2f6a557e119accb34c44e9) | JuneYaooo |
| 2026-12-24 | [generation: tag H3 dialogue with the language it is spoken in](https://github.com/JuneYaooo/rea-video/commit/6e0ab9246d1061e1279e27eedcc753efc39a2651) | ZERLB |
| 2026-12-24 | [Add --asr-lang es: Spanish speech recognition](https://github.com/JuneYaooo/rea-video/commit/a0772e64abd7466d5c08abeb0c54600120590efe) | ZERLB |
| 2026-12-24 | [prosody: measure the speaking rate of Bengali lines](https://github.com/JuneYaooo/rea-video/commit/e12a3d55655224143e541cbf9507d317d5359e47) | ZERLB |
| 2026-12-24 | [fix(survey): require time contiguity when merging zoom gaps in _windows](https://github.com/JuneYaooo/rea-video/commit/d76c98e3324e0cd7af87937834c9ce040ccf3d61) | lvhaojie456 |
| 2026-12-22 | [Keep local paths out of packages and accept looser review answers](https://github.com/JuneYaooo/rea-video/commit/80deb2b46c09242aa3bf20fcd2ba65beb84c0345) | JuneYaooo |
| 2026-12-22 | [Use UTF-8 with agent readers](https://github.com/JuneYaooo/rea-video/commit/3bed5e3fe47b2c3184e589d4f8b4c8d393df9315) | JuneYaooo |
| 2026-12-22 | [Cache Gemini answers and wait out rate limits](https://github.com/JuneYaooo/rea-video/commit/f217d46201f1ecc4e6373b608b1a53db65029c7b) | JuneYaooo |
| 2026-12-22 | [Skip finished jobs in remake-run](https://github.com/JuneYaooo/rea-video/commit/05c2972c11608623104c618ecd438b9dc0174343) | JuneYaooo |
| 2026-12-22 | [Let image review choose between AI video and avatar](https://github.com/JuneYaooo/rea-video/commit/bddc7a0e828dd9b6083506da8c51dfb4bfabd390) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
