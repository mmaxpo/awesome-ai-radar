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
| ⭐ **Stars** | 22.2k |
| 🍴 **Forks** | 3.1k |
| 🐞 **Open issues + PRs** | [11](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 74.7 MB |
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
| 2026-12-27 | [Update WeChat group QR code](https://github.com/JuneYaooo/rea-video/commit/eff2aba29565c195d8f03ffad41f097af69e1d46) | JuneYaooo |
| 2026-12-27 | [Let agents watch clips or read frames by what they can see](https://github.com/JuneYaooo/rea-video/commit/3e83a3864f2785fa9bb54b265934b4b03cabf331) | JuneYaooo |
| 2026-12-27 | [Polish prompt language detection and assemble help](https://github.com/JuneYaooo/rea-video/commit/5c59cb1bfff42e590bc4ddc3311e842ca54e00a6) | JuneYaooo |
| 2026-12-27 | [Use stop_motion for stop-motion corrections in both CLI quick starts](https://github.com/JuneYaooo/rea-video/commit/cc0d9f0d9e61b6cfdf784abb4519defc138db597) | wufei-png |
| 2026-12-27 | [fix(media): recover last video frame when container tail has no frames](https://github.com/JuneYaooo/rea-video/commit/fdc2f23054261f0dd52cd10c299868a16709cbfd) | maxazure |
| 2026-12-27 | [fix(eval): invalidate cached breakdown when source changes](https://github.com/JuneYaooo/rea-video/commit/662acd799079a1d4f0a22fb038f67303091b040e) | maxazure |
| 2026-12-27 | [Point reused shots to their source clip in remake guidance](https://github.com/JuneYaooo/rea-video/commit/5011e861ffab3a6843f95ba9eee0fea307569585) | wufei-png |
| 2026-12-27 | [Document standalone transcription, code remakes and local assembly in…](https://github.com/JuneYaooo/rea-video/commit/3058ca3ae2d63dc60fa1575c15ad3499d0ac76b0) | wufei-png |
| 2026-12-27 | [Document how to restore Chinese storyboard labels on Linux](https://github.com/JuneYaooo/rea-video/commit/3d6147766a6c486216366df98d303f4da108c277) | wufei-png |
| 2026-12-27 | [Keep exported eval IDs unique for videos with matching names](https://github.com/JuneYaooo/rea-video/commit/d1979d8d7875a280f3e760289745bd8faf95ee27) | wufei-png |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
