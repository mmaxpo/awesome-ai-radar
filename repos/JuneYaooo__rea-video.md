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
| ⭐ **Stars** | 15.4k |
| 🍴 **Forks** | 2.2k |
| 🐞 **Open issues + PRs** | [17](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-11-30 (yesterday) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.7 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 20d ago</sub>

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
| 2026-11-30 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/966fe40a3ca22bb15d3fab7935f0e24727163e20) | JuneYaooo |
| 2026-11-29 | [Keep caption lanes horizontal and cue ends inside the file](https://github.com/JuneYaooo/rea-video/commit/557b1ee011b9d25df6650b38b07d108203adbf7f) | JuneYaooo |
| 2026-11-29 | [packaging: a caption in the subtitle band may be 10% tall, not 7%](https://github.com/JuneYaooo/rea-video/commit/4d130d1d17b7c8681d729712f8ce3189a5e399ad) | xdAsaah |
| 2026-11-29 | [Lower the default retry ceiling to 16000 tokens](https://github.com/JuneYaooo/rea-video/commit/a4db84fa11fbcf6f1d383695c771e8027a5183ed) | JuneYaooo |
| 2026-11-29 | [Fall back to frame sheets under the default media mode, keep sheet pa…](https://github.com/JuneYaooo/rea-video/commit/1f5a7b27cf46bea8935bffd5836063ebbc9dba7d) | SeatownSin |
| 2026-11-29 | [Send frame sheets to image-only VLMs in the whole-video pass, and ret…](https://github.com/JuneYaooo/rea-video/commit/b91816ae3dee2da5a9e5188116eb15d8b9b1b3ff) | SeatownSin |
| 2026-11-29 | [shots: a shot never ends past the end of the file](https://github.com/JuneYaooo/rea-video/commit/a93ff12d39c4164d8dda66a7588dc86a25633cf1) | xdAsaah |
| 2026-11-29 | [Read and write text as UTF-8 in PDF printing and the transition bench](https://github.com/JuneYaooo/rea-video/commit/0d0d1e1afab5d1486193550c02fe21cee9f7db3d) | JuneYaooo |
| 2026-11-29 | [transitions: a flat bridge is a fade only when there is a picture to dim](https://github.com/JuneYaooo/rea-video/commit/48c26943327231ca0e708f51352c28e7e7b25bce) | xdAsaah |
| 2026-11-29 | [remake: the assembled cut keeps the original's last 0.17 s](https://github.com/JuneYaooo/rea-video/commit/f76e3cab5d19bd242b16d69d9fdb0fe148e9298d) | xdAsaah |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
