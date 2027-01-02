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
| ⭐ **Stars** | 165.8k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [808](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.67](https://github.com/farion1231/cc-switch/releases/tag/v4.0.67) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 148.4 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.67](https://github.com/farion1231/cc-switch/releases/tag/v4.0.67) — CC Switch v4.0.67
<sub>2026-12-31 · yesterday</sub>

> **CC Switch v4.0.67**
> 年底了，CC Switch 可以为你生成一份年度报告，回顾这一年用 AI 编程的情况，还能存成海报分享。供应商也可以单独设置代理了，需要代理的走代理，其他的不受影响。
> Qoder CLI 的缓存命中率只显示一半、费用偏高，Codex 压缩时切换模型后用量记错模型，以及 Skill 导入失败后留下不完整的文件，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.67-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.67-ja.md)**
> ---
> **年度报告**
> …

### [v4.0.66](https://github.com/farion1231/cc-switch/releases/tag/v4.0.66) — CC Switch v4.0.66
<sub>2026-12-30 · 2d ago</sub>

> **CC Switch v4.0.66**
> Windows 上现在可以从会话管理里一键恢复会话；隐私过滤可以添加自己的关键词和正则规则；请求显示「未定价」时，点一下就能补上价格。界面新增巴西葡萄牙语。
> Claude Code 经路由使用时，上游中途报错被当成正常回答、数据库损坏后 CC Switch 打不开、OpenCode 的历史用量越算越多，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.66-ja.md)**
> **升级前请看**
> 这一条只和已经添加了 **Kimi For Coding** 的用户有关。Kimi 正在下线旧模型，而更新不会改动已经保存的供应商，请自己改一次：
> …

### [v4.0.65](https://github.com/farion1231/cc-switch/releases/tag/v4.0.65) — CC Switch v4.0.65
<sub>2026-12-29 · 4d ago</sub>

> **CC Switch v4.0.65**
> Grok Build Desktop（原来的 Cursor）现在可以和 Grok Build CLI 一起管理：切换登录账号、同步第三方 API Key、MCP 和插件，也能统计它的用量。
> 用量数据可以导出成 Excel 或 CSV。添加 Claude 账号时没走系统代理、Codex 走路由后生图工具消失、llama.cpp 上的 Qwen 模型在 Claude Code 里报错，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.65-ja.md)**
> **升级前请看**
> 以下两条只和装了 Grok Build Desktop 的用户有关：
> …

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · 5d ago</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · 6d ago</sub>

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
| 2027-01-02 | [feat(usage): break down the trend chart and heatmap by model or app (…](https://github.com/farion1231/cc-switch/commit/85a075ac328e1a372c17609af4b544dcf68588ae) | BeamusWayne |
| 2027-01-02 | [feat(pi): show channels signed in with /login as read-only cards (#9654)](https://github.com/farion1231/cc-switch/commit/78142fac49ee4e656e5de7304742da5eaba0326f) | Caho1 |
| 2027-01-02 | [fix(proxy): report web search as unavailable on Gemini Native provide…](https://github.com/farion1231/cc-switch/commit/da19bdb01cb475fcdaf84b9d8343f077a716838d) | guishiw |
| 2027-01-02 | [fix(linux): keep the AppImage from freezing on Chinese systems when a…](https://github.com/farion1231/cc-switch/commit/07a79a04f47c980ab830472933e8ad76aec09364) | AquanSpring |
| 2027-01-02 | [fix(proxy): keep parallel tool calls apart in Claude Code Chat routing](https://github.com/farion1231/cc-switch/commit/167e58280c30c5f542347b609dc5a0d574454986) | farion1231 |
| 2027-01-02 | [fix(proxy): isolate parallel Codex tool calls with reused indices (#6…](https://github.com/farion1231/cc-switch/commit/29f77b9f9ccd2215c9437e64f248385049f33f46) | DTSFO |
| 2027-01-01 | [feat(codex): let Codex update the model list in direct mode (#10514)](https://github.com/farion1231/cc-switch/commit/4ab6bcb3f751a6f6facaa2a442e71d9df6f95557) | BingZi-233 |
| 2027-01-01 | [feat(prompts): add shared prompts for several apps (#11001)](https://github.com/farion1231/cc-switch/commit/39f3bfb8e02b01743d81e7cb5b89b06402c7ba68) | mahelbir |
| 2027-01-01 | [fix(usage): use ten-thousand units for Chinese, Japanese and Korean t…](https://github.com/farion1231/cc-switch/commit/d76c111e6f5616f6da9113eba0c3e25e4dcae734) | Dante-dan |
| 2027-01-01 | [fix(config): explain Windows config directory links that cannot be fo…](https://github.com/farion1231/cc-switch/commit/43674eb74811c2b86056a8286466eb015ad748c6) | xyzxiaoma |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
