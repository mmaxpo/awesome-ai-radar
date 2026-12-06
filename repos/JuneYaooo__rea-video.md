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
| ⭐ **Stars** | 16.6k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [10](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-05 (yesterday) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.9 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 24d ago</sub>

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
| 2026-12-05 | [Give boundary adapt times to the unit starting at the cut](https://github.com/JuneYaooo/rea-video/commit/93fd51cbeeeb21d4f1a6f0f77256fe816369a0cc) | JuneYaooo |
| 2026-12-05 | [remake: write each timed adapt rewrite into exactly one unit](https://github.com/JuneYaooo/rea-video/commit/84aa53c01edf57f3e4134579fbb5faa18d07b0fa) | zhengqiuyang |
| 2026-12-05 | [probe: count numeric and string AIGC flags in platform metadata](https://github.com/JuneYaooo/rea-video/commit/8b69c0cf27473db68ee1e6e302018db3a3e0cbd6) | zhengqiuyang |
| 2026-12-04 | [Update H3 prompting notes](https://github.com/JuneYaooo/rea-video/commit/14438825700334edff1292d09ede43dc4213018b) | JuneYaooo |
| 2026-12-04 | [Rewrite swapped-subject actions in remake plans](https://github.com/JuneYaooo/rea-video/commit/a7b23b3f2b17ef6bdb4f815a80c14c1faef904d5) | JuneYaooo |
| 2026-12-04 | [Mark unconfirmed shares in the production mix](https://github.com/JuneYaooo/rea-video/commit/19f02af1990c4756379c7b225d276d2d9dc1105c) | JuneYaooo |
| 2026-12-04 | [Let a single image reader flip noisy 30fps live-action calls and hono…](https://github.com/JuneYaooo/rea-video/commit/edc5a28a67ae0b8ad4dee3ca9ac24d1ad84502df) | JuneYaooo |
| 2026-12-04 | [Ask for an image check before calling footage live or AI](https://github.com/JuneYaooo/rea-video/commit/f759647cc1862f23db1277f07f2c35a9dcd00d3a) | JuneYaooo |
| 2026-12-02 | [Tell a filmed or recorded screen's text from the caption track](https://github.com/JuneYaooo/rea-video/commit/601e82b76234690de3101fcf8d43d01956cea1e3) | JuneYaooo |
| 2026-12-02 | [Keep short lines in the subtitle band as subtitles](https://github.com/JuneYaooo/rea-video/commit/8fbe4145c2f18c60c03484b3fa7020e956be9e10) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
