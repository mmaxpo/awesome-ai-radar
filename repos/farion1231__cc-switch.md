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
| ⭐ **Stars** | 164.2k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [800](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 138.1 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — CC Switch v4.0.62
<sub>2026-12-25 · today</sub>

> **CC Switch v4.0.62**
> 修复了 Codex 会话的两个问题：开着 Codex 时迁移会话历史，之后的对话会丢；聚合里的旧模型用不了时，整个会话卡死。
> 保存正在使用的 Codex 供应商时，也不会再清掉你在 Codex 里选的设置。用量页的输出速度更接近实际，Ultrafast 请求有了单独的标识和价格。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-ja.md)**
> ---
> **Codex**
> …

### [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — CC Switch v4.0.61
<sub>2026-12-23 · 2d ago</sub>

> **CC Switch v4.0.61**
> Claude Code 的聚合模式可以给 Haiku、Sonnet、Opus、Fable 四个档位分别选模型，后台任务和子代理不用再跟着用最贵的那个。
> 修复了 Codex 经路由使用部分供应商时没有终端和改文件工具，以及 Claude Code 接 DeepSeek 时忘记之前的思考、越跑越慢。Antigravity 切换账号也更可靠了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-ja.md)**
> ---
> **聚合模式**
> …

### [v4.0.60](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60) — CC Switch v4.0.60
<sub>2026-12-21 · 4d ago</sub>

> **CC Switch v4.0.60**
> 切换供应商后，Codex、Claude Desktop 和 Antigravity 的桌面版可以直接在提示里一键重启。会话页能看到新版 OpenClaw 的会话了。
> 修复了 Codex 接部分第三方供应商时压缩上下文一直失败、会话无法继续。Codex 的长会话经路由发给 ChatGPT 时，上传的数据也少了很多。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-ja.md)**
> ---
> **桌面版一键重启**
> …

### [v4.0.59](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59) — CC Switch v4.0.59
<sub>2026-12-19 · 6d ago</sub>

> **CC Switch v4.0.59**
> DeepSeek 的费用现在按高峰、空闲时段分开计算。内置预设换上了 GLM-5.4、Step 5、Qwen4 Max 和 GPT-6.3 Astra，Claude Code 里几家 1M 上下文的模型也不再被当成 200K。
> 修复了 Codex 经部分中转压缩上下文时一直失败，以及 Fedora 45 上无法在应用内更新。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-ja.md)**
> **升级前请看**
> - **用阶跃星辰 Step Plan 的**：`step-5-preview` 已于 12 月 18 日从 Step Plan 下线，继续用会报错。已经添加的供应商不会自动更新，请编辑供应商，把模型改成 `step-5`。用国内站「StepFun」预设添加的 Claude Code 和 Claude Desktop 供应商，默认就是这个旧模型。
> …

### [v4.0.58](https://github.com/farion1231/cc-switch/releases/tag/v4.0.58) — CC Switch v4.0.58
<sub>2026-12-18 · 7d ago</sub>

> **CC Switch v4.0.58**
> 这一版的 Codex 和 Grok Build 可以直接接入 Gemini 原生接口。请求日志可以看到每次请求的思考强度，Codex 用了 Fast 模式或按长上下文计价时也会标出来。
> 修复了几个用起来很明显的问题：GitHub Copilot 供应商下 Claude Code 用 `/model` 换不了模型；新版 Antigravity 读不了 CC Switch 同步的 Skills；「应用」页在部分网络下检查新版本很慢，还会漏报。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-ja.md)**
> ---
> **Codex 与 Grok Build**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(codebuddy): clear stale site caches when switching accounts (#10654)](https://github.com/farion1231/cc-switch/commit/72f99b7423a17719f4858f45b7c9fa30c69e5542) | funkpopo |
| 2026-12-26 | [fix(windows): escape RedirectionGuard after in-app updates so CLIs ar…](https://github.com/farion1231/cc-switch/commit/e8049ce95e3f1914b379d4e35cbae56c08d0f77a) | funkpopo |
| 2026-12-26 | [fix(proxy): drop converted reasoning ids before native Responses upst…](https://github.com/farion1231/cc-switch/commit/d464740213dccc2fde9f3af7dd6f35b596862ab4) | wisokywilma552001-web |
| 2026-12-26 | [feat(agy): discover Orca session slots on Linux and configured WSL ho…](https://github.com/farion1231/cc-switch/commit/1fe1d88c2394f6ca2d0415c9d309027d56b86791) | MysticEEEE |
| 2026-12-26 | [fix(codex): parse value-taking global server flags (#10588)](https://github.com/farion1231/cc-switch/commit/bb5fa9b5937e6144133efdc15e1218a2d195179b) | azharpratama |
| 2026-12-26 | [fix(codex): honor mid-session effort changes in converted requests an…](https://github.com/farion1231/cc-switch/commit/866a655f7c891cd681ad63425f62327c8ae9e40c) | farion1231 |
| 2026-12-26 | [fix(settings): keep the current provider when saving settings (#10761)](https://github.com/farion1231/cc-switch/commit/89b4612a53fc0e82d77e1d187043cf19436460dc) | mikessslx |
| 2026-12-26 | [fix(agy): recover interrupted switches before saving and roll back fa…](https://github.com/farion1231/cc-switch/commit/7b9dc3c5ffa9441805adc2da184802d453de3d1c) | mikessslx |
| 2026-12-26 | [fix(codex): sync last configuration_update effort into top-level reas…](https://github.com/farion1231/cc-switch/commit/faaabf99e86a759fe7f3552dfa4e1d5ffd331590) | Jackzigen |
| 2026-12-26 | [fix(codex): report edits to generated official routing fields (#10953)](https://github.com/farion1231/cc-switch/commit/35d57ce75e2f72631cc24ae99ef07707707de7a5) | antFaiz5z |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
