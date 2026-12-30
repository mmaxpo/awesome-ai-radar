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
| ⭐ **Stars** | 165.2k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [825](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 147.5 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — CC Switch v4.0.65
<sub>2026-12-29 · yesterday</sub>

> **CC Switch v4.0.65**
> Grok Build Desktop（原来的 Cursor）现在可以和 Grok Build CLI 一起管理：切换登录账号、同步第三方 API Key、MCP 和插件，也能统计它的用量。
> 用量数据可以导出成 Excel 或 CSV。添加 Claude 账号时没走系统代理、Codex 走路由后生图工具消失、llama.cpp 上的 Qwen 模型在 Claude Code 里报错，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-ja.md)**
> **升级前请看**
> 以下两条只和装了 Grok Build Desktop 的用户有关：
> …

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · 2d ago</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · 3d ago</sub>

> **CC Switch v4.0.63**
> 在 Codex 会话中途调整推理强度，经路由使用第三方供应商时现在会真正生效。Windows 上应用内更新后，Claude Code、Codex 等工具不会再突然变成没安装。
> 修复了保存设置时可能把当前供应商换回旧的那家。Skills 检查更新快了很多，Kimi For Coding 预设也换成了 1M 上下文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-ja.md)**
> **升级前请看**
> - **用 Kimi For Coding 的**：`kimi-for-coding` 现在支持 1M 上下文，但已经添加的供应商不会自动更新。Claude Code 用户请编辑供应商，在配置 JSON 的 `env` 里把 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 和 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 都改成 `1048576`，再勾选「声明支持 1M」。也可以用预设重新添加一次。高速版 `kimi-for-coding-highspeed` 仍是 256K，不要改。
> …

### [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — CC Switch v4.0.62
<sub>2026-12-25 · 4d ago</sub>

> **CC Switch v4.0.62**
> 修复了 Codex 会话的两个问题：开着 Codex 时迁移会话历史，之后的对话会丢；聚合里的旧模型用不了时，整个会话卡死。
> 保存正在使用的 Codex 供应商时，也不会再清掉你在 Codex 里选的设置。用量页的输出速度更接近实际，Ultrafast 请求有了单独的标识和价格。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-ja.md)**
> ---
> **Codex**
> …

### [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — CC Switch v4.0.61
<sub>2026-12-23 · 6d ago</sub>

> **CC Switch v4.0.61**
> Claude Code 的聚合模式可以给 Haiku、Sonnet、Opus、Fable 四个档位分别选模型，后台任务和子代理不用再跟着用最贵的那个。
> 修复了 Codex 经路由使用部分供应商时没有终端和改文件工具，以及 Claude Code 接 DeepSeek 时忘记之前的思考、越跑越慢。Antigravity 切换账号也更可靠了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-ja.md)**
> ---
> **聚合模式**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [feat(pi): fill known model parameters after typing a model ID (#11104)](https://github.com/farion1231/cc-switch/commit/0263bbd149451920325bb4fcaa30c52ce78e9a8b) | lv-xiaoke |
| 2026-12-30 | [fix(apps): replace the enable switch and hidden icon with a three-sta…](https://github.com/farion1231/cc-switch/commit/26d6ac196b409287f0d5f15e9845e997b99ffd8c) | wlndysky |
| 2026-12-30 | [fix(usage): include the last 59 seconds when selecting today (#11150)](https://github.com/farion1231/cc-switch/commit/6c2fb8c788e17b23e55449ca806d5307efe81a14) | baituoo |
| 2026-12-30 | [fix(codex): 修复首次导入后无法手动选择关闭 WebSocket 的官方卡 (#11148)](https://github.com/farion1231/cc-switch/commit/9825d161205fc4c9206d962ef603c3943b6f6d11) | Ming-Sir-69 |
| 2026-12-30 | [refactor(apps): unify installation management under the app name (#11…](https://github.com/farion1231/cc-switch/commit/373b205ddc5f89e6e31d24337cb8b95566f30f60) | iSanae233 |
| 2026-12-29 | [docs(sponsors): refresh pinned Kimi banner and copy for K3.2 Flash](https://github.com/farion1231/cc-switch/commit/c491ea778ece41134020be02dd435f224e49136a) | farion1231 |
| 2026-12-29 | [fix(deeplink): load link icons when a proxy uses IPv6 fake-ip](https://github.com/farion1231/cc-switch/commit/c5a991cf4cb0590d6761b54c2897cb8d3e5e5eea) | farion1231 |
| 2026-12-29 | [fix(usage): read thinking level and plain model name from newer Kimi …](https://github.com/farion1231/cc-switch/commit/dada5bd14469eab13f501cfdab66a7fdce93a667) | farion1231 |
| 2026-12-29 | [fix(icons): show the Kimi logo in its official colors](https://github.com/farion1231/cc-switch/commit/796ede5f72eec792032be9094d4e95eafd3fccf3) | farion1231 |
| 2026-12-29 | [fix(kimi): hide the weekly quota Kimi no longer enforces](https://github.com/farion1231/cc-switch/commit/d8f3adb701d68e2f4b948bc7bdf930a32943bdb3) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
