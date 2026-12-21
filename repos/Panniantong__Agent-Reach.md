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
| ⭐ **Stars** | 122.6k |
| 🍴 **Forks** | 11.1k |
| 🐞 **Open issues + PRs** | [266](https://github.com/Panniantong/Agent-Reach/issues) |
| 💻 **Languages** | Python 98% · Shell 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-infrastructure` `ai-agent` `ai-search` `automation` `bilibili` `claude-code` `cli` `cursor` `free-api` `llm-tools` `mcp` `python` `reddit-scraper` `twitter-scraper` `web-scraper` `xiaohongshu` `youtube-transcript` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-02-24 |
| 📦 **Latest release** | [v1.6.2](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.2) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3.3 MB |
| 🌐 **Website** | https://agent-reach.ai |

## 📦 Recent releases

### [v1.6.2](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.6.2)
<sub>2026-12-12 · 9d ago</sub>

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
<sub>2026-10-23 · 1mo ago</sub>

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

### [v1.4.2](https://github.com/Panniantong/Agent-Reach/releases/tag/v1.4.2) — v1.4.2 — 诚实瘦身：移除失修渠道，新增转写与 doctor --json
<sub>2026-06-10 · 6mo ago</sub>

> **渠道调整**
> **移除抖音、微博、微信公众号三个渠道。** 原因很直接——它们已经名不副实：
> - **抖音**：上游 douyin-mcp-server 已停止维护（archived），且需要手动起本地服务的 4 步配置，几乎没人能配通
> - **微博**：依赖一个久未维护的个人 fork，实际已不可用
> - **微信公众号**：全文阅读被反爬拦截越来越严重（#339），却还在宣传"零配置可用"
> 与其展示坏掉的承诺，不如诚实下架。等有可靠的上游方案时它们会回来（v1.4.0 移除 Discord/头条是同样的逻辑）。现在的口径：**13 个平台，6 个真零配置**。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [docs: add Agent Reach Cloud section to ZH and EN READMEs (#1137)](https://github.com/Panniantong/Agent-Reach/commit/b3461cefbb36f9839957887a1b088c1a3d28c160) | Panniantong |
| 2026-12-12 | [Merge pull request #1089 from Panniantong/release/1.6.2](https://github.com/Panniantong/Agent-Reach/commit/3bf3f00078d32d023b3ee150906e7cd006312e8a) | Panniantong |
| 2026-12-12 | [ci: give pipx a private home in the 1.5 upgrade rehearsal](https://github.com/Panniantong/Agent-Reach/commit/8c867f25745bd84b7a82a37ae3c007b0046186ed) | Panniantong |
| 2026-12-12 | [release: 1.6.2](https://github.com/Panniantong/Agent-Reach/commit/2848d165b598da66a985c759471b8e3a50ecc952) | Panniantong |
| 2026-11-24 | [Merge pull request #1024 from Panniantong/fix/security-report-1-6-1](https://github.com/Panniantong/Agent-Reach/commit/8d9ecc1f5521fe7d223cde782aaa4005695e2671) | Panniantong |
| 2026-11-24 | [fix: block bili-cli's browser-cookie3 outright; reinstall CloakBrowse…](https://github.com/Panniantong/Agent-Reach/commit/5673cb94d6660309d6172befdb1940f5a45fb8a2) | Panniantong |
| 2026-11-24 | [fix: tighten b23.tv check, keep bili-cli off real browsers on Windows…](https://github.com/Panniantong/Agent-Reach/commit/690c6c3f797724c573c534e63aeff1f4857302db) | Panniantong |
| 2026-11-22 | [Merge pull request #1021 from LohseZSai/feat/mcp-coexistence-priority](https://github.com/Panniantong/Agent-Reach/commit/a8ab1e9a2475957d759eac2dbedfe91b0a1e1021) | Panniantong |
| 2026-11-22 | [docs(skill): short-circuit to Agent Reach MCP when mounted in session](https://github.com/Panniantong/Agent-Reach/commit/78940d886474e10370dd0991148da16239fcd3b1) | 龙舌兰 |
| 2026-11-08 | [Merge pull request #934 from Panniantong/fix/reddit-linkedin-instagra…](https://github.com/Panniantong/Agent-Reach/commit/c70ae6da5d39bc90e09ad2ae0575ccc89f31e284) | Panniantong |

[See all commits ↗](https://github.com/Panniantong/Agent-Reach/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Panniantong/Agent-Reach.git
```
