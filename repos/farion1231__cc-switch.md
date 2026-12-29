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
| ⭐ **Stars** | 164.9k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [809](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 143.3 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — CC Switch v4.0.65
<sub>2026-12-29 · today</sub>

> **CC Switch v4.0.65**
> Grok Build Desktop（原来的 Cursor）现在可以和 Grok Build CLI 一起管理：切换登录账号、同步第三方 API Key、MCP 和插件，也能统计它的用量。
> 用量数据可以导出成 Excel 或 CSV。添加 Claude 账号时没走系统代理、Codex 走路由后生图工具消失、llama.cpp 上的 Qwen 模型在 Claude Code 里报错，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-ja.md)**
> **升级前请看**
> 以下两条只和装了 Grok Build Desktop 的用户有关：
> …

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · yesterday</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · 2d ago</sub>

> **CC Switch v4.0.63**
> 在 Codex 会话中途调整推理强度，经路由使用第三方供应商时现在会真正生效。Windows 上应用内更新后，Claude Code、Codex 等工具不会再突然变成没安装。
> 修复了保存设置时可能把当前供应商换回旧的那家。Skills 检查更新快了很多，Kimi For Coding 预设也换成了 1M 上下文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-ja.md)**
> **升级前请看**
> - **用 Kimi For Coding 的**：`kimi-for-coding` 现在支持 1M 上下文，但已经添加的供应商不会自动更新。Claude Code 用户请编辑供应商，在配置 JSON 的 `env` 里把 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 和 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 都改成 `1048576`，再勾选「声明支持 1M」。也可以用预设重新添加一次。高速版 `kimi-for-coding-highspeed` 仍是 256K，不要改。
> …

### [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — CC Switch v4.0.62
<sub>2026-12-25 · 3d ago</sub>

> **CC Switch v4.0.62**
> 修复了 Codex 会话的两个问题：开着 Codex 时迁移会话历史，之后的对话会丢；聚合里的旧模型用不了时，整个会话卡死。
> 保存正在使用的 Codex 供应商时，也不会再清掉你在 Codex 里选的设置。用量页的输出速度更接近实际，Ultrafast 请求有了单独的标识和价格。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-ja.md)**
> ---
> **Codex**
> …

### [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — CC Switch v4.0.61
<sub>2026-12-23 · 5d ago</sub>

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
| 2026-12-29 | [feat(apps): 合并展示 Desktop 与 CLI 安装状态，统一应用管理入口 (#11014)](https://github.com/farion1231/cc-switch/commit/c4c6674d53fcbe511d9880bd089f2ee062ab169a) | iSanae233 |
| 2026-12-29 | [fix(quota): show one limit per row on cards with more than two limits…](https://github.com/farion1231/cc-switch/commit/ff6503909063e290f2c41bfca6eeed2ffd078963) | funkpopo |
| 2026-12-29 | [feat(privacy-filter): support custom filter rules and built-in rule o…](https://github.com/farion1231/cc-switch/commit/8b1e2fba635d65553909a6baa395d20a172e767d) | funkpopo |
| 2026-12-29 | [feat(usage): add model pricing directly from an unpriced request (#11…](https://github.com/farion1231/cc-switch/commit/c8ee9d0c4e7854732e1a314f1e1b0d39b5d26830) | funkpopo |
| 2026-12-28 | [docs(release): add v4.0.65 release notes](https://github.com/farion1231/cc-switch/commit/ce808d425fad3a4bc1fecab286e06749cb2ff9c8) | farion1231 |
| 2026-12-28 | [chore(release): v4.0.65](https://github.com/farion1231/cc-switch/commit/77f5b1a1859a42f784dbb4182f235b07bfe98a05) | farion1231 |
| 2026-12-28 | [docs(agy): note direct thinking levels for Gemini Helium and 3.8 Flash](https://github.com/farion1231/cc-switch/commit/fe7e6b53fba8642e8694a0dcab07eacb78959b73) | farion1231 |
| 2026-12-28 | [test(usage): allow PowerShell's banner when the hook script is missing](https://github.com/farion1231/cc-switch/commit/791e68f5155766134f1c32a0012e3975be4c26b8) | farion1231 |
| 2026-12-28 | [fix(usage): price model IDs that spell the version dot as a dash](https://github.com/farion1231/cc-switch/commit/d0d72838238d36115341ab6ce1740b4eb5ffc8ea) | farion1231 |
| 2026-12-28 | [fix(proxy): show GitHub Copilot reasoning_text as thinking in Claude …](https://github.com/farion1231/cc-switch/commit/eb7d8f535aee0d9764dac88178943943b222d014) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
