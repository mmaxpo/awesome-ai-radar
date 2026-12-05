# farion1231/cc-switch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/farion1231/cc-switch)

> A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode,DeepSeek Harness and more. Only official website: ccswitch.io

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Desktop switcher for Claude Code, Codex, OpenCode providers & configs |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 159.3k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [724](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.48](https://github.com/farion1231/cc-switch/releases/tag/v4.0.48) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 126.5 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.48](https://github.com/farion1231/cc-switch/releases/tag/v4.0.48) — CC Switch v4.0.48
<sub>2026-12-04 · today</sub>

> **CC Switch v4.0.48**
> 本版本新增第 19 个应用 Qoder CLI，国际版和国内版作为同一个应用管理。欢迎框换成了一份引导教程，老用户更新后也会看到一次，之后可以在关于页重看。Antigravity 账号可以在应用内登录，托盘列出全部应用（共存式应用可以在托盘里添加供应商），Codex 会话能按归档状态筛选。Linux 默认启用 WebView 加速，支持毛玻璃的 Wayland 桌面上托盘面板换成毛玻璃背景。
> 修复包括：系统代理软件退出后本地路由一直报 502，Claude Code 经 OpenAI 格式供应商时会话记录里用量为 0，Codex 只思考没回复的回合被当成正常结束，不接受 `temperature` / `top_p` 的 Responses 网关请求失败，Codex 的内置搜索在 Gemini 中转和聚合模式下报错，Antigravity 没有可用登录时查额度弹出登录页，Linux 窗口每次从托盘恢复都变大，Windows 商店版 Codex 找不到，以及带 BOM 的 DeepSeek Harness 配置读取失败。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-ja.md)**
> ---
> **新增**
> …

### [v4.0.47](https://github.com/farion1231/cc-switch/releases/tag/v4.0.47) — CC Switch v4.0.47
<sub>2026-12-02 · 3d ago</sub>

> **CC Switch v4.0.47**
> 本版本为云同步增加了加密：填了加密密钥后，WebDAV 和 S3 同步的数据在本机加密后再上传，存储服务商看不到其中的 API Key，密钥不一致的设备也不会误覆盖云端数据。用量统计的热力图点一下某天就能在原地看当天的合计和按小时趋势，按住 Shift 还能选一段连续日期。授权中心不再自动收录你没添加过的登录。Antigravity 的第三方模型在 Gemini 原生协议下可以读图片，CodeBuddy IDE 插件的用量也能导入了。
> 修复包括：Windows 上 Antigravity 添加账号时关掉终端仍要等到超时，只装了 Antigravity 桌面版时不显示额度，Codex CLI 0.172 刷新登录后托管的官方账号请求失败，`codex login --with-api-key` 的登录在第一次切到第三方时被删，聚合模式丢掉 Codex 会话请求头，Windows 上供应商 ID 带中文时 Claude Code 打开终端失败，Claude Code 在 stable 通道时一直提示可更新，OpenClaw 编辑时新加的模型选不到，OpenCode OMO 写入失败后状态不一致，以及 macOS 右键菜单总是英文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-ja.md)**
> ---
> **新增**
> …

### [v4.0.46](https://github.com/farion1231/cc-switch/releases/tag/v4.0.46) — CC Switch v4.0.46
<sub>2026-12-01 · 4d ago</sub>

> **CC Switch v4.0.46**
> 本版本为 Antigravity 增加了路由、故障转移和聚合模式：和 Claude Code、Codex 一样，可以经本地路由转发、记录用量，一家出错时自动换下一家，也可以把多家供应商的模型放进 agy 的同一个模型列表。Antigravity 的路由和聚合模式暂时还不支持和 OpenAI Responses、Anthropic Messages 格式之间的转换，后续会做。Antigravity 的模型可以填显示名、上下文窗口、输出上限和思考等级，路由时在 agy 的模型菜单里直接切换思考强度。设置里的全局代理现在覆盖 CC Switch 启动的所有程序：打开终端、安装升级工具、MCP 连通性检查和登录终端都会走它。
> 修复包括：Claude Code 经 OpenAI 兼容中转用 Gemini 模型时缓存命中率归零，模型映射后 Claude Code 丢掉思考块，Codex 显式模型列表提前压缩上下文，Windows 后台查 Antigravity 额度弹出终端，Antigravity 官方卡默认不显示额度，Claude Code 带长附件的请求丢失耗时和首字时间，WorkBuddy 获取模型列表丢掉图片模型，以及 Antigravity 添加账号时的多处问题。
> > ⚠️ Antigravity 的直连模式暂不支持第三方模型的思考等级：直连时 agy 不会给网关模型发思考强度，选的档位不生效。要用第三方平台提供的模型（比如中转的 Gemini 模型）调思考等级，请打开路由或聚合模式。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-ja.md)**
> ---
> …

