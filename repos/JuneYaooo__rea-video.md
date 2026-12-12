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
| ⭐ **Stars** | 18.5k |
| 🍴 **Forks** | 2.6k |
| 🐞 **Open issues + PRs** | [9](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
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
| 2026-12-11 | [Settle doubtful cuts from the frames around them, vote on the close c…](https://github.com/JuneYaooo/rea-video/commit/79840bd201216ffa040a9ac93d4eaf1a0cda0266) | JuneYaooo |
| 2026-12-10 | [Keep a short final shot after a clean hard cut](https://github.com/JuneYaooo/rea-video/commit/83bb000917382454a67e1985099117a61475923a) | RubberDuck-OpenSourceTeam |
| 2026-12-10 | [pipeline: resync survey cuts and rhythm after camera.check_cuts](https://github.com/JuneYaooo/rea-video/commit/684c5ac5df231225f8d601d2fe68c4dbb907493f) | zhengqiuyang |
| 2026-12-09 | [integrations: enforce output sandbox for model_options in run_remake](https://github.com/JuneYaooo/rea-video/commit/e8aa32263b465a2534843d8d160e069f9b1aa3c7) | zhengqiuyang |
| 2026-12-09 | [Revert "Hand a reader's calls to the next one when it is out of quota…](https://github.com/JuneYaooo/rea-video/commit/9057bcab3213f56f2bde6400ffc374e5388bb319) | JuneYaooo |
| 2026-12-09 | [Word the English-prompts switch for any caller](https://github.com/JuneYaooo/rea-video/commit/b494360362f5b2021c9424eba361ec21629aa1e8) | JuneYaooo |
| 2026-12-09 | [Let a caller leave the English copies of the shot prompts out](https://github.com/JuneYaooo/rea-video/commit/16efadac6b1bfaa9248865b741b1b17b2c4e851f) | JuneYaooo |
| 2026-12-09 | [Hand a reader's calls to the next one when it is out of quota or logg…](https://github.com/JuneYaooo/rea-video/commit/6a14a1e5e806f0d8a3047a2000fdec5f39e7ed4a) | JuneYaooo |
| 2026-12-09 | [Keep the camera path a read of its own: inside the shot read it lost …](https://github.com/JuneYaooo/rea-video/commit/7322cea3fb97c19500b4ee0470e34b4865caa3aa) | JuneYaooo |
| 2026-12-09 | [Pass pictures inline, read each shot's camera path in its own read, s…](https://github.com/JuneYaooo/rea-video/commit/b4393103726384ed007b9b1c6d71873f96224a39) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
