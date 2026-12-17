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
| ⭐ **Stars** | 19.7k |
| 🍴 **Forks** | 2.8k |
| 🐞 **Open issues + PRs** | [6](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.4 MB |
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
| 2026-12-17 | [Ask whether captions follow the speech word for word or only pick key…](https://github.com/JuneYaooo/rea-video/commit/410421a3bc1006249e61253c5ad93ec3ac83eecb) | JuneYaooo |
| 2026-12-17 | [fix(memory): filter correction patterns on tool label instead of befo…](https://github.com/JuneYaooo/rea-video/commit/762fc6c62fdb504b6ae1a8956759c1f864d64120) | 751836594 |
| 2026-12-16 | [Keep ASR language separate from CLI language](https://github.com/JuneYaooo/rea-video/commit/9b2b04f61d400e39f71d2c4886e33d79a9f67798) | maxazure |
| 2026-12-16 | [Add an asr command: timed lines with heard emotion as JSON](https://github.com/JuneYaooo/rea-video/commit/80076fbde6e5d24f9ac3538e185958a8586f3455) | JuneYaooo |
| 2026-12-16 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/1af24b5792591c4714bb9c76b2810a929613dfc4) | JuneYaooo |
| 2026-12-15 | [Let the whole-video read see the poster's title as a hint](https://github.com/JuneYaooo/rea-video/commit/0f97a1bfc8198369b70b477c62804269777117c9) | JuneYaooo |
| 2026-12-15 | [Match on-screen words against the closest stretch of a longer line](https://github.com/JuneYaooo/rea-video/commit/5c73ffb54e2fc07c8a874a1e1a5b218ae6d7c3ae) | JuneYaooo |
| 2026-12-15 | [Use source-matched vocals for standalone moments](https://github.com/JuneYaooo/rea-video/commit/68f6c12db4e152d1b8e296a0fe52b2128b198b28) | maxazure |
| 2026-12-15 | [Sample frames at the start of each interval so early titles are read](https://github.com/JuneYaooo/rea-video/commit/eaf1221e44df1fbb584284db3bd8d7a4743e2b65) | JuneYaooo |
| 2026-12-15 | [Keep subtitle lines that take turns with a line the reader listed](https://github.com/JuneYaooo/rea-video/commit/2ea5cfd0caa0ffd7272f0c03b892db1319cfa19e) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