### [v4.0.45](https://github.com/farion1231/cc-switch/releases/tag/v4.0.45) — CC Switch v4.0.45
<sub>2026-11-29 · 5d ago</sub>

> **CC Switch v4.0.45**
> 本版本把 Antigravity 的第三方供应商改成和 Claude Code 一样切换即生效：切换时把这张卡写进 `~/.gemini/config/config.json` 的 Enterprise Gateway，新开的 agy 和重启后的 Antigravity 桌面版都会用它，不用再从卡片打开终端。托盘也可以直接切换 Antigravity 的供应商卡片。Antigravity 桌面版的登录会随切号同步。Claude Desktop 的模型映射卡新增「完整 URL」开关，Skills 发现页不再重复下载没有变化的仓库。
> 修复包括：Windows 用户名带空格和括号时「应用」页装不上工具，Codex 用 Fable 5.2 时工具续轮被拦下，agy 查额度不走全局代理、找不到桌面安装器装的 `agy.exe`，AppImage 在较新的 Wayland 系统上启动即崩，Windows 上 Skills「只用软链接」用不了，托盘不显示 GitHub Copilot 额度，Kimi For Coding Global 查不到额度，Codex 聚合模式下独立联网搜索发错供应商，流式工具调用的名字为空，Pi 大会话不再导入用量，Hermes、OpenCode 的远程 MCP 被存成 SSE，MCP 空参数被丢掉，更多表单里的输入法问题，以及读屏软件把英文界面当中文朗读。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-ja.md)**
> ---
> **变更**
> …

### [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — CC Switch v4.0.44
<sub>2026-11-27 · 7d ago</sub>

> **CC Switch v4.0.44**
> 本版本新增对 ZCode（智谱的编程客户端）的支持：可以管理它的供应商和模型上限、MCP、Skills、提示词，查看会话并导入用量。Antigravity 账号改为全部交给 agy 自己处理：添加账号会打开终端，在 agy 里登录；额度用 agy 的 `/usage` 查，CC Switch 不再替 agy 登录、续期或查询。Claude Desktop 新增 Command Code 预设。
> 修复包括：Codex 经 Chat Completions 中转调用 Gemini 时工具调用被拒，账号文件读不出时已保存的账号被覆盖，清理第三方 Key 残留时丢了暂存的 ChatGPT 登录，删除冲突的环境变量会删掉所有同名的行，获取模型列表混进图片、视频等非对话模型，skills.sh 装不上只放在 `.claude/skills` 下的技能，托盘面板过早出现滚动条，只显示 Grok Build 时授权中心没有 xAI 卡，本地路由转换流式响应时单个事件不限大小，以及几处报错和提示文字。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix(proxy): improve GPT-6.2 prompt caching on standard openai_respons…](https://github.com/farion1231/cc-switch/commit/519440492cfaafa1374a326f901f8f7887a191aa) | 652036 |
| 2026-12-05 | [feat(settings): 补齐设置-应用配置中其余应用的自定义配置目录项 (#10319)](https://github.com/farion1231/cc-switch/commit/14507cba34e91ca8c3d39e7067bad144db41dbf7) | funkpopo |
| 2026-12-04 | [docs(release): add v4.0.48 release notes](https://github.com/farion1231/cc-switch/commit/73ce411e2c987dca21628678e731b947eb91b4b3) | farion1231 |
| 2026-12-04 | [chore(release): v4.0.48](https://github.com/farion1231/cc-switch/commit/b4ff33a06713fc0a11d9f750a8d9b2dab9b23bd7) | farion1231 |
| 2026-12-04 | [docs(manual): cover v4.0.48 changes](https://github.com/farion1231/cc-switch/commit/2502bde62747122ed767f3f77b8b6557deab93a3) | farion1231 |
| 2026-12-04 | [docs(readme): document switching Linux WebView to software rendering](https://github.com/farion1231/cc-switch/commit/73caffc85a272db8b3afb4a19f6ad49d980916d7) | farion1231 |
| 2026-12-04 | [feat(onboarding): show the tour once to every user, then the update s…](https://github.com/farion1231/cc-switch/commit/a3cad14cd7a82d04f582a7521b3cc86386eb12c5) | farion1231 |
| 2026-12-04 | [style(ui): thicken the scrollbar thumb on hover and while dragging](https://github.com/farion1231/cc-switch/commit/84463b35d1263d8e84c95a2ab53b4571838b6feb) | farion1231 |
| 2026-12-04 | [fix(sessions): enter directories when revealing them on Windows and L…](https://github.com/farion1231/cc-switch/commit/fb2a55a39189524c7fbf59db53f197b43701e17b) | farion1231 |
| 2026-12-04 | [fix(codex): read GitHub Copilot reasoning_text from Chat responses](https://github.com/farion1231/cc-switch/commit/4fb5408580d511cc347347580e0851c15a1cc6ca) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
