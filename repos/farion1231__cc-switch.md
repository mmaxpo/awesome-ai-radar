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
| ⭐ **Stars** | 159.7k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [725](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.50](https://github.com/farion1231/cc-switch/releases/tag/v4.0.50) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 129.1 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.50](https://github.com/farion1231/cc-switch/releases/tag/v4.0.50) — CC Switch v4.0.50
<sub>2026-12-07 · today</sub>

> **CC Switch v4.0.50**
> 本版本让 Antigravity 更方便地调思考强度：直连第三方供应商时，Gemini 4 的思考等级也能用了；路由和聚合模式下，可以在命令行里用 `/effort` 切换；34 个预设会自动填好 Gemini 4 的模型和思考等级，深链接也能带上模型表。WorkBuddy 新增 73 个供应商预设。
> 修复方面：Windows 上新版 WorkBuddy 正在运行却被当成没运行，积分一直不刷新；应用页把检测失败的工具显示成「未安装」，过一段时间才恢复；按 Gemini 协议从 New API 中转获取模型列表时提示没有模型；Claude Code 分叉出的会话被归到「未知目录」；DeepSeek Harness 压缩上下文的用量没有计入。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-ja.md)**
> ---
> **新增**
> …

### [v4.0.49](https://github.com/farion1231/cc-switch/releases/tag/v4.0.49) — CC Switch v4.0.49
<sub>2026-12-06 · yesterday</sub>

> **CC Switch v4.0.49**
> 本版本让全部 19 个应用都能在「设置 → 应用配置」里指定配置目录，新补上的有 Claude Desktop、MiniMax Code、Kimi Code、Antigravity、GitHub Copilot CLI、WorkBuddy、CodeBuddy 和 Qoder CLI。Codex 的 Chat 格式供应商可以选择用哪个字段开关思考，Linux 的终端列表新增 Ptyxis 等五款终端，Antigravity 的深链接可以导入 OpenAI 兼容网关。
> 4.0.48 起 Linux 默认启用 WebView 加速，但较旧的 WebKitGTK 在 NVIDIA 显卡上长时间运行后会卡死窗口；本版本把加速门槛提到 WebKitGTK 2.54.4，更早的版本恢复软件渲染。其他修复包括：Claude Code 附带的文本文件经格式转换后被丢掉，GPT-6.2 经 OpenAI Responses 格式供应商时缓存命中低，上游回空 `finish_reason` 时工具调用被当成正常结束，Grok Build 收到不带 `annotations` 的回复时报错，Azure OpenAI 的 Codex 预设不使用填写的 Key，WSL 里找不到用 nvm / mise 装的 npm，同步或导入数据后全局代理没有更新，以及 Codex 官方额度保护在刷新额度后仍拦截请求。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-ja.md)**
> ---
> **新增**
> …

### [v4.0.48](https://github.com/farion1231/cc-switch/releases/tag/v4.0.48) — CC Switch v4.0.48
<sub>2026-12-04 · 3d ago</sub>

> **CC Switch v4.0.48**
> 本版本新增第 19 个应用 Qoder CLI，国际版和国内版作为同一个应用管理。欢迎框换成了一份引导教程，老用户更新后也会看到一次，之后可以在关于页重看。Antigravity 账号可以在应用内登录，托盘列出全部应用（共存式应用可以在托盘里添加供应商），Codex 会话能按归档状态筛选。Linux 默认启用 WebView 加速，支持毛玻璃的 Wayland 桌面上托盘面板换成毛玻璃背景。
> 修复包括：系统代理软件退出后本地路由一直报 502，Claude Code 经 OpenAI 格式供应商时会话记录里用量为 0，Codex 只思考没回复的回合被当成正常结束，不接受 `temperature` / `top_p` 的 Responses 网关请求失败，Codex 的内置搜索在 Gemini 中转和聚合模式下报错，Antigravity 没有可用登录时查额度弹出登录页，Linux 窗口每次从托盘恢复都变大，Windows 商店版 Codex 找不到，以及带 BOM 的 DeepSeek Harness 配置读取失败。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-ja.md)**
> ---
> **新增**
> …

### [v4.0.47](https://github.com/farion1231/cc-switch/releases/tag/v4.0.47) — CC Switch v4.0.47
<sub>2026-12-02 · 5d ago</sub>

