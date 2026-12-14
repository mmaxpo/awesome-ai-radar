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
| ⭐ **Stars** | 161.2k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [749](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.55](https://github.com/farion1231/cc-switch/releases/tag/v4.0.55) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 130.9 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.55](https://github.com/farion1231/cc-switch/releases/tag/v4.0.55) — CC Switch v4.0.55
<sub>2026-12-14 · today</sub>

> **CC Switch v4.0.55**
> 这是一个维护版本。首先修复了部分老用户升级后无法启动的问题。Antigravity 开启 Unified Google Session 后，现在可以正常添加和切换账号。在 Codex 里给声明了音频能力的模型附上音频，现在会作为音频发给上游。Codex 自动关闭网页搜索的名单也重新核对了一遍：MiniMax 和智谱 GLM 不再被关掉。
> 此外还修复了几个问题：Windows 和 Linux 开着静默启动时，深链接导入弹窗不出现；托盘不显示 Codex OAuth 卡的额度；Windows 上卸载后的 Claude Desktop 仍留在「已安装」里。设置里快速连改两个开关、OpenCode 粘贴 V1 配置、部分预设模型显示未定价等问题也一并修好。用户手册和 README 也已更新，覆盖全部 19 个应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-ja.md)**
> ---
> **升级与启动**
> …

### [v4.0.54](https://github.com/farion1231/cc-switch/releases/tag/v4.0.54) — CC Switch v4.0.54
<sub>2026-12-13 · yesterday</sub>

> **CC Switch v4.0.54**
> 这是一个维护版本。Antigravity 用了第三方网关卡又没有官方卡的用户，现在可以切回官方登录；额度查询更快返回，5 分钟内重复查看直接复用结果。Codex 不再因为登录超过 8 天没刷新就判定过期，新的账号模型（如 GPT-6.3 Astra）能正常出现；聚合模式下取不到官方模型列表时，已配置的模型也不会从选择器里消失；从卡片打开终端在 Codex 0.177 上恢复正常。
> 路由方面修复了 DeepSeek 明文思考内容在 Responses 转换中丢失导致的 400、GPT-6.3 Astra 系统提示词命中不了缓存、Claude 请求地址填成完整端点时路径重复导致的 404。另外，会话页默认显示全部应用，同一仓库里的同名技能能区分开，Windows 上不再重复识别 Tern 管理的 OMP，长时间后台运行时会主动回收空闲内存。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-ja.md)**
> ---
> **Antigravity**
> …

### [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — CC Switch v4.0.53
<sub>2026-12-12 · 2d ago</sub>

> **CC Switch v4.0.53**
> 本版本让授权中心里的每个官方账号都有了自己的供应商卡片，多个官方账号在供应商列表里一目了然。路由模式下，现在可以为单个供应商把发往上游的请求改成流式或非流式，用来对付只接受其中一种的上游。MCP 页会提示本机还有哪些 MCP 没纳入管理，可以勾选导入。
> 修复方面：Grok Build 经过格式转换的上游（OpenAI Chat、Anthropic）重新可用，Responses 上游偶尔少字段也不再报错；Codex 不再把你自己起的 `model_provider` 改成 `custom`，以前的会话可以接着用；另外修复了 OpenCode v2 的 MCP 配置、火山引擎 Coding Plan 用量、切到 OpenAI 官方后继续压缩过的会话报错、Windows 上 Scoop 安装的工具升级等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-ja.md)**
> ---
> **新增**
> …

### [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — CC Switch v4.0.52
<sub>2026-12-10 · 4d ago</sub>

> **CC Switch v4.0.52**
> 本版本支持了 WorkBuddy 的国际版 WorkBuddy AI，和国内版合并成同一个应用，在「应用」页选择版本。额度条上新增时间进度线，一眼就能看出额度用得快还是慢；Codex 聚合模式可以让第三方主模型把子任务交给官方模型。
> 修复方面：删除聚合里的 Antigravity 供应商不会再让 CC Switch 卡死；WorkBuddy 5.13 可以正常切换账号；Windows 上 Antigravity 能加载同步过去的技能；另外修复了 Claude 模型显示未定价、Codex 改了模型后提示不支持图片、GitHub Copilot 的 MAI Code 模型无法使用等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-ja.md)**
> ---
> **新增**
> …

### [v4.0.51](https://github.com/farion1231/cc-switch/releases/tag/v4.0.51) — CC Switch v4.0.51
<sub>2026-12-08 · 6d ago</sub>

> **CC Switch v4.0.51**
> 本版本以修复为主。Codex 通过格式转换使用 DeepSeek、Kimi、Claude 等模型时，运行后台命令不再让缓存反复失效；官方额度保护到达阈值后，不会再因为查询失败或并发请求提前放行；Antigravity 可以直接使用 Google 官方的 Gemini API Key，聚合模式下也不会再只剩内置模型。
> 新增方面：Codex 可以为每个模型选择工具模式，MCP 工具太多被上游拒绝时，可以改用 Code Mode；Claude Desktop 可以自定义 User-Agent、请求头和请求体；用量统计的表格可以点表头排序；设置的「应用配置」页右侧多了一列图标，点一下就跳到对应的应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.51-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [docs(release): add v4.0.55 release notes](https://github.com/farion1231/cc-switch/commit/82082b4c32a037206b04cfa071ebbde67ec785dd) | farion1231 |
| 2026-12-14 | [chore(release): v4.0.55](https://github.com/farion1231/cc-switch/commit/da9dc3a5e76cbd3f806e478325c254fbcbe8ea5a) | farion1231 |
| 2026-12-14 | [fix(usage): price preset model IDs that miss the pricing table](https://github.com/farion1231/cc-switch/commit/5c494729b17a7a5a374775e9a57bc4b7afd82ae7) | farion1231 |
| 2026-12-14 | [fix(opencode): accept V1 declarations pasted into the JSON editor](https://github.com/farion1231/cc-switch/commit/491dafd30f82ec8d154775b9a16b37a982bb32ce) | farion1231 |
| 2026-12-14 | [fix(plugins): stop reporting non-marketplace Antigravity plugins as u…](https://github.com/farion1231/cc-switch/commit/7cb3ace1acd204190482e5d2c8ef2125e50dba82) | farion1231 |
| 2026-12-14 | [fix(db): fill NULLs with column defaults when rebuilding proxy_config…](https://github.com/farion1231/cc-switch/commit/1a304134162bb509fda5a378cf0d42401a7eb7bc) | farion1231 |
| 2026-12-14 | [fix(codex): read the Linux desktop CLI version when picking the offic…](https://github.com/farion1231/cc-switch/commit/eaecd437f79480a0cdfec2d48e78029f05838ab9) | farion1231 |
| 2026-12-14 | [fix(tray): show Codex OAuth quota for cards outside the Codex app](https://github.com/farion1231/cc-switch/commit/4502c037202c68e4809e0c3dbd5162c4eafeb9cd) | farion1231 |
| 2026-12-14 | [fix(apps): stop counting a leftover data dir as an installed Claude D…](https://github.com/farion1231/cc-switch/commit/4af308d1fc1ab8c780741caef0c9dd12eb6feafd) | farion1231 |
| 2026-12-14 | [fix(openclaw): route the Qianwen Token Plan preset through the OpenAI…](https://github.com/farion1231/cc-switch/commit/ff796d8a213c806921aa17515f25f7ae633fbec2) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
