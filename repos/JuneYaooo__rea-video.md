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
| ⭐ **Stars** | 19.6k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [7](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 74.4 MB |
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
| 2026-12-16 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/301a8ebb31924b4aa743a5ec921932fbc2b6eaaf) | JuneYaooo |
| 2026-12-16 | [Add an asr command: timed lines with heard emotion as JSON](https://github.com/JuneYaooo/rea-video/commit/172c32da3a325fd6b3d21f579c20cab6e6bb007e) | JuneYaooo |
| 2026-12-16 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/bc8c88605503a65997d57ae0330900fdfd43c9d5) | JuneYaooo |
| 2026-12-15 | [Let the whole-video read see the poster's title as a hint](https://github.com/JuneYaooo/rea-video/commit/c0270c4ab1601bf00659d55d184e5086bb0fe62f) | JuneYaooo |
| 2026-12-15 | [Match on-screen words against the closest stretch of a longer line](https://github.com/JuneYaooo/rea-video/commit/6d6e75c71117192f4643d04d53c90cd91d3ca8df) | JuneYaooo |
| 2026-12-15 | [Use source-matched vocals for standalone moments](https://github.com/JuneYaooo/rea-video/commit/651aa44091a1856b76312fa2bde69e7c5941c50c) | maxazure |
| 2026-12-15 | [Sample frames at the start of each interval so early titles are read](https://github.com/JuneYaooo/rea-video/commit/1a915c322c7c66f5876cb0f5feeb504c4fedfdc2) | JuneYaooo |
| 2026-12-15 | [Keep subtitle lines that take turns with a line the reader listed](https://github.com/JuneYaooo/rea-video/commit/ca00f557b1ac9a4726507fc1b2e0b3a50524fa17) | JuneYaooo |
| 2026-12-15 | [Slim Claude reader CLI prompt overhead and record cache token split](https://github.com/JuneYaooo/rea-video/commit/db44e3a1490b46250e48dd54df1d7ddc0d386e8b) | TobinZuo |
| 2026-12-14 | [audio: ignore effects stems left by an earlier run](https://github.com/JuneYaooo/rea-video/commit/d209d14f9bbe7bdced321b2fa5ef58eb7652381c) | maxazure |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
