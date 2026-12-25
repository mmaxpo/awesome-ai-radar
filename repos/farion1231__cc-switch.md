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
| ⭐ **Stars** | 164.0k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [835](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 137.5 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — CC Switch v4.0.61
<sub>2026-12-23 · yesterday</sub>

> **CC Switch v4.0.61**
> Claude Code 的聚合模式可以给 Haiku、Sonnet、Opus、Fable 四个档位分别选模型，后台任务和子代理不用再跟着用最贵的那个。
> 修复了 Codex 经路由使用部分供应商时没有终端和改文件工具，以及 Claude Code 接 DeepSeek 时忘记之前的思考、越跑越慢。Antigravity 切换账号也更可靠了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-ja.md)**
> ---
> **聚合模式**
> …

### [v4.0.60](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60) — CC Switch v4.0.60
<sub>2026-12-21 · 3d ago</sub>

> **CC Switch v4.0.60**
> 切换供应商后，Codex、Claude Desktop 和 Antigravity 的桌面版可以直接在提示里一键重启。会话页能看到新版 OpenClaw 的会话了。
> 修复了 Codex 接部分第三方供应商时压缩上下文一直失败、会话无法继续。Codex 的长会话经路由发给 ChatGPT 时，上传的数据也少了很多。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-ja.md)**
> ---
> **桌面版一键重启**
> …

### [v4.0.59](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59) — CC Switch v4.0.59
<sub>2026-12-19 · 5d ago</sub>

> **CC Switch v4.0.59**
> DeepSeek 的费用现在按高峰、空闲时段分开计算。内置预设换上了 GLM-5.4、Step 5、Qwen4 Max 和 GPT-6.3 Astra，Claude Code 里几家 1M 上下文的模型也不再被当成 200K。
> 修复了 Codex 经部分中转压缩上下文时一直失败，以及 Fedora 45 上无法在应用内更新。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-ja.md)**
> **升级前请看**
> - **用阶跃星辰 Step Plan 的**：`step-5-preview` 已于 12 月 18 日从 Step Plan 下线，继续用会报错。已经添加的供应商不会自动更新，请编辑供应商，把模型改成 `step-5`。用国内站「StepFun」预设添加的 Claude Code 和 Claude Desktop 供应商，默认就是这个旧模型。
> …

### [v4.0.58](https://github.com/farion1231/cc-switch/releases/tag/v4.0.58) — CC Switch v4.0.58
<sub>2026-12-18 · 6d ago</sub>

> **CC Switch v4.0.58**
> 这一版的 Codex 和 Grok Build 可以直接接入 Gemini 原生接口。请求日志可以看到每次请求的思考强度，Codex 用了 Fast 模式或按长上下文计价时也会标出来。
> 修复了几个用起来很明显的问题：GitHub Copilot 供应商下 Claude Code 用 `/model` 换不了模型；新版 Antigravity 读不了 CC Switch 同步的 Skills；「应用」页在部分网络下检查新版本很慢，还会漏报。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-ja.md)**
> ---
> **Codex 与 Grok Build**
> …

### [v4.0.57](https://github.com/farion1231/cc-switch/releases/tag/v4.0.57) — CC Switch v4.0.57
<sub>2026-12-17 · 7d ago</sub>

> **CC Switch v4.0.57**
> **Kimi For Coding 套餐用户请注意**：`k3` 和 `k3-256k` 将在北京时间 12 月 18 日 20:00 从套餐下线。这一版的 Codex 预设已换成 K3.1 Pro，但不会改动已经添加的供应商。如果你正在用这两个模型，请自己更换，方法见下面的「供应商与预设」。
> 这一版还修复了 Codex 持续模式（∞）下缓存命中率很低的问题，改进了「应用」页的更新，并支持 DeepSeek Harness 桌面版。模型定价可以改用 modelinfo.dev 作为数据源，额度旁边的消耗快慢标签也可以关闭。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-ja.md)**
> ---
> **供应商与预设**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(usage): import time to first token from Oh My Pi sessions (#10989)](https://github.com/farion1231/cc-switch/commit/22b5befb94173f54a9e4c50a80aed29a2e1f5006) | RozenScarlet |
| 2026-12-25 | [fix(codex): enable on-demand tool search for Gemini Native and guard …](https://github.com/farion1231/cc-switch/commit/19359f4c8133e8d214e63e37cbc634eeb8f48f50) | zujianzhao4-coder |
| 2026-12-25 | [fix(codex): preserve the official mirror WebSocket preference (#8459)](https://github.com/farion1231/cc-switch/commit/ec229fe02b50a10443cd57625005ae00af985cc5) | Ming-Sir-69 |
| 2026-12-24 | [fix(agy): retain Gemini stream errors and reconcile missing usage (#1…](https://github.com/farion1231/cc-switch/commit/b87db925abab8dfcff6e5cb7df31d9a3523f9be8) | joeylu0805 |
| 2026-12-24 | [fix(presets): switch OpenCode presets to the new endpoints (#10583)](https://github.com/farion1231/cc-switch/commit/5e9758126352ea714d99920d81bdceb8ab589255) | adamzhang1987 |
| 2026-12-23 | [docs(release): add v4.0.61 release notes](https://github.com/farion1231/cc-switch/commit/2773c2fee01245384f3eafdd8cf0339f2baf7248) | farion1231 |
| 2026-12-23 | [chore(release): v4.0.61](https://github.com/farion1231/cc-switch/commit/f77a1f2ca02397031a051c064a26cc074015dfad) | farion1231 |
| 2026-12-23 | [fix(usage): keep importing after the system clock was set ahead](https://github.com/farion1231/cc-switch/commit/029a67b85f106cc2018134ff12235125e8a1e50f) | farion1231 |
| 2026-12-23 | [fix(macos): give the tray panel keyboard focus on a second display](https://github.com/farion1231/cc-switch/commit/43276c48a1d9ea91402be06d5bbcadb89e9ebeaa) | farion1231 |
| 2026-12-23 | [fix(proxy): keep Codex custom tools declared inside a namespace](https://github.com/farion1231/cc-switch/commit/a2ab4f4318b249cc7d41b15788485d23b41cd8c0) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
