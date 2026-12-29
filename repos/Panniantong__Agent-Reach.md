# Panniantong/Agent-Reach

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Panniantong/Agent-Reach)

> Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Gives agents access to information across the internet |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 129.7k |
| 🍴 **Forks** | 11.7k |
| 🐞 **Open issues + PRs** | [308](https://github.com/Panniantong/Agent-Reach/issues) |
| 💻 **Languages** | Python 98% · Shell 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-infrastructure` `ai-agent` `ai-search` `automation` `bilibili` `claude-code` `cli` `cursor` `free-api` `llm-tools` `mcp` `python` `reddit-scraper` `twitter-scraper` `web-scraper` `xiaohongshu` `youtube-transcript` |
| 🕒 **Last activity** | 2026-12-28 (yesterday) |
| 📅 **Created** | 2026-02-24 |
| 📦 **Latest release** | [v1.6.3](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.3) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3.5 MB |
| 🌐 **Website** | https://agent-reach.ai |

## 📦 Recent releases

### [v1.6.3](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.3)
<sub>2026-12-22 · 7d ago</sub>

> 中文：
> - YouTube 字幕不再默认先抢机器翻译，避免频繁触发限流；点开播放列表里的视频链接，也只读你给的那一条，避免为展开整个列表而超时或拿错字幕。
> - 网页阅读器遇到限流时会自动改用备用通道，不影响全网搜索；目标网页返回 404 时不再当成成功内容返回。
> - GitHub 的文件、目录和发布页链接可以直接用 `read` 读取；Reddit 被网络封锁时的提示页不再被当成帖子正文。
> - 雪球现在可以正常查沪市 ETF（如 `510300`）和美股分类股、OTC 股票（如 `BRK.B`、`NSRGY`），生成的雪球链接也不再出错。
> - 在禁止修改文件权限的沙箱里，只要目录本来就仅本人可读写，查询和保存配置都能正常完成；子命令加 `--help` 会直接给出用法；专用浏览器启动失败或更新清理后，报错更清楚、能自动修复。
> …

### [v1.6.2](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.2)
<sub>2026-12-12 · 17d ago</sub>

> 中文：
> - 修好了几处安全问题：B站只打开真正的 B站短链接，不会再被借道去打开你电脑上的文件或内网地址；B站登录只用 Agent Reach 自己存的那一份，不会去读你自己浏览器里的登录。感谢一位私下报告问题的安全研究者。
> - 11 月以来新装时专用浏览器装不上、只能退回用电脑上的 Chrome，这个问题修好了；之前没装上的，让 AI 重新装一次专用浏览器就行。
> - B站扫码后其实没存下登录、领英中文页面查不到职位、雪球查不到北交所股票、YouTube 字幕内容缺失、V2EX 偶尔超时，这些都修好了。
> - Windows 上不再弹出黑色窗口；中文 Windows 上输出不再乱码。
> English:
> …

### [v1.6.1](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.1)
<sub>2026-11-01 · 1mo ago</sub>

> 中文：
> - 全网搜索、Reddit、小红书、B站在 1.6.0 里会出现的几种"明明能查却报错"或"显示成功但内容是空的"，这版都修好了。
> - 电脑上别的软件占用了浏览器端口时，可以换一个端口，不用关掉那个软件。
> - 复制登录失败时会如实告诉你，不再假装成功。
> - Windows 上小红书带特殊符号的链接能正常打开了。
> English:
> …

### [v1.6.0](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.0)
<sub>2026-10-23 · 2mo ago</sub>

> 中文：
> - 从旧版升级：把"帮我更新 Agent Reach"那句话发给你的 AI 就行。你的密钥和设置都保留，旧版程序会自动删掉。
> - 加一个平台只要说一句，需要的软件都会自动装好，不需要管理员密码；你只需要登录或者填一个 Key。
> - 小红书、推特这类要登录的平台，改用 Agent Reach 自己的专用浏览器，不弹窗、不占用你的浏览器；多个 AI 可以同时查。
> - RSS 订阅和 Exa 全网搜索合并进了"网页"。以后有新版本，AI 会用大白话告诉你改了什么，你同意了才更新。
> English:
> …

### [v1.5.0](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.5.0) — v1.5.0 — 能力层:多后端路由 + 真体检 + OpenCLI
<sub>2026-06-11 · 6mo ago</sub>

> **这一版是什么**
> **Agent Reach 从「工具集合」升级为「能力层」**:每个平台 = 首选 + 备选的有序后端列表,当下最稳的接入方式替你实测选好、装好、体检好——接入方式换代,你无感。本版全部选型基于 2026-06 真机实测(32 项端到端测试)。
> **平台路由变化**
> | 平台 | 现在的路 |
> |------|---------|
> | 小红书 | **OpenCLI**(桌面,复用浏览器登录态零配置)▸ xiaohongshu-mcp(服务器,扫码)▸ xhs-cli(存量备选,上游已停更) |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [docs: add @iamneopan X badge and contact links across all 7 READMEs (…](https://github.com/Panniantong/Agent-Reach/commit/6b0b283ef90c6078ba1e49d84bfd8b1b24b05722) | Panniantong |
| 2026-12-28 | [docs: update contact and collaboration section in READMEs (#1215)](https://github.com/Panniantong/Agent-Reach/commit/57b2161a271a80f80e36611718e0ce4c14a08823) | Panniantong |
| 2026-12-24 | [docs: add five README translations and a seven-language switcher (#1172)](https://github.com/Panniantong/Agent-Reach/commit/af15a76c4a1debb6246e5d99cef1af0535bd56e3) | AICodeLion |
| 2026-12-24 | [docs: move official website & PyPI notice down from README hero (#1171)](https://github.com/Panniantong/Agent-Reach/commit/135bde802b2d3a06861356f57600473724211656) | Panniantong |
| 2026-12-22 | [feat(plugin): add Claude Code plugin and marketplace manifests (#1154)](https://github.com/Panniantong/Agent-Reach/commit/1571cbd75eab08709e5ae3781d9e14a2b0ffd893) | Panniantong |
| 2026-12-22 | [docs: add official domain & PyPI disambiguation notice and update llm…](https://github.com/Panniantong/Agent-Reach/commit/c42e01add0a4c9b979d1efe51a727dd3a615bc19) | Panniantong |
| 2026-12-22 | [Merge pull request #1152 from Panniantong/release/v1.6.3](https://github.com/Panniantong/Agent-Reach/commit/aa2aaa64a20200087d14527c0c9c08c230847227) | Panniantong |
| 2026-12-22 | [release: prepare 1.6.3](https://github.com/Panniantong/Agent-Reach/commit/527e551eec102a32f497ae2db838ce6b9cd1a130) | Panniantong |
| 2026-12-22 | [Merge pull request #958 from hieuthahn/fix/youtube-subtitle-translate…](https://github.com/Panniantong/Agent-Reach/commit/3a4a385cdc17b758beb48949872102bb22de8e01) | Panniantong |
| 2026-12-22 | [Merge pull request #1026 from cvas22/fix/web-read-404](https://github.com/Panniantong/Agent-Reach/commit/84d9cecdf6ccce81226f64a86dc4b2fd4cc8b5c5) | Panniantong |

[See all commits ↗](https://github.com/Panniantong/Agent-Reach/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Panniantong/Agent-Reach.git
```
