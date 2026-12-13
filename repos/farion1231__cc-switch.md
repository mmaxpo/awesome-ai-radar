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
| ⭐ **Stars** | 160.9k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [742](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.54](https://github.com/farion1231/cc-switch/releases/tag/v4.0.54) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 130.6 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.54](https://github.com/farion1231/cc-switch/releases/tag/v4.0.54) — CC Switch v4.0.54
<sub>2026-12-13 · today</sub>

> **CC Switch v4.0.54**
> 这是一个维护版本。Antigravity 用了第三方网关卡又没有官方卡的用户，现在可以切回官方登录；额度查询更快返回，5 分钟内重复查看直接复用结果。Codex 不再因为登录超过 8 天没刷新就判定过期，新的账号模型（如 GPT-6.3 Astra）能正常出现；聚合模式下取不到官方模型列表时，已配置的模型也不会从选择器里消失；从卡片打开终端在 Codex 0.177 上恢复正常。
> 路由方面修复了 DeepSeek 明文思考内容在 Responses 转换中丢失导致的 400、GPT-6.3 Astra 系统提示词命中不了缓存、Claude 请求地址填成完整端点时路径重复导致的 404。另外，会话页默认显示全部应用，同一仓库里的同名技能能区分开，Windows 上不再重复识别 Tern 管理的 OMP，长时间后台运行时会主动回收空闲内存。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-ja.md)**
> ---
> **Antigravity**
> …

### [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — CC Switch v4.0.53
<sub>2026-12-12 · yesterday</sub>

> **CC Switch v4.0.53**
> 本版本让授权中心里的每个官方账号都有了自己的供应商卡片，多个官方账号在供应商列表里一目了然。路由模式下，现在可以为单个供应商把发往上游的请求改成流式或非流式，用来对付只接受其中一种的上游。MCP 页会提示本机还有哪些 MCP 没纳入管理，可以勾选导入。
> 修复方面：Grok Build 经过格式转换的上游（OpenAI Chat、Anthropic）重新可用，Responses 上游偶尔少字段也不再报错；Codex 不再把你自己起的 `model_provider` 改成 `custom`，以前的会话可以接着用；另外修复了 OpenCode v2 的 MCP 配置、火山引擎 Coding Plan 用量、切到 OpenAI 官方后继续压缩过的会话报错、Windows 上 Scoop 安装的工具升级等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-ja.md)**
> ---
> **新增**
> …

### [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — CC Switch v4.0.52
<sub>2026-12-10 · 3d ago</sub>

> **CC Switch v4.0.52**
> 本版本支持了 WorkBuddy 的国际版 WorkBuddy AI，和国内版合并成同一个应用，在「应用」页选择版本。额度条上新增时间进度线，一眼就能看出额度用得快还是慢；Codex 聚合模式可以让第三方主模型把子任务交给官方模型。
> 修复方面：删除聚合里的 Antigravity 供应商不会再让 CC Switch 卡死；WorkBuddy 5.13 可以正常切换账号；Windows 上 Antigravity 能加载同步过去的技能；另外修复了 Claude 模型显示未定价、Codex 改了模型后提示不支持图片、GitHub Copilot 的 MAI Code 模型无法使用等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-ja.md)**
> ---
> **新增**
> …

### [v4.0.51](https://github.com/farion1231/cc-switch/releases/tag/v4.0.51) — CC Switch v4.0.51
<sub>2026-12-08 · 5d ago</sub>

> **CC Switch v4.0.51**
> 本版本以修复为主。Codex 通过格式转换使用 DeepSeek、Kimi、Claude 等模型时，运行后台命令不再让缓存反复失效；官方额度保护到达阈值后，不会再因为查询失败或并发请求提前放行；Antigravity 可以直接使用 Google 官方的 Gemini API Key，聚合模式下也不会再只剩内置模型。
> 新增方面：Codex 可以为每个模型选择工具模式，MCP 工具太多被上游拒绝时，可以改用 Code Mode；Claude Desktop 可以自定义 User-Agent、请求头和请求体；用量统计的表格可以点表头排序；设置的「应用配置」页右侧多了一列图标，点一下就跳到对应的应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-ja.md)**
> ---
> **新增**
> …

### [v4.0.50](https://github.com/farion1231/cc-switch/releases/tag/v4.0.50) — CC Switch v4.0.50
<sub>2026-12-07 · 6d ago</sub>

> **CC Switch v4.0.50**
> 本版本让 Antigravity 更方便地调思考强度：直连第三方供应商时，Gemini 4 的思考等级也能用了；路由和聚合模式下，可以在命令行里用 `/effort` 切换；34 个预设会自动填好 Gemini 4 的模型和思考等级，深链接也能带上模型表。WorkBuddy 新增 73 个供应商预设。
> 修复方面：Windows 上新版 WorkBuddy 正在运行却被当成没运行，积分一直不刷新；应用页把检测失败的工具显示成「未安装」，过一段时间才恢复；按 Gemini 协议从 New API 中转获取模型列表时提示没有模型；Claude Code 分叉出的会话被归到「未知目录」；DeepSeek Harness 压缩上下文的用量没有计入。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.50-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [docs(deeplink): cover every provider app in the link generator and gu…](https://github.com/farion1231/cc-switch/commit/f89bd58e65d6d42c701d3aba29a3ffb59cd4ac61) | farion1231 |
| 2026-12-13 | [fix(deeplink): accept a config payload in ZCode provider links](https://github.com/farion1231/cc-switch/commit/06f197cf69191e269c89a3bc6470424657f03496) | farion1231 |
| 2026-12-13 | [docs(release): add v4.0.54 release notes](https://github.com/farion1231/cc-switch/commit/89ba960397b01acb848b6727bc355e8a015c27a0) | farion1231 |
| 2026-12-13 | [chore(release): v4.0.54](https://github.com/farion1231/cc-switch/commit/3dee8ef96dc83f507990c6f01a225b832276893e) | farion1231 |
| 2026-12-13 | [feat(sessions): open the Sessions page on all apps from the sidebar](https://github.com/farion1231/cc-switch/commit/07421e82ae6bcaf73a876d00a6dfec205fafdbb3) | farion1231 |
| 2026-12-13 | [fix(skills): show the in-repo path for same-named skills from one rep…](https://github.com/farion1231/cc-switch/commit/5a6a69eab65b3feed2089017a1285ec382935c74) | farion1231 |
| 2026-12-13 | [fix(codex): reuse the account's cached official list when the login i…](https://github.com/farion1231/cc-switch/commit/33b4f35d344e5d91411412d6e23f39d38ea87985) | farion1231 |
| 2026-12-13 | [fix(codex): stop passing model_supports_reasoning_summaries to the te…](https://github.com/farion1231/cc-switch/commit/80ea5b1eeeffd319964c160a0548c4b993a95ad9) | farion1231 |
| 2026-12-13 | [fix(codex): judge login staleness by the access token's exp, not only…](https://github.com/farion1231/cc-switch/commit/18d908925b8780f27da8eb8e3a0dc8e1b77960ca) | farion1231 |
| 2026-12-13 | [fix(agy): keep a native-login official card so a gateway card can't s…](https://github.com/farion1231/cc-switch/commit/a04a8e2a97eb9814d46cac5bceee50120430ae04) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
