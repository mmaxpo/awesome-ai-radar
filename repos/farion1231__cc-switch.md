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
| ⭐ **Stars** | 165.6k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [820](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.67](https://github.com/farion1231/cc-switch/releases/tag/v4.0.67) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 149.8 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.67](https://github.com/farion1231/cc-switch/releases/tag/v4.0.67) — CC Switch v4.0.67
<sub>2026-12-31 · today</sub>

> **CC Switch v4.0.67**
> 年底了，CC Switch 可以为你生成一份年度报告，回顾这一年用 AI 编程的情况，还能存成海报分享。供应商也可以单独设置代理了，需要代理的走代理，其他的不受影响。
> Qoder CLI 的缓存命中率只显示一半、费用偏高，Codex 压缩时切换模型后用量记错模型，以及 Skill 导入失败后留下不完整的文件，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.67-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.67-ja.md)**
> ---
> **年度报告**
> …

### [v4.0.66](https://github.com/farion1231/cc-switch/releases/tag/v4.0.66) — CC Switch v4.0.66
<sub>2026-12-30 · yesterday</sub>

> **CC Switch v4.0.66**
> Windows 上现在可以从会话管理里一键恢复会话；隐私过滤可以添加自己的关键词和正则规则；请求显示「未定价」时，点一下就能补上价格。界面新增巴西葡萄牙语。
> Claude Code 经路由使用时，上游中途报错被当成正常回答、数据库损坏后 CC Switch 打不开、OpenCode 的历史用量越算越多，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-ja.md)**
> **升级前请看**
> 这一条只和已经添加了 **Kimi For Coding** 的用户有关。Kimi 正在下线旧模型，而更新不会改动已经保存的供应商，请自己改一次：
> …

### [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — CC Switch v4.0.65
<sub>2026-12-29 · 3d ago</sub>

> **CC Switch v4.0.65**
> Grok Build Desktop（原来的 Cursor）现在可以和 Grok Build CLI 一起管理：切换登录账号、同步第三方 API Key、MCP 和插件，也能统计它的用量。
> 用量数据可以导出成 Excel 或 CSV。添加 Claude 账号时没走系统代理、Codex 走路由后生图工具消失、llama.cpp 上的 Qwen 模型在 Claude Code 里报错，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-ja.md)**
> **升级前请看**
> 以下两条只和装了 Grok Build Desktop 的用户有关：
> …

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · 4d ago</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · 5d ago</sub>

> **CC Switch v4.0.63**
> 在 Codex 会话中途调整推理强度，经路由使用第三方供应商时现在会真正生效。Windows 上应用内更新后，Claude Code、Codex 等工具不会再突然变成没安装。
> 修复了保存设置时可能把当前供应商换回旧的那家。Skills 检查更新快了很多，Kimi For Coding 预设也换成了 1M 上下文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-ja.md)**
> **升级前请看**
> - **用 Kimi For Coding 的**：`kimi-for-coding` 现在支持 1M 上下文，但已经添加的供应商不会自动更新。Claude Code 用户请编辑供应商，在配置 JSON 的 `env` 里把 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 和 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 都改成 `1048576`，再勾选「声明支持 1M」。也可以用预设重新添加一次。高速版 `kimi-for-coding-highspeed` 仍是 256K，不要改。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(config): explain Windows config directory links that cannot be fo…](https://github.com/farion1231/cc-switch/commit/43674eb74811c2b86056a8286466eb015ad748c6) | xyzxiaoma |
| 2027-01-01 | [fix(sync): show file sizes and clarify automatic upload triggers (#11…](https://github.com/farion1231/cc-switch/commit/c2eb84bcd6e51d82ea16aacf5a806fa019a24b2b) | zydo |
| 2027-01-01 | [fix(import): invalidate inactive database queries after SQL restore (…](https://github.com/farion1231/cc-switch/commit/bf61b76fe50f38d1f47f01b00924c386f5088d18) | zydo |
| 2027-01-01 | [fix(proxy): classify rectifier errors like ordinary provider failures…](https://github.com/farion1231/cc-switch/commit/43bde9d3f2d1d21e86dd96d154d21c1fdeac67c0) | zydo |
| 2027-01-01 | [fix(openclaw): keep openclaw.json valid when saving next to comments](https://github.com/farion1231/cc-switch/commit/98a6092e6ad82464e06028a18a19212450313dcc) | farion1231 |
| 2027-01-01 | [docs(manual): note that npm installs the older Grok Build 1.0.x](https://github.com/farion1231/cc-switch/commit/0cd8d06727662416c71ced4059884e0f771dc793) | farion1231 |
| 2027-01-01 | [feat(claude): explain what to do when direct mode returns 401](https://github.com/farion1231/cc-switch/commit/464f9de3c66593dedad518bb825218e2dfe1687b) | farion1231 |
| 2027-01-01 | [fix(claude): drop a card's auto mode and web search models on switch](https://github.com/farion1231/cc-switch/commit/ec46515ceca4276ef8a3e03a598a80be921d9c72) | farion1231 |
| 2027-01-01 | [fix(pricing): restore Gemini Flash list prices after the intro period](https://github.com/farion1231/cc-switch/commit/ff661e6c3a467ffb4705bf6c1f406ddca2c91415) | farion1231 |
| 2027-01-01 | [fix(opencode): recommend gpt-6-luna for the Slim Explorer agent](https://github.com/farion1231/cc-switch/commit/988983702e6e6866f3823ad1d3e05df204cc4795) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
