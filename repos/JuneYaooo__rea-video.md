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
| ⭐ **Stars** | 15.8k |
| 🍴 **Forks** | 2.3k |
| 🐞 **Open issues + PRs** | [8](https://github.com/JuneYaooo/rea-video/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent-skills` `ai-video` `aigc-detection` `claude-code` `codex` `ffmpeg` `prompt-engineering` `remotion` `reverse-engineering` `short-video` `shot-detection` `subtitles` `video-analysis` `video-breakdown` `video-editing` `video-generation` `vlm` `videomd` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-10-29 |
| 📦 **Latest release** | [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0) — 2026-11-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 73.8 MB |
| 🌐 **Website** | https://www.reavideo.ai/ |

## 📦 Recent releases

### [v0.1.0](https://github.com/JuneYaooo/rea-video/releases/tag/v0.1.0)
<sub>2026-11-11 · 21d ago</sub>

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
| 2026-12-02 | [Tell a filmed or recorded screen's text from the caption track](https://github.com/JuneYaooo/rea-video/commit/601e82b76234690de3101fcf8d43d01956cea1e3) | JuneYaooo |
| 2026-12-02 | [Keep short lines in the subtitle band as subtitles](https://github.com/JuneYaooo/rea-video/commit/8fbe4145c2f18c60c03484b3fa7020e956be9e10) | JuneYaooo |
| 2026-12-02 | [packaging: a word drawn over a caption is not a subtitle](https://github.com/JuneYaooo/rea-video/commit/6d02dc198f55a6dd106cf87aea39e4ec623d14ac) | xdAsaah |
| 2026-12-02 | [Keep cuts between cards of equal brightness](https://github.com/JuneYaooo/rea-video/commit/0f5e6f23c5644b3df0bea1a78934369247cebd59) | JuneYaooo |
| 2026-12-02 | [Fix install script on Windows (Git Bash)](https://github.com/JuneYaooo/rea-video/commit/512d5a0d2b9f7deb1ebf86dd2f45ea3dbe624d00) | hyodorias |
| 2026-12-02 | [Delete install_skill.sh](https://github.com/JuneYaooo/rea-video/commit/9da09cd65308380387469525da29a0d89abbeb6d) | hyodorias |
| 2026-12-02 | [Add files via upload](https://github.com/JuneYaooo/rea-video/commit/b567aaaa4bc39575e899434a22196de3e9f6a4a7) | hyodorias |
| 2026-12-02 | [Fix install and CLI output on Windows](https://github.com/JuneYaooo/rea-video/commit/28dfe6652379bf7746807ae6d9a1a34b6a35ce48) | hyodorias |
| 2026-12-02 | [clean-paths: handle cross-platform rooted paths and Windows backslash…](https://github.com/JuneYaooo/rea-video/commit/8855bf1bcbc381218008e1f294080ddac0280a0d) | zhengqiuyang |
| 2026-12-02 | [drive: pass clamped fps to iter_frames when cutting segments](https://github.com/JuneYaooo/rea-video/commit/d0179c7e7023b53d1d811bc888dc393eb950138c) | zhengqiuyang |

[See all commits ↗](https://github.com/JuneYaooo/rea-video/commits)

## ⬇️ Get it

```bash
git clone https://github.com/JuneYaooo/rea-video.git
```
