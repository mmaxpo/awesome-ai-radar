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
| ⭐ **Stars** | 160.7k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [741](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 130.0 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — CC Switch v4.0.53
<sub>2026-12-12 · today</sub>

> **CC Switch v4.0.53**
> 本版本让授权中心里的每个官方账号都有了自己的供应商卡片，多个官方账号在供应商列表里一目了然。路由模式下，现在可以为单个供应商把发往上游的请求改成流式或非流式，用来对付只接受其中一种的上游。MCP 页会提示本机还有哪些 MCP 没纳入管理，可以勾选导入。
> 修复方面：Grok Build 经过格式转换的上游（OpenAI Chat、Anthropic）重新可用，Responses 上游偶尔少字段也不再报错；Codex 不再把你自己起的 `model_provider` 改成 `custom`，以前的会话可以接着用；另外修复了 OpenCode v2 的 MCP 配置、火山引擎 Coding Plan 用量、切到 OpenAI 官方后继续压缩过的会话报错、Windows 上 Scoop 安装的工具升级等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-ja.md)**
> ---
> **新增**
> …

### [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — CC Switch v4.0.52
<sub>2026-12-10 · 2d ago</sub>

> **CC Switch v4.0.52**
> 本版本支持了 WorkBuddy 的国际版 WorkBuddy AI，和国内版合并成同一个应用，在「应用」页选择版本。额度条上新增时间进度线，一眼就能看出额度用得快还是慢；Codex 聚合模式可以让第三方主模型把子任务交给官方模型。
> 修复方面：删除聚合里的 Antigravity 供应商不会再让 CC Switch 卡死；WorkBuddy 5.13 可以正常切换账号；Windows 上 Antigravity 能加载同步过去的技能；另外修复了 Claude 模型显示未定价、Codex 改了模型后提示不支持图片、GitHub Copilot 的 MAI Code 模型无法使用等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-ja.md)**
> ---
> **新增**
> …

### [v4.0.51](https://github.com/farion1231/cc-switch/releases/tag/v4.0.51) — CC Switch v4.0.51
<sub>2026-12-08 · 4d ago</sub>

> **CC Switch v4.0.51**
> 本版本以修复为主。Codex 通过格式转换使用 DeepSeek、Kimi、Claude 等模型时，运行后台命令不再让缓存反复失效；官方额度保护到达阈值后，不会再因为查询失败或并发请求提前放行；Antigravity 可以直接使用 Google 官方的 Gemini API Key，聚合模式下也不会再只剩内置模型。
> 新增方面：Codex 可以为每个模型选择工具模式，MCP 工具太多被上游拒绝时，可以改用 Code Mode；Claude Desktop 可以自定义 User-Agent、请求头和请求体；用量统计的表格可以点表头排序；设置的「应用配置」页右侧多了一列图标，点一下就跳到对应的应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-ja.md)**
> ---
> **新增**
> …

### [v4.0.50](https://github.com/farion1231/cc-switch/releases/tag/v4.0.50) — CC Switch v4.0.50
<sub>2026-12-07 · 5d ago</sub>

> **CC Switch v4.0.50**
> 本版本让 Antigravity 更方便地调思考强度：直连第三方供应商时，Gemini 4 的思考等级也能用了；路由和聚合模式下，可以在命令行里用 `/effort` 切换；34 个预设会自动填好 Gemini 4 的模型和思考等级，深链接也能带上模型表。WorkBuddy 新增 73 个供应商预设。
> 修复方面：Windows 上新版 WorkBuddy 正在运行却被当成没运行，积分一直不刷新；应用页把检测失败的工具显示成「未安装」，过一段时间才恢复；按 Gemini 协议从 New API 中转获取模型列表时提示没有模型；Claude Code 分叉出的会话被归到「未知目录」；DeepSeek Harness 压缩上下文的用量没有计入。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-ja.md)**
> ---
> **新增**
> …

### [v4.0.49](https://github.com/farion1231/cc-switch/releases/tag/v4.0.49) — CC Switch v4.0.49
<sub>2026-12-06 · 6d ago</sub>

> **CC Switch v4.0.49**
> 本版本让全部 19 个应用都能在「设置 → 应用配置」里指定配置目录，新补上的有 Claude Desktop、MiniMax Code、Kimi Code、Antigravity、GitHub Copilot CLI、WorkBuddy、CodeBuddy 和 Qoder CLI。Codex 的 Chat 格式供应商可以选择用哪个字段开关思考，Linux 的终端列表新增 Ptyxis 等五款终端，Antigravity 的深链接可以导入 OpenAI 兼容网关。
> 4.0.48 起 Linux 默认启用 WebView 加速，但较旧的 WebKitGTK 在 NVIDIA 显卡上长时间运行后会卡死窗口；本版本把加速门槛提到 WebKitGTK 2.54.4，更早的版本恢复软件渲染。其他修复包括：Claude Code 附带的文本文件经格式转换后被丢掉，GPT-6.2 经 OpenAI Responses 格式供应商时缓存命中低，上游回空 `finish_reason` 时工具调用被当成正常结束，Grok Build 收到不带 `annotations` 的回复时报错，Azure OpenAI 的 Codex 预设不使用填写的 Key，WSL 里找不到用 nvm / mise 装的 npm，同步或导入数据后全局代理没有更新，以及 Codex 官方额度保护在刷新额度后仍拦截请求。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.49-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [docs(release): add v4.0.53 release notes](https://github.com/farion1231/cc-switch/commit/8f0a0e4d067040fb55416babf117e2ee35e5d48c) | farion1231 |
| 2026-12-12 | [chore(release): v4.0.53](https://github.com/farion1231/cc-switch/commit/cc75459ec32fd933a94d813ce5b8a56ad8b51b8d) | farion1231 |
| 2026-12-12 | [fix(sessions): show a loading state instead of empty counts on first …](https://github.com/farion1231/cc-switch/commit/415551575af4d45803728399900c7d79b7d7a0b3) | farion1231 |
| 2026-12-12 | [fix(coding-plan): query the Volcengine plan that matches the card's b…](https://github.com/farion1231/cc-switch/commit/fbfddb8cb75bd524762d622c092eac753f758775) | farion1231 |
| 2026-12-12 | [fix(opencode): read and write MCP servers under v2 mcp.servers](https://github.com/farion1231/cc-switch/commit/ee48eff084a4b0b438fcc7c4d7e6aa2589d39379) | farion1231 |
| 2026-12-12 | [fix(proxy): replace compaction when official names a rejected cmp_ item](https://github.com/farion1231/cc-switch/commit/34b2d9603bfcb517c6a2df9b2b38493c2b160abd) | farion1231 |
| 2026-12-12 | [fix(apps): use native separators in home-relative tool search paths](https://github.com/farion1231/cc-switch/commit/a76caf81843cea42f9672e6060049aa88dea021f) | farion1231 |
| 2026-12-12 | [fix(codex): fall back to the ChatGPT desktop's bundled CLI on Linux](https://github.com/farion1231/cc-switch/commit/c73c633b16c07d5160baeec28f94202859212143) | farion1231 |
| 2026-12-12 | [chore(codebuddy): rename the app to CodeBuddy CLI](https://github.com/farion1231/cc-switch/commit/7a58baeccfea948769b896ec6d97339a7806222f) | farion1231 |
| 2026-12-12 | [feat(pricing): seed Qwen4 35B-A3B pricing](https://github.com/farion1231/cc-switch/commit/2a95eae4e249d5f98da96aa3bbeffe84bed43534) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
