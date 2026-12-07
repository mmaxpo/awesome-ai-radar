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
| ⭐ **Stars** | 17.0k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [5](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.9 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 25d ago</sub>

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
| 2026-12-07 | [Tell on-camera speech from voice-over and write every line in full](https://github.com/JuneYaooo/rea-video/commit/658aa6952c7118139d9d50789a7e78381a2c8556) | JuneYaooo |
| 2026-12-07 | [Enlarge Doubao logo](https://github.com/JuneYaooo/rea-video/commit/9acdcd6cdfe5ac1afb5b8b2f4c4c8031ebc1d4e6) | JuneYaooo |
| 2026-12-07 | [Update Doubao sponsor text](https://github.com/JuneYaooo/rea-video/commit/e4e0fbbc33073fbe6583f4313aec56a99ea6a308) | JuneYaooo |
| 2026-12-07 | [Add Doubao as a sponsor](https://github.com/JuneYaooo/rea-video/commit/3babe005e611d9eeea30417c0ab814cf901e99bf) | JuneYaooo |
| 2026-12-07 | [Tidy README install snippet](https://github.com/JuneYaooo/rea-video/commit/c2168e164f758916b58a33f32de5e7df0c8e5e39) | JuneYaooo |
| 2026-12-07 | [Update README.md](https://github.com/JuneYaooo/rea-video/commit/f8f92daafa44cdb37271d06ab1d5b1c7305ab6f2) | shaquib01 |
| 2026-12-07 | [integrations: enforce output sandbox for job_id and output_path in ru…](https://github.com/JuneYaooo/rea-video/commit/c8dce2b6394fdb2927c5080f26f71ae4a33e40b7) | Sinfinal |
| 2026-12-07 | [capsule-cinema: map all shots of a multi-shot unit in write_handoff](https://github.com/JuneYaooo/rea-video/commit/e8f130dc472fd829bf56021f5c3fc8872e956130) | Sinfinal |
| 2026-12-07 | [generation: carry rounded seconds into minutes in _mmss](https://github.com/JuneYaooo/rea-video/commit/a7164fa12ceeb0023878fc95d297e468c288dc89) | Sinfinal |
| 2026-12-07 | [survey: guard empty score slice in build_timeline at track tail](https://github.com/JuneYaooo/rea-video/commit/949e9f28db780e32b42b5248cad032a3f1d2a91c) | Sinfinal |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
