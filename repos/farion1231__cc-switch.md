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
| ⭐ **Stars** | 160.6k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [741](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 131.0 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — CC Switch v4.0.52
<sub>2026-12-10 · yesterday</sub>

> **CC Switch v4.0.52**
> 本版本支持了 WorkBuddy 的国际版 WorkBuddy AI，和国内版合并成同一个应用，在「应用」页选择版本。额度条上新增时间进度线，一眼就能看出额度用得快还是慢；Codex 聚合模式可以让第三方主模型把子任务交给官方模型。
> 修复方面：删除聚合里的 Antigravity 供应商不会再让 CC Switch 卡死；WorkBuddy 5.13 可以正常切换账号；Windows 上 Antigravity 能加载同步过去的技能；另外修复了 Claude 模型显示未定价、Codex 改了模型后提示不支持图片、GitHub Copilot 的 MAI Code 模型无法使用等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-ja.md)**
> ---
> **新增**
> …

### [v4.0.51](https://github.com/farion1231/cc-switch/releases/tag/v4.0.51) — CC Switch v4.0.51
<sub>2026-12-08 · 3d ago</sub>

> **CC Switch v4.0.51**
> 本版本以修复为主。Codex 通过格式转换使用 DeepSeek、Kimi、Claude 等模型时，运行后台命令不再让缓存反复失效；官方额度保护到达阈值后，不会再因为查询失败或并发请求提前放行；Antigravity 可以直接使用 Google 官方的 Gemini API Key，聚合模式下也不会再只剩内置模型。
> 新增方面：Codex 可以为每个模型选择工具模式，MCP 工具太多被上游拒绝时，可以改用 Code Mode；Claude Desktop 可以自定义 User-Agent、请求头和请求体；用量统计的表格可以点表头排序；设置的「应用配置」页右侧多了一列图标，点一下就跳到对应的应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-ja.md)**
> ---
> **新增**
> …

### [v4.0.50](https://github.com/farion1231/cc-switch/releases/tag/v4.0.50) — CC Switch v4.0.50
<sub>2026-12-07 · 4d ago</sub>

> **CC Switch v4.0.50**
> 本版本让 Antigravity 更方便地调思考强度：直连第三方供应商时，Gemini 4 的思考等级也能用了；路由和聚合模式下，可以在命令行里用 `/effort` 切换；34 个预设会自动填好 Gemini 4 的模型和思考等级，深链接也能带上模型表。WorkBuddy 新增 73 个供应商预设。
> 修复方面：Windows 上新版 WorkBuddy 正在运行却被当成没运行，积分一直不刷新；应用页把检测失败的工具显示成「未安装」，过一段时间才恢复；按 Gemini 协议从 New API 中转获取模型列表时提示没有模型；Claude Code 分叉出的会话被归到「未知目录」；DeepSeek Harness 压缩上下文的用量没有计入。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-ja.md)**
> ---
> **新增**
> …

### [v4.0.49](https://github.com/farion1231/cc-switch/releases/tag/v4.0.49) — CC Switch v4.0.49
<sub>2026-12-06 · 5d ago</sub>

> **CC Switch v4.0.49**
> 本版本让全部 19 个应用都能在「设置 → 应用配置」里指定配置目录，新补上的有 Claude Desktop、MiniMax Code、Kimi Code、Antigravity、GitHub Copilot CLI、WorkBuddy、CodeBuddy 和 Qoder CLI。Codex 的 Chat 格式供应商可以选择用哪个字段开关思考，Linux 的终端列表新增 Ptyxis 等五款终端，Antigravity 的深链接可以导入 OpenAI 兼容网关。
> 4.0.48 起 Linux 默认启用 WebView 加速，但较旧的 WebKitGTK 在 NVIDIA 显卡上长时间运行后会卡死窗口；本版本把加速门槛提到 WebKitGTK 2.54.4，更早的版本恢复软件渲染。其他修复包括：Claude Code 附带的文本文件经格式转换后被丢掉，GPT-6.2 经 OpenAI Responses 格式供应商时缓存命中低，上游回空 `finish_reason` 时工具调用被当成正常结束，Grok Build 收到不带 `annotations` 的回复时报错，Azure OpenAI 的 Codex 预设不使用填写的 Key，WSL 里找不到用 nvm / mise 装的 npm，同步或导入数据后全局代理没有更新，以及 Codex 官方额度保护在刷新额度后仍拦截请求。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-ja.md)**
> ---
> **新增**
> …

