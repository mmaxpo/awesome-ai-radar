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
| ⭐ **Stars** | 165.5k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [824](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.66](https://github.com/farion1231/cc-switch/releases/tag/v4.0.66) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 149.8 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.66](https://github.com/farion1231/cc-switch/releases/tag/v4.0.66) — CC Switch v4.0.66
<sub>2026-12-30 · today</sub>

> **CC Switch v4.0.66**
> Windows 上现在可以从会话管理里一键恢复会话；隐私过滤可以添加自己的关键词和正则规则；请求显示「未定价」时，点一下就能补上价格。界面新增巴西葡萄牙语。
> Claude Code 经路由使用时，上游中途报错被当成正常回答、数据库损坏后 CC Switch 打不开、OpenCode 的历史用量越算越多，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-ja.md)**
> **升级前请看**
> 这一条只和已经添加了 **Kimi For Coding** 的用户有关。Kimi 正在下线旧模型，而更新不会改动已经保存的供应商，请自己改一次：
> …

### [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — CC Switch v4.0.65
<sub>2026-12-29 · 2d ago</sub>

> **CC Switch v4.0.65**
> Grok Build Desktop（原来的 Cursor）现在可以和 Grok Build CLI 一起管理：切换登录账号、同步第三方 API Key、MCP 和插件，也能统计它的用量。
> 用量数据可以导出成 Excel 或 CSV。添加 Claude 账号时没走系统代理、Codex 走路由后生图工具消失、llama.cpp 上的 Qwen 模型在 Claude Code 里报错，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-ja.md)**
> **升级前请看**
> 以下两条只和装了 Grok Build Desktop 的用户有关：
> …

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · 3d ago</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · 4d ago</sub>

> **CC Switch v4.0.63**
> 在 Codex 会话中途调整推理强度，经路由使用第三方供应商时现在会真正生效。Windows 上应用内更新后，Claude Code、Codex 等工具不会再突然变成没安装。
> 修复了保存设置时可能把当前供应商换回旧的那家。Skills 检查更新快了很多，Kimi For Coding 预设也换成了 1M 上下文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-ja.md)**
> **升级前请看**
> - **用 Kimi For Coding 的**：`kimi-for-coding` 现在支持 1M 上下文，但已经添加的供应商不会自动更新。Claude Code 用户请编辑供应商，在配置 JSON 的 `env` 里把 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 和 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 都改成 `1048576`，再勾选「声明支持 1M」。也可以用预设重新添加一次。高速版 `kimi-for-coding-highspeed` 仍是 256K，不要改。
> …

### [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — CC Switch v4.0.62
<sub>2026-12-25 · 5d ago</sub>

> **CC Switch v4.0.62**
> 修复了 Codex 会话的两个问题：开着 Codex 时迁移会话历史，之后的对话会丢；聚合里的旧模型用不了时，整个会话卡死。
> 保存正在使用的 Codex 供应商时，也不会再清掉你在 Codex 里选的设置。用量页的输出速度更接近实际，Ultrafast 请求有了单独的标识和价格。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-ja.md)**
> ---
> **Codex**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [feat(usage): add the annual report (#11190)](https://github.com/farion1231/cc-switch/commit/1982a0cacfdd2fbadf3875da537c6742154b3b47) | funkpopo |
| 2026-12-31 | [fix(pi): parse block scalar modifiers in template frontmatter (#11204)](https://github.com/farion1231/cc-switch/commit/e2354e05ee63b061d5a6ee98db161b38878d9fb7) | jadelike-wine |
| 2026-12-31 | [fix(proxy): honor per-provider routing and preserve proxy credentials…](https://github.com/farion1231/cc-switch/commit/dacb5fe468936fce534677f65c7ceb747d872026) | YUZHEthefool |
| 2026-12-31 | [fix(usage): save model prices with more than four decimals (#11182)](https://github.com/farion1231/cc-switch/commit/f90fbe5b359e78542b6a9d3a084d6eb730fdae73) | qiushi-dev |
| 2026-12-31 | [fix(proxy): 避免 OpenCode 默认推理耗尽 Claude Code Auto Mode 初审预算 (#11196)](https://github.com/farion1231/cc-switch/commit/22cb10b7fcbf8d1a6c74996bf2cbe6fd90f0db49) | allenxu09 |
| 2026-12-31 | [feat: add per-provider proxy URL support (#9348)](https://github.com/farion1231/cc-switch/commit/ccd2bb8d690dd8a3265545150f73e8a0343cb553) | funkpopo |
| 2026-12-30 | [docs(release): credit the report of the second IPv6 fake-ip range](https://github.com/farion1231/cc-switch/commit/72f771a66f8aedafb08afe6332881ed6c99e96f9) | farion1231 |
| 2026-12-30 | [docs(release): add v4.0.66 release notes](https://github.com/farion1231/cc-switch/commit/5c254dd1220a8246b8770c5123f47a7f03e70694) | farion1231 |
| 2026-12-30 | [chore(release): v4.0.66](https://github.com/farion1231/cc-switch/commit/00f4553ffc5cb68b31cf074d0e4777aec7b87773) | farion1231 |
| 2026-12-30 | [test(database): make the failed restore case fail on Windows too](https://github.com/farion1231/cc-switch/commit/5a0fcea8915032fcf5f1a5493f97a390ec174028) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
