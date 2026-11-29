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
| ⭐ **Stars** | 14.4k |
| 🍴 **Forks** | 2.1k |
| 🐞 **Open issues + PRs** | [13](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.5 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 17d ago</sub>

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
| 2026-11-29 | [apply-review: report unknown packaging ids instead of counting them a…](https://github.com/JuneYaooo/rea-video/commit/1661121b04a7f0003b5914906ea0b582bfd26906) | leninworld |
| 2026-11-29 | [probe: ffprobe output is UTF-8, not the console code page](https://github.com/JuneYaooo/rea-video/commit/41e61d2f84f8bf8c402b605514a7c240efa82555) | xdAsaah |
| 2026-11-29 | [reveal: the slow cut renders on a temp path with non-ASCII characters](https://github.com/JuneYaooo/rea-video/commit/41cf57c7abacb3f19e664494b7e9644d8ec10e43) | xdAsaah |
| 2026-11-29 | [Tidy report wording](https://github.com/JuneYaooo/rea-video/commit/a8177c02dedd3ef627c49441b9a65f4c67045d48) | JuneYaooo |
| 2026-11-28 | [Align the visual-review heading with the rule below it](https://github.com/JuneYaooo/rea-video/commit/70a0d5ea314329a617d493ab5b4c9eddcdd1365c) | georgikavalerov-creator |
| 2026-11-28 | [clean-paths: detect rooted paths instead of matching $HOME text](https://github.com/JuneYaooo/rea-video/commit/53f78ff5a7dbb9fb7b51733e74d059b33fdff2d3) | xdAsaah |
| 2026-11-28 | [report: a shot at the end of a minute prints 1:00.0, not 0:60.0](https://github.com/JuneYaooo/rea-video/commit/58731006742b6bb31e24f1ad0ca06c7b60dd5b22) | xdAsaah |
| 2026-11-25 | [Tune remake planning and camera hints](https://github.com/JuneYaooo/rea-video/commit/78160e053d378018e970d802d7bb7fa976c649f3) | JuneYaooo |
| 2026-11-25 | [Add 3D motion forensics, capability-gated edit/frame routing, DP subc…](https://github.com/JuneYaooo/rea-video/commit/c11f1bd8fd3edd26a40e8f45be828be685417700) | JuneYaooo |
| 2026-11-25 | [Tighten report HTML rendering](https://github.com/JuneYaooo/rea-video/commit/8b40ef79beffa4d9a9a8c5e407c64ba11192063c) | JuneYaooo |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
