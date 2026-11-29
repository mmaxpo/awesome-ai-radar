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
| ⭐ **Stars** | 157.9k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [758](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 63% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 122.4 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — CC Switch v4.0.44
<sub>2026-11-27 · yesterday</sub>

> **CC Switch v4.0.44**
> 本版本新增对 ZCode（智谱的编程客户端）的支持：可以管理它的供应商和模型上限、MCP、Skills、提示词，查看会话并导入用量。Antigravity 账号改为全部交给 agy 自己处理：添加账号会打开终端，在 agy 里登录；额度用 agy 的 `/usage` 查，CC Switch 不再替 agy 登录、续期或查询。Claude Desktop 新增 Command Code 预设。
> 修复包括：Codex 经 Chat Completions 中转调用 Gemini 时工具调用被拒，账号文件读不出时已保存的账号被覆盖，清理第三方 Key 残留时丢了暂存的 ChatGPT 登录，删除冲突的环境变量会删掉所有同名的行，获取模型列表混进图片、视频等非对话模型，skills.sh 装不上只放在 `.claude/skills` 下的技能，托盘面板过早出现滚动条，只显示 Grok Build 时授权中心没有 xAI 卡，本地路由转换流式响应时单个事件不限大小，以及几处报错和提示文字。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-ja.md)**
> ---
> **新增**
> …

### [v4.0.43](https://github.com/farion1231/cc-switch/releases/tag/v4.0.43) — CC Switch v4.0.43
<sub>2026-11-26 · 2d ago</sub>

> **CC Switch v4.0.43**
> 本版本为授权中心增加了「自动查询额度」开关：关掉后，官方账号的额度只在你点刷新时才查，适合经代理上网、不想在代理就绪前直连官方服务的情况。托盘里也能直接切换 Antigravity 官方账号，每个账号旁边显示剩余额度。「应用」页现在认得 OpenCode 2，能正确检查更新、升级和卸载；OpenCode 2.4 的会话也能显示助手回复了。用量统计的速度只算成功的请求，并剔除中转缓冲后一次性吐出的异常值。
> 修复包括：先用 Chat Completions 供应商、再在直连模式下切回官方 ChatGPT 时 Codex 会话无法继续，macOS 每次退出后菜单栏图标位置被重置，`~/.gemini/.env` 里带引号的值，带块注释的 OpenClaw 配置被写坏，删除环境变量后 shell 配置丢了末尾换行，以及 Pi 的插件识别和更新问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-ja.md)**
> ---
> **新增**
> …

### [v4.0.42](https://github.com/farion1231/cc-switch/releases/tag/v4.0.42) — CC Switch v4.0.42
<sub>2026-11-25 · 4d ago</sub>

> **CC Switch v4.0.42**
> 本版本让 **GitHub Copilot** 供应商支持 Copilot 的 **Auto 自动选模型**：在 Claude、Codex 或 Claude Desktop 的模型列表里选「GitHub Copilot 自动选择」，每次对话由 Copilot 决定用哪个模型，Copilot Free 账号也能用。
> 本版本还修复了 4.0.41 引入的问题：所有应用的供应商卡片都显示「agy 在用」，副标题也被换成 Antigravity 账号邮箱。另外，Antigravity 官方卡换号时，系统钥匙串第一次读回失败不会再把已经换好的账号绑定撤销。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-ja.md)**
> ---
> **新增**
> …

### [v4.0.41](https://github.com/farion1231/cc-switch/releases/tag/v4.0.41) — CC Switch v4.0.41
<sub>2026-11-25 · 4d ago</sub>

> **CC Switch v4.0.41**
> 本版本新增 **CodeBuddy** 支持（腾讯的 CLI 和桌面版共用一套配置）：可以管理自定义模型、MCP、Skills、提示词、会话和用量，在授权中心收集多个官方账号，查看套餐、积分和到期时间并随时切换。**Copilot CLI** 的供应商可以一键同步到 VS Code 的 Copilot 插件；**Grok 官方卡**显示订阅等级。
> 本版本还让 Claude 原生转发复用上游连接，主窗口和托盘面板启动时加载的代码更少，后台请求和供应商连通性检查失败时会说明原因，并加固了数据库文件权限、备份文件名、CONNECT 代理和深链接的安全检查。另外修复了 Codex 路由到 Opus / Sonnet 5.5 时工具调用后报「requires adaptive thinking」；Gemini Native 工具调用历史较长时报 400；旧请求的故障转移结果覆盖手动选的路由；Antigravity 卡片绑定的账号和授权中心不同步；Codex 分叉会话的用量一直不入账；Pi 插件被当成 pnpm 处理；Windows 上 Hermes 显示两处安装；macOS 更新后 Dock 栏多出一个图标等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.41-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.41-ja.md)**
> ---
> **新增**
> …

