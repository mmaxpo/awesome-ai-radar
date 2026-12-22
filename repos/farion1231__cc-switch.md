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
| ⭐ **Stars** | 163.2k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [820](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.60](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 135.7 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.60](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60) — CC Switch v4.0.60
<sub>2026-12-21 · today</sub>

> **CC Switch v4.0.60**
> 切换供应商后，Codex、Claude Desktop 和 Antigravity 的桌面版可以直接在提示里一键重启。会话页能看到新版 OpenClaw 的会话了。
> 修复了 Codex 接部分第三方供应商时压缩上下文一直失败、会话无法继续。Codex 的长会话经路由发给 ChatGPT 时，上传的数据也少了很多。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-ja.md)**
> ---
> **桌面版一键重启**
> …

### [v4.0.59](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59) — CC Switch v4.0.59
<sub>2026-12-19 · 2d ago</sub>

> **CC Switch v4.0.59**
> DeepSeek 的费用现在按高峰、空闲时段分开计算。内置预设换上了 GLM-5.4、Step 5、Qwen4 Max 和 GPT-6.3 Astra，Claude Code 里几家 1M 上下文的模型也不再被当成 200K。
> 修复了 Codex 经部分中转压缩上下文时一直失败，以及 Fedora 45 上无法在应用内更新。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-ja.md)**
> **升级前请看**
> - **用阶跃星辰 Step Plan 的**：`step-5-preview` 已于 12 月 18 日从 Step Plan 下线，继续用会报错。已经添加的供应商不会自动更新，请编辑供应商，把模型改成 `step-5`。用国内站「StepFun」预设添加的 Claude Code 和 Claude Desktop 供应商，默认就是这个旧模型。
> …

### [v4.0.58](https://github.com/farion1231/cc-switch/releases/tag/v4.0.58) — CC Switch v4.0.58
<sub>2026-12-18 · 3d ago</sub>

> **CC Switch v4.0.58**
> 这一版的 Codex 和 Grok Build 可以直接接入 Gemini 原生接口。请求日志可以看到每次请求的思考强度，Codex 用了 Fast 模式或按长上下文计价时也会标出来。
> 修复了几个用起来很明显的问题：GitHub Copilot 供应商下 Claude Code 用 `/model` 换不了模型；新版 Antigravity 读不了 CC Switch 同步的 Skills；「应用」页在部分网络下检查新版本很慢，还会漏报。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-ja.md)**
> ---
> **Codex 与 Grok Build**
> …

### [v4.0.57](https://github.com/farion1231/cc-switch/releases/tag/v4.0.57) — CC Switch v4.0.57
<sub>2026-12-17 · 4d ago</sub>

> **CC Switch v4.0.57**
> **Kimi For Coding 套餐用户请注意**：`k3` 和 `k3-256k` 将在北京时间 12 月 18 日 20:00 从套餐下线。这一版的 Codex 预设已换成 K3.1 Pro，但不会改动已经添加的供应商。如果你正在用这两个模型，请自己更换，方法见下面的「供应商与预设」。
> 这一版还修复了 Codex 持续模式（∞）下缓存命中率很低的问题，改进了「应用」页的更新，并支持 DeepSeek Harness 桌面版。模型定价可以改用 modelinfo.dev 作为数据源，额度旁边的消耗快慢标签也可以关闭。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-ja.md)**
> ---
> **供应商与预设**
> …

### [v4.0.56](https://github.com/farion1231/cc-switch/releases/tag/v4.0.56) — CC Switch v4.0.56
<sub>2026-12-15 · 6d ago</sub>

> **CC Switch v4.0.56**
> 这一版主要改进了「应用」页。安装 CLI 时可以从各种官方安装方式里选一种；已经装好的每一份都能看到来源、版本和路径，并用原来的安装方式升级或卸载。供应商表单的「保存」按钮不再变灰，点保存会一次标出所有问题。授权中心可以隐藏用不到的服务，并调整顺序。
> Codex 方面修复了四个问题：模型设置了推理强度后 ∞ 持续模式消失、升级 Codex 后新模型的首次请求特别大、DeepSeek 等上游让会话从某一轮起一直报 400，以及重启 Codex 后「旧的模型列表」提示不消失。此外，上游返回的真实错误不再被显示成「格式转换错误」，复制和导出会话时只包含当前视图的内容。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-ja.md)**
> ---
> **应用页**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [fix(proxy): unify SOCKS5 remote DNS handling for global and test clie…](https://github.com/farion1231/cc-switch/commit/6c5f88a71fb40d75b182bdf40ffb3f719352b965) | lkidc |
| 2026-12-22 | [fix(agy): sync official card, clear gateway, and block proxy modes on…](https://github.com/farion1231/cc-switch/commit/dbc626dd2f73f168a06fe8639e5a18cfa5c318ba) | jimpablo |
| 2026-12-22 | [fix(agy): keep the in-use official card in sync with the signed-in ac…](https://github.com/farion1231/cc-switch/commit/bada5729556f14da78a1c2223058a76f97ebe3f0) | funkpopo |
| 2026-12-21 | [docs(release): add v4.0.60 release notes](https://github.com/farion1231/cc-switch/commit/4e9fb3075fa6bd495bbe9da040d85c5f4272f38b) | farion1231 |
| 2026-12-21 | [chore(release): v4.0.60](https://github.com/farion1231/cc-switch/commit/699864b8818032f2e225264da7e39f07f88053e0) | farion1231 |
| 2026-12-21 | [chore(presets): move APIKEY.FUN to its new API endpoints](https://github.com/farion1231/cc-switch/commit/4100eb334d5a7e219934c87b01a1f1a5437689e6) | farion1231 |
| 2026-12-21 | [fix(sessions): allow blob images in the packaged app CSP](https://github.com/farion1231/cc-switch/commit/96105c6c980844ce2e2e685f4bb320fb86a531ae) | farion1231 |
| 2026-12-21 | [fix(apps): show how many collapsed installs can be updated](https://github.com/farion1231/cc-switch/commit/abbe89552b1d9530b17da5ae135626a44773f95e) | farion1231 |
| 2026-12-21 | [fix(ui): align the upgrade confirmation dialog with the design system](https://github.com/farion1231/cc-switch/commit/45c2265a1104f9808f34a019e62991fa938e488b) | farion1231 |
| 2026-12-21 | [docs: refresh outdated comments, docs and interface text (#10878)](https://github.com/farion1231/cc-switch/commit/1acd9133d334e3b2d35d3c6267bbc14621712844) | funkpopo |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
