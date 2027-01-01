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
| ⭐ **Stars** | 23.4k |
| 🍴 **Forks** | 3.2k |
| 🐞 **Open issues + PRs** | [68](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 74.3 MB |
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
| 2026-12-30 | [fix(faces): spread shot_faces picks evenly across all sampled frames](https://github.com/JuneYaooo/rea-video/commit/52d2e0a2007272dc565961aba6fd198feba99139) | XMbht |
| 2026-12-30 | [fix(media): fall back to actual last frame for missing batch stills](https://github.com/JuneYaooo/rea-video/commit/b5b1b46adf5ce99e42fdd8f006646f1f6506155a) | XMbht |
| 2026-12-30 | [fix(vlm): reject non-finite times in _sec](https://github.com/JuneYaooo/rea-video/commit/6136deb93a3b4f33b990f2c488441b76deb8f4aa) | XMbht |
| 2026-12-30 | [fix(vlm): reject non-finite times in _sec](https://github.com/JuneYaooo/rea-video/commit/a7d0831a715f0484c14403a5632013b10562238f) | XMbht |
| 2026-12-30 | [fix(pdf): open folded <details> tags that carry attributes](https://github.com/JuneYaooo/rea-video/commit/61a4f14f1cdfcfe640d56fe53d4ed7c00ea568a8) | XMbht |
| 2026-12-30 | [fix(vlm): coerce non-string music style, genre and mood in normalize_…](https://github.com/JuneYaooo/rea-video/commit/4cf6d1aaeab1b60d857bc46a0e6cc85ef85cd30c) | XMbht |
| 2026-12-30 | [fix(agy): load the reader on Python 3.10 and 3.11](https://github.com/JuneYaooo/rea-video/commit/fe19cf07310b161000dd200c0bc57d0945129a98) | xfurqan0 |
| 2026-12-30 | [fix(moments): reject invalid pin indices and handle blank answers](https://github.com/JuneYaooo/rea-video/commit/6c6e7f6788cfcb727d06338de6f2ffa0ea71d798) | maxazure |
| 2026-12-30 | [fix(memory): preserve preferences in UTF-8 BOM files](https://github.com/JuneYaooo/rea-video/commit/0716d55a15cba057ef4f03cf4223b4dd3dd4c2df) | maxazure |
| 2026-12-30 | [fix(acting): crop the selected video stream](https://github.com/JuneYaooo/rea-video/commit/ac2303a0c083cf2895f76279dfb58ea3087fdac0) | maxazure |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