### [v4.0.40](https://github.com/farion1231/cc-switch/releases/tag/v4.0.40) — CC Switch v4.0.40
<sub>2026-11-23 · 6d ago</sub>

> **CC Switch v4.0.40**
> 本版本让 **Grok Build 的官方卡可以绑定授权中心里的 xAI 账号**，像 Claude、Codex 官方卡一样在多个 Grok 账号之间切换。**插件页**支持 Antigravity CLI；**用量统计**的供应商和模型列表加了缓存命中率；**小米 MiMo** 内置余额和 Token Plan 额度查询；授权中心的账号卡片跟随侧栏应用的顺序和隐藏设置。
> 本版本还加固了深链接导入 MCP、用量脚本、SQL 导入和非本机监听地址的安全检查，并提升了数据库、本地路由、用量同步、会话搜索和「应用」页的速度。另外修复了 Kimi Code Desktop 主 agent 的用量没统计；Antigravity 输出速度从 4.0.38 起虚高；T3 Code 和单独运行的 ACP 里的 Antigravity 会话看不到；Mistral 官方 API 开思考后回复为空；Kimi 原生 Responses 在并行看图工具调用后一直报 400；WorkBuddy 企业账号积分显示为已用完；托盘里看不到 xAI 额度、官方账号显示成网站域名；Skills 页的「发现」里出现重复的技能；「应用」页要等版本检查完才显示安装状态等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.40-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.40-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [perf(skills): cut discovery traffic and stalls, resolve HEAD branches…](https://github.com/farion1231/cc-switch/commit/df5069cf023a97ab28c1640d717e6c186a89ea93) | allenxu09 |
| 2026-11-29 | [fix(mcp): preserve empty command argument positions (#8561)](https://github.com/farion1231/cc-switch/commit/dc5145dabd618a05a1f088024fa094afeeb6134f) | Bortlesboat |
| 2026-11-29 | [fix(auth): prevent long quota note text from overflowing account name…](https://github.com/farion1231/cc-switch/commit/cc325d987d598ff9ac16faf44e859ded4083c952) | jimpablo |
| 2026-11-29 | [fix(mcp): import Hermes and OpenCode remote servers as Streamable HTT…](https://github.com/farion1231/cc-switch/commit/a02c3a1694107067f52bb6850d628677a4264eb9) | L4XB |
| 2026-11-29 | [fix(usage): import Pi sessions larger than the browser size limit (#8…](https://github.com/farion1231/cc-switch/commit/80b6a0030e5e2142f5ecb54d43ae0318bf3f3673) | lyfuci |
| 2026-11-29 | [fix(provider): extend IME-safe inputs to Claude, Pi, and Claude Deskt…](https://github.com/farion1231/cc-switch/commit/646b3d57ccf3c7114cc643b6d6a24c323f8c6e0c) | KtzeAbyss |
| 2026-11-29 | [fix(proxy): fall back to buffered deltas when Read tool done event ca…](https://github.com/farion1231/cc-switch/commit/de730a6d632fe06983a83874a0731eb1c4960be4) | ashel-wang |
| 2026-11-29 | [fix(providers): don't report success when re-adding an already-seeded…](https://github.com/farion1231/cc-switch/commit/27d10621b9877bb370ee7c959edaa69a8badbfdb) | kakiuwang-ui |
| 2026-11-29 | [fix(usage): select full local days in the custom date range picker (#…](https://github.com/farion1231/cc-switch/commit/69e4995dbeef7aa6570f1f1c94193311836dea4a) | wxwwt |
| 2026-11-29 | [fix(usage): widen provider filter to w-48 to match ModelsDevAutoSyncP…](https://github.com/farion1231/cc-switch/commit/ac2489292cecdcbc9c30d14326b1b71df4009881) | Chang-Yo |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