> **CC Switch v4.0.47**
> 本版本为云同步增加了加密：填了加密密钥后，WebDAV 和 S3 同步的数据在本机加密后再上传，存储服务商看不到其中的 API Key，密钥不一致的设备也不会误覆盖云端数据。用量统计的热力图点一下某天就能在原地看当天的合计和按小时趋势，按住 Shift 还能选一段连续日期。授权中心不再自动收录你没添加过的登录。Antigravity 的第三方模型在 Gemini 原生协议下可以读图片，CodeBuddy IDE 插件的用量也能导入了。
> 修复包括：Windows 上 Antigravity 添加账号时关掉终端仍要等到超时，只装了 Antigravity 桌面版时不显示额度，Codex CLI 0.172 刷新登录后托管的官方账号请求失败，`codex login --with-api-key` 的登录在第一次切到第三方时被删，聚合模式丢掉 Codex 会话请求头，Windows 上供应商 ID 带中文时 Claude Code 打开终端失败，Claude Code 在 stable 通道时一直提示可更新，OpenClaw 编辑时新加的模型选不到，OpenCode OMO 写入失败后状态不一致，以及 macOS 右键菜单总是英文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-ja.md)**
> ---
> **新增**
> …

### [v4.0.46](https://github.com/farion1231/cc-switch/releases/tag/v4.0.46) — CC Switch v4.0.46
<sub>2026-12-01 · 6d ago</sub>

> **CC Switch v4.0.46**
> 本版本为 Antigravity 增加了路由、故障转移和聚合模式：和 Claude Code、Codex 一样，可以经本地路由转发、记录用量，一家出错时自动换下一家，也可以把多家供应商的模型放进 agy 的同一个模型列表。Antigravity 的路由和聚合模式暂时还不支持和 OpenAI Responses、Anthropic Messages 格式之间的转换，后续会做。Antigravity 的模型可以填显示名、上下文窗口、输出上限和思考等级，路由时在 agy 的模型菜单里直接切换思考强度。设置里的全局代理现在覆盖 CC Switch 启动的所有程序：打开终端、安装升级工具、MCP 连通性检查和登录终端都会走它。
> 修复包括：Claude Code 经 OpenAI 兼容中转用 Gemini 模型时缓存命中率归零，模型映射后 Claude Code 丢掉思考块，Codex 显式模型列表提前压缩上下文，Windows 后台查 Antigravity 额度弹出终端，Antigravity 官方卡默认不显示额度，Claude Code 带长附件的请求丢失耗时和首字时间，WorkBuddy 获取模型列表丢掉图片模型，以及 Antigravity 添加账号时的多处问题。
> > ⚠️ Antigravity 的直连模式暂不支持第三方模型的思考等级：直连时 agy 不会给网关模型发思考强度，选的档位不生效。要用第三方平台提供的模型（比如中转的 Gemini 模型）调思考等级，请打开路由或聚合模式。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-ja.md)**
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [docs(release): add v4.0.50 release notes](https://github.com/farion1231/cc-switch/commit/b0950d3d7aec1bdc25b23ec89fb401349e533609) | farion1231 |
| 2026-12-07 | [chore(release): v4.0.50](https://github.com/farion1231/cc-switch/commit/0b2dcd60699e458efe7202c552a430d40b70a847) | farion1231 |
| 2026-12-07 | [docs(manual): cover v4.0.50 changes](https://github.com/farion1231/cc-switch/commit/f74b548c2b2930c021a79aa2b38270c6526973e2) | farion1231 |
| 2026-12-07 | [feat(agy): warn when a system-wide Antigravity gateway overrides CC S…](https://github.com/farion1231/cc-switch/commit/06ff9e4442bf7dbaf1db1d8950349249dc249676) | farion1231 |
| 2026-12-07 | [feat(deeplink): import Antigravity model tables and thinking levels](https://github.com/farion1231/cc-switch/commit/0dab2c55938440a54e55ade50a9cb60aad1dd2d3) | farion1231 |
| 2026-12-07 | [fix(usage): count DeepSeek Harness compaction requests](https://github.com/farion1231/cc-switch/commit/874110d9fb0d1b8d2ca10f386659562d7f7503fb) | farion1231 |
| 2026-12-07 | [fix(plugins): fall back to the Claude desktop app's bundled CLI on Wi…](https://github.com/farion1231/cc-switch/commit/7ada0cc6ba389f82e035e66b5f009ff5d2c0a2d5) | farion1231 |
| 2026-12-07 | [fix(model-fetch): read New API model lists on the Gemini protocol](https://github.com/farion1231/cc-switch/commit/e10cda45e8976935f509e5373111d1198fd128d7) | farion1231 |
| 2026-12-07 | [feat(agy): let /effort switch levels in routing and aggregation](https://github.com/farion1231/cc-switch/commit/9c4e17517a6563f31bb523c33d9b9b49f16afeb7) | farion1231 |
| 2026-12-07 | [feat(agy): ship Gemini 4 models and thinking levels with 34 presets](https://github.com/farion1231/cc-switch/commit/2bd5e0bebd639ae20dd54327c3f10bd330468572) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
