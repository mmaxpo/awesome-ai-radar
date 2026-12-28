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
| ⭐ **Stars** | 22.5k |
| 🍴 **Forks** | 3.1k |
| 🐞 **Open issues + PRs** | [10](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 74.2 MB |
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
| 2026-12-28 | [Keep the whole answer when a stray brace closes it early](https://github.com/JuneYaooo/rea-video/commit/ce560917a7df95ecef8435d7da338b0afe8ad55c) | JuneYaooo |
| 2026-12-28 | [Separate vocals on the GPU on Macs](https://github.com/JuneYaooo/rea-video/commit/27234de43999d8ccf9b7cf79aa334aaabd0f228a) | JuneYaooo |
| 2026-12-28 | [Listen again when Codex heard no sound, and never cache that answer](https://github.com/JuneYaooo/rea-video/commit/1313a69f8464f7a08773f9f928db0d480d62e6de) | JuneYaooo |
| 2026-12-28 | [fix(media): honor non-square pixels in probe and report aspect ratio](https://github.com/JuneYaooo/rea-video/commit/b851b628e8319adb444c7284b60b9937af54da3a) | maxazure |
| 2026-12-28 | [fix(videomd): preserve literal text in WebVTT transcripts](https://github.com/JuneYaooo/rea-video/commit/8cdce1ccbe0b5dd961cc8a15f5d068477bb48301) | maxazure |
| 2026-12-28 | [fix(gemini): scope cached answers to the configured gateway](https://github.com/JuneYaooo/rea-video/commit/73d0b5642c5db542ab7a180d3f44b5113b7b6e04) | maxazure |
| 2026-12-27 | [fix(tiles): bound timestamp generation and reject non-finite times](https://github.com/JuneYaooo/rea-video/commit/00bd88621d248bbef7660c76bf4b9f902ab3140e) | maxazure |
| 2026-12-27 | [fix(shots): retain measured tail for selected video stream](https://github.com/JuneYaooo/rea-video/commit/d050fd881b1c6ed16f2b57c82812c442fb495b78) | maxazure |
| 2026-12-27 | [fix(eval): honor OCR setting when reusing breakdowns](https://github.com/JuneYaooo/rea-video/commit/2071f623ec7f1732bdfc0a057f7312dad921ec61) | maxazure |
| 2026-12-27 | [Keep brief file-list flashes from replacing a caption in progress](https://github.com/JuneYaooo/rea-video/commit/b524dd4c21712452847c4649dc7a6a84bc5cce71) | wufei-png |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
