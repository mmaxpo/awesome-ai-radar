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
| ⭐ **Stars** | 162.9k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [809](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.59](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 135.4 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.59](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59) — CC Switch v4.0.59
<sub>2026-12-19 · yesterday</sub>

> **CC Switch v4.0.59**
> DeepSeek 的费用现在按高峰、空闲时段分开计算。内置预设换上了 GLM-5.4、Step 5、Qwen4 Max 和 GPT-6.3 Astra，Claude Code 里几家 1M 上下文的模型也不再被当成 200K。
> 修复了 Codex 经部分中转压缩上下文时一直失败，以及 Fedora 45 上无法在应用内更新。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.59-ja.md)**
> **升级前请看**
> - **用阶跃星辰 Step Plan 的**：`step-5-preview` 已于 12 月 18 日从 Step Plan 下线，继续用会报错。已经添加的供应商不会自动更新，请编辑供应商，把模型改成 `step-5`。用国内站「StepFun」预设添加的 Claude Code 和 Claude Desktop 供应商，默认就是这个旧模型。
> …

### [v4.0.58](https://github.com/farion1231/cc-switch/releases/tag/v4.0.58) — CC Switch v4.0.58
<sub>2026-12-18 · 2d ago</sub>

> **CC Switch v4.0.58**
> 这一版的 Codex 和 Grok Build 可以直接接入 Gemini 原生接口。请求日志可以看到每次请求的思考强度，Codex 用了 Fast 模式或按长上下文计价时也会标出来。
> 修复了几个用起来很明显的问题：GitHub Copilot 供应商下 Claude Code 用 `/model` 换不了模型；新版 Antigravity 读不了 CC Switch 同步的 Skills；「应用」页在部分网络下检查新版本很慢，还会漏报。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.58-ja.md)**
> ---
> **Codex 与 Grok Build**
> …

### [v4.0.57](https://github.com/farion1231/cc-switch/releases/tag/v4.0.57) — CC Switch v4.0.57
<sub>2026-12-17 · 3d ago</sub>

> **CC Switch v4.0.57**
> **Kimi For Coding 套餐用户请注意**：`k3` 和 `k3-256k` 将在北京时间 12 月 18 日 20:00 从套餐下线。这一版的 Codex 预设已换成 K3.1 Pro，但不会改动已经添加的供应商。如果你正在用这两个模型，请自己更换，方法见下面的「供应商与预设」。
> 这一版还修复了 Codex 持续模式（∞）下缓存命中率很低的问题，改进了「应用」页的更新，并支持 DeepSeek Harness 桌面版。模型定价可以改用 modelinfo.dev 作为数据源，额度旁边的消耗快慢标签也可以关闭。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-ja.md)**
> ---
> **供应商与预设**
> …

### [v4.0.56](https://github.com/farion1231/cc-switch/releases/tag/v4.0.56) — CC Switch v4.0.56
<sub>2026-12-15 · 5d ago</sub>

> **CC Switch v4.0.56**
> 这一版主要改进了「应用」页。安装 CLI 时可以从各种官方安装方式里选一种；已经装好的每一份都能看到来源、版本和路径，并用原来的安装方式升级或卸载。供应商表单的「保存」按钮不再变灰，点保存会一次标出所有问题。授权中心可以隐藏用不到的服务，并调整顺序。
> Codex 方面修复了四个问题：模型设置了推理强度后 ∞ 持续模式消失、升级 Codex 后新模型的首次请求特别大、DeepSeek 等上游让会话从某一轮起一直报 400，以及重启 Codex 后「旧的模型列表」提示不消失。此外，上游返回的真实错误不再被显示成「格式转换错误」，复制和导出会话时只包含当前视图的内容。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-ja.md)**
> ---
> **应用页**
> …

### [v4.0.55](https://github.com/farion1231/cc-switch/releases/tag/v4.0.55) — CC Switch v4.0.55
<sub>2026-12-14 · 6d ago</sub>

> **CC Switch v4.0.55**
> 这是一个维护版本。首先修复了部分老用户升级后无法启动的问题。Antigravity 开启 Unified Google Session 后，现在可以正常添加和切换账号。在 Codex 里给声明了音频能力的模型附上音频，现在会作为音频发给上游。Codex 自动关闭网页搜索的名单也重新核对了一遍：MiniMax 和智谱 GLM 不再被关掉。
> 此外还修复了几个问题：Windows 和 Linux 开着静默启动时，深链接导入弹窗不出现；托盘不显示 Codex OAuth 卡的额度；Windows 上卸载后的 Claude Desktop 仍留在「已安装」里。设置里快速连改两个开关、OpenCode 粘贴 V1 配置、部分预设模型显示未定价等问题也一并修好。用户手册和 README 也已更新，覆盖全部 19 个应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-ja.md)**
> ---
> **升级与启动**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(openclaw): read live sessions from the per-agent SQLite store (#1…](https://github.com/farion1231/cc-switch/commit/411687cdb2cf0fac17e9c4f87b6d44414a3b55d1) | Jackzigen |
| 2026-12-21 | [fix(agy): ignore stale model lookups and validate gateway address and…](https://github.com/farion1231/cc-switch/commit/55d00f76c74e849997aa85ec1791c18d1594f86d) | mikessslx |
| 2026-12-21 | [docs(agy): explain per-card permissions when opening a terminal from …](https://github.com/farion1231/cc-switch/commit/25fba4ff8d3982fe989b14c383877f1c546fe180) | mikessslx |
| 2026-12-21 | [feat(desktop): offer one-click restart for Codex, Claude Desktop and …](https://github.com/farion1231/cc-switch/commit/d510f76523f9d5f6494cc65e1c4502a120d037bc) | funkpopo |
| 2026-12-20 | [fix(codex): leave instruction examples alone when editing context limits](https://github.com/farion1231/cc-switch/commit/7f64fc268a7396f9aa012f4437d171b37801a9f2) | farion1231 |
| 2026-12-20 | [fix(proxy): drop tool_choice from Codex requests without tools](https://github.com/farion1231/cc-switch/commit/56ac21cf1af3579e7a6514654b595278bd7f44c3) | farion1231 |
| 2026-12-20 | [chore(github): list all supported apps in the issue templates (#10862)](https://github.com/farion1231/cc-switch/commit/e3685f65545bfe3d66c34fa2313e3a28d34bf0b1) | iSanae233 |
| 2026-12-20 | [fix(mcp): convert toolCallTimeoutMs to Codex's native timeout in seco…](https://github.com/farion1231/cc-switch/commit/e752202c93dea884c9250ed94e71c209ebb10a61) | btsd321 |
| 2026-12-20 | [fix(codex): read top-level integers written with TOML digit separator…](https://github.com/farion1231/cc-switch/commit/d2d5744a7ab344abadd2d9992946f020085fa5e4) | kstanghere |
| 2026-12-20 | [chore(presets): replace the retired Gemini 4 Argon](https://github.com/farion1231/cc-switch/commit/a7ef6eedb0a278c91e025da6a3ffd4d2b2d8a8dc) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
