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
| ⭐ **Stars** | 162.3k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [816](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.57](https://github.com/farion1231/cc-switch/releases/tag/v4.0.57) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 132.6 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.57](https://github.com/farion1231/cc-switch/releases/tag/v4.0.57) — CC Switch v4.0.57
<sub>2026-12-17 · today</sub>

> **CC Switch v4.0.57**
> **Kimi For Coding 套餐用户请注意**：`k3` 和 `k3-256k` 将在北京时间 12 月 18 日 20:00 从套餐下线。这一版的 Codex 预设已换成 K3.1 Pro，但不会改动已经添加的供应商。如果你正在用这两个模型，请自己更换，方法见下面的「供应商与预设」。
> 这一版还修复了 Codex 持续模式（∞）下缓存命中率很低的问题，改进了「应用」页的更新，并支持 DeepSeek Harness 桌面版。模型定价可以改用 modelinfo.dev 作为数据源，额度旁边的消耗快慢标签也可以关闭。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.57-ja.md)**
> ---
> **供应商与预设**
> …

### [v4.0.56](https://github.com/farion1231/cc-switch/releases/tag/v4.0.56) — CC Switch v4.0.56
<sub>2026-12-15 · 2d ago</sub>

> **CC Switch v4.0.56**
> 这一版主要改进了「应用」页。安装 CLI 时可以从各种官方安装方式里选一种；已经装好的每一份都能看到来源、版本和路径，并用原来的安装方式升级或卸载。供应商表单的「保存」按钮不再变灰，点保存会一次标出所有问题。授权中心可以隐藏用不到的服务，并调整顺序。
> Codex 方面修复了四个问题：模型设置了推理强度后 ∞ 持续模式消失、升级 Codex 后新模型的首次请求特别大、DeepSeek 等上游让会话从某一轮起一直报 400，以及重启 Codex 后「旧的模型列表」提示不消失。此外，上游返回的真实错误不再被显示成「格式转换错误」，复制和导出会话时只包含当前视图的内容。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-ja.md)**
> ---
> **应用页**
> …

### [v4.0.55](https://github.com/farion1231/cc-switch/releases/tag/v4.0.55) — CC Switch v4.0.55
<sub>2026-12-14 · 3d ago</sub>

> **CC Switch v4.0.55**
> 这是一个维护版本。首先修复了部分老用户升级后无法启动的问题。Antigravity 开启 Unified Google Session 后，现在可以正常添加和切换账号。在 Codex 里给声明了音频能力的模型附上音频，现在会作为音频发给上游。Codex 自动关闭网页搜索的名单也重新核对了一遍：MiniMax 和智谱 GLM 不再被关掉。
> 此外还修复了几个问题：Windows 和 Linux 开着静默启动时，深链接导入弹窗不出现；托盘不显示 Codex OAuth 卡的额度；Windows 上卸载后的 Claude Desktop 仍留在「已安装」里。设置里快速连改两个开关、OpenCode 粘贴 V1 配置、部分预设模型显示未定价等问题也一并修好。用户手册和 README 也已更新，覆盖全部 19 个应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-ja.md)**
> ---
> **升级与启动**
> …

### [v4.0.54](https://github.com/farion1231/cc-switch/releases/tag/v4.0.54) — CC Switch v4.0.54
<sub>2026-12-13 · 4d ago</sub>

> **CC Switch v4.0.54**
> 这是一个维护版本。Antigravity 用了第三方网关卡又没有官方卡的用户，现在可以切回官方登录；额度查询更快返回，5 分钟内重复查看直接复用结果。Codex 不再因为登录超过 8 天没刷新就判定过期，新的账号模型（如 GPT-6.3 Astra）能正常出现；聚合模式下取不到官方模型列表时，已配置的模型也不会从选择器里消失；从卡片打开终端在 Codex 0.177 上恢复正常。
> 路由方面修复了 DeepSeek 明文思考内容在 Responses 转换中丢失导致的 400、GPT-6.3 Astra 系统提示词命中不了缓存、Claude 请求地址填成完整端点时路径重复导致的 404。另外，会话页默认显示全部应用，同一仓库里的同名技能能区分开，Windows 上不再重复识别 Tern 管理的 OMP，长时间后台运行时会主动回收空闲内存。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-ja.md)**
> ---
> **Antigravity**
> …

### [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — CC Switch v4.0.53
<sub>2026-12-12 · 5d ago</sub>

> **CC Switch v4.0.53**
> 本版本让授权中心里的每个官方账号都有了自己的供应商卡片，多个官方账号在供应商列表里一目了然。路由模式下，现在可以为单个供应商把发往上游的请求改成流式或非流式，用来对付只接受其中一种的上游。MCP 页会提示本机还有哪些 MCP 没纳入管理，可以勾选导入。
> 修复方面：Grok Build 经过格式转换的上游（OpenAI Chat、Anthropic）重新可用，Responses 上游偶尔少字段也不再报错；Codex 不再把你自己起的 `model_provider` 改成 `custom`，以前的会话可以接着用；另外修复了 OpenCode v2 的 MCP 配置、火山引擎 Coding Plan 用量、切到 OpenAI 官方后继续压缩过的会话报错、Windows 上 Scoop 安装的工具升级等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(apps): prefer the primary source for OpenCode npm and Hermes vers…](https://github.com/farion1231/cc-switch/commit/23b86b1d6a3356563d7b19ef60ee845de031a9e1) | funkpopo |
| 2026-12-18 | [feat(usage): show per-request reasoning effort (#8220)](https://github.com/farion1231/cc-switch/commit/ae62da59afb67a12bca0a08f945f7e862d41c3c6) | funkpopo |
| 2026-12-18 | [feat(codex): support Gemini Native (generateContent) upstream protoco…](https://github.com/farion1231/cc-switch/commit/2f4b9abbee61b59ca43a000cca895fddf2fe2b32) | allenxu09 |
| 2026-12-18 | [fix(apps): hedge multi-source version checks and surface Windows curl…](https://github.com/farion1231/cc-switch/commit/4b713236095d02b0fa9c9183bb52c5a0f4b931e1) | funkpopo |
| 2026-12-18 | [fix(codex): keep a dismissed stale-model notice dismissed across app …](https://github.com/farion1231/cc-switch/commit/1ec76c0730293d8ffcc3b3ac5b04a69684204fa7) | zydo |
| 2026-12-18 | [fix(settings): dismiss SQL export quietly on cancellation (#10640)](https://github.com/farion1231/cc-switch/commit/74b260e0e88e4e09dab524da1079ce58f8ed19cf) | zydo |
| 2026-12-18 | [docs(contributing): distinguish local Rust tests from CI nextest runs…](https://github.com/farion1231/cc-switch/commit/217361c763536ae036634457dd6832e64417c081) | zydo |
| 2026-12-18 | [fix(toml): preserve valid TOML strings with adjacent smart quotes (#1…](https://github.com/farion1231/cc-switch/commit/348e90d86f83fe0957625d623e9dd349e540bba8) | xqnode |
| 2026-12-18 | [fix(omp): accept omp's fresh-install empty flow providers header (#10…](https://github.com/farion1231/cc-switch/commit/c852736705d057dd6255016fbcd488268dc8d5a2) | Jackzigen |
| 2026-12-17 | [docs(release): add v4.0.57 release notes](https://github.com/farion1231/cc-switch/commit/3580f33c0860df60035ef643aeb44f96ca0c805b) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