### [v4.0.48](https://github.com/farion1231/cc-switch/releases/tag/v4.0.48) — CC Switch v4.0.48
<sub>2026-12-04 · 7d ago</sub>

> **CC Switch v4.0.48**
> 本版本新增第 19 个应用 Qoder CLI，国际版和国内版作为同一个应用管理。欢迎框换成了一份引导教程，老用户更新后也会看到一次，之后可以在关于页重看。Antigravity 账号可以在应用内登录，托盘列出全部应用（共存式应用可以在托盘里添加供应商），Codex 会话能按归档状态筛选。Linux 默认启用 WebView 加速，支持毛玻璃的 Wayland 桌面上托盘面板换成毛玻璃背景。
> 修复包括：系统代理软件退出后本地路由一直报 502，Claude Code 经 OpenAI 格式供应商时会话记录里用量为 0，Codex 只思考没回复的回合被当成正常结束，不接受 `temperature` / `top_p` 的 Responses 网关请求失败，Codex 的内置搜索在 Gemini 中转和聚合模式下报错，Antigravity 没有可用登录时查额度弹出登录页，Linux 窗口每次从托盘恢复都变大，Windows 商店版 Codex 找不到，以及带 BOM 的 DeepSeek Harness 配置读取失败。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.48-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [feat(sessions): add a chapters-only view to the session outline (#9837)](https://github.com/farion1231/cc-switch/commit/deb12b5c61ff2117f97dd0325ebcefa824063240) | leecobaby |
| 2026-12-10 | [feat(providers): show each official account as an individual card (#1…](https://github.com/farion1231/cc-switch/commit/e34b91cfcf0a477df48b11492f1160c96b275fb7) | funkpopo |
| 2026-12-10 | [ci: register config.rs in macos_full](https://github.com/farion1231/cc-switch/commit/8d4d9bb88d3364f19b1c0ef9b4cfff8a7ff5c9a6) | farion1231 |
| 2026-12-10 | [feat(workbuddy): add AICodeMirror and AWS Bedrock chat presets](https://github.com/farion1231/cc-switch/commit/ea47bb8323a33f7e1a41c83fc219b8af12809072) | farion1231 |
| 2026-12-10 | [feat: set .cc-switch permission to 0700 (#10116)](https://github.com/farion1231/cc-switch/commit/32607bfbbb60bbb87b4e1b519e4080c6d23c3f20) | fatelei |
| 2026-12-10 | [fix(providers): block hidden list search shortcut behind panels (#7720)](https://github.com/farion1231/cc-switch/commit/c30eb4080b27e236a732f256bc641dbe80437ce2) | mo2g |
| 2026-12-10 | [fix(opencode): fall back to model IDs for blank display names (#7543)](https://github.com/farion1231/cc-switch/commit/c91b52a74f64a2934b634f22a278fd94f0e7fab3) | GalaxyKW |
| 2026-12-10 | [fix(proxy): include content in streaming message start (#7396)](https://github.com/farion1231/cc-switch/commit/7c69ecbf7372ae2db1a3eae7244f24cb789c4e98) | HP-network |
| 2026-12-10 | [feat(bundle): maintain Windows installer metadata for MSI packages (#…](https://github.com/farion1231/cc-switch/commit/9c1d7091e21fe1d0f26f6790502ae1b6ce2ffd88) | MisonL |
| 2026-12-10 | [docs(release): add v4.0.52 release notes](https://github.com/farion1231/cc-switch/commit/74136b06f997d59f3f5847bb4529596e30b52ba9) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
