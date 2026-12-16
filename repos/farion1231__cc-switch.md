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
| ⭐ **Stars** | 161.8k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [781](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 63% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-15 (yesterday) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.56](https://github.com/farion1231/cc-switch/releases/tag/v4.0.56) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 131.7 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.56](https://github.com/farion1231/cc-switch/releases/tag/v4.0.56) — CC Switch v4.0.56
<sub>2026-12-15 · yesterday</sub>

> **CC Switch v4.0.56**
> 这一版主要改进了「应用」页。安装 CLI 时可以从各种官方安装方式里选一种；已经装好的每一份都能看到来源、版本和路径，并用原来的安装方式升级或卸载。供应商表单的「保存」按钮不再变灰，点保存会一次标出所有问题。授权中心可以隐藏用不到的服务，并调整顺序。
> Codex 方面修复了四个问题：模型设置了推理强度后 ∞ 持续模式消失、升级 Codex 后新模型的首次请求特别大、DeepSeek 等上游让会话从某一轮起一直报 400，以及重启 Codex 后「旧的模型列表」提示不消失。此外，上游返回的真实错误不再被显示成「格式转换错误」，复制和导出会话时只包含当前视图的内容。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.56-ja.md)**
> ---
> **应用页**
> …

### [v4.0.55](https://github.com/farion1231/cc-switch/releases/tag/v4.0.55) — CC Switch v4.0.55
<sub>2026-12-14 · 2d ago</sub>

> **CC Switch v4.0.55**
> 这是一个维护版本。首先修复了部分老用户升级后无法启动的问题。Antigravity 开启 Unified Google Session 后，现在可以正常添加和切换账号。在 Codex 里给声明了音频能力的模型附上音频，现在会作为音频发给上游。Codex 自动关闭网页搜索的名单也重新核对了一遍：MiniMax 和智谱 GLM 不再被关掉。
> 此外还修复了几个问题：Windows 和 Linux 开着静默启动时，深链接导入弹窗不出现；托盘不显示 Codex OAuth 卡的额度；Windows 上卸载后的 Claude Desktop 仍留在「已安装」里。设置里快速连改两个开关、OpenCode 粘贴 V1 配置、部分预设模型显示未定价等问题也一并修好。用户手册和 README 也已更新，覆盖全部 19 个应用。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.55-ja.md)**
> ---
> **升级与启动**
> …

### [v4.0.54](https://github.com/farion1231/cc-switch/releases/tag/v4.0.54) — CC Switch v4.0.54
<sub>2026-12-13 · 3d ago</sub>

> **CC Switch v4.0.54**
> 这是一个维护版本。Antigravity 用了第三方网关卡又没有官方卡的用户，现在可以切回官方登录；额度查询更快返回，5 分钟内重复查看直接复用结果。Codex 不再因为登录超过 8 天没刷新就判定过期，新的账号模型（如 GPT-6.3 Astra）能正常出现；聚合模式下取不到官方模型列表时，已配置的模型也不会从选择器里消失；从卡片打开终端在 Codex 0.177 上恢复正常。
> 路由方面修复了 DeepSeek 明文思考内容在 Responses 转换中丢失导致的 400、GPT-6.3 Astra 系统提示词命中不了缓存、Claude 请求地址填成完整端点时路径重复导致的 404。另外，会话页默认显示全部应用，同一仓库里的同名技能能区分开，Windows 上不再重复识别 Tern 管理的 OMP，长时间后台运行时会主动回收空闲内存。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.54-ja.md)**
> ---
> **Antigravity**
> …

### [v4.0.53](https://github.com/farion1231/cc-switch/releases/tag/v4.0.53) — CC Switch v4.0.53
<sub>2026-12-12 · 4d ago</sub>

> **CC Switch v4.0.53**
> 本版本让授权中心里的每个官方账号都有了自己的供应商卡片，多个官方账号在供应商列表里一目了然。路由模式下，现在可以为单个供应商把发往上游的请求改成流式或非流式，用来对付只接受其中一种的上游。MCP 页会提示本机还有哪些 MCP 没纳入管理，可以勾选导入。
> 修复方面：Grok Build 经过格式转换的上游（OpenAI Chat、Anthropic）重新可用，Responses 上游偶尔少字段也不再报错；Codex 不再把你自己起的 `model_provider` 改成 `custom`，以前的会话可以接着用；另外修复了 OpenCode v2 的 MCP 配置、火山引擎 Coding Plan 用量、切到 OpenAI 官方后继续压缩过的会话报错、Windows 上 Scoop 安装的工具升级等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.53-ja.md)**
> ---
> **新增**
> …

### [v4.0.52](https://github.com/farion1231/cc-switch/releases/tag/v4.0.52) — CC Switch v4.0.52
<sub>2026-12-10 · 6d ago</sub>

> **CC Switch v4.0.52**
> 本版本支持了 WorkBuddy 的国际版 WorkBuddy AI，和国内版合并成同一个应用，在「应用」页选择版本。额度条上新增时间进度线，一眼就能看出额度用得快还是慢；Codex 聚合模式可以让第三方主模型把子任务交给官方模型。
> 修复方面：删除聚合里的 Antigravity 供应商不会再让 CC Switch 卡死；WorkBuddy 5.13 可以正常切换账号；Windows 上 Antigravity 能加载同步过去的技能；另外修复了 Claude 模型显示未定价、Codex 改了模型后提示不支持图片、GitHub Copilot 的 MAI Code 模型无法使用等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.52-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [test(apps): make the install command tests independent of machine speed](https://github.com/farion1231/cc-switch/commit/b19e77be57ea66fde41bfd6b03aac584118f56b1) | farion1231 |
| 2026-12-15 | [docs(release): add v4.0.56 release notes](https://github.com/farion1231/cc-switch/commit/9b6e62e8c4303783a14e6961db6cb5cda53471d7) | farion1231 |
| 2026-12-15 | [chore(release): v4.0.56](https://github.com/farion1231/cc-switch/commit/2123c43880b71b56872151e705c6ab5d3d87173f) | farion1231 |
| 2026-12-15 | [fix(codex): refresh the model catalog after Codex is upgraded](https://github.com/farion1231/cc-switch/commit/bc3d5340ef7467f6c177f40980f3d71a5425d165) | farion1231 |
| 2026-12-15 | [fix(codex): re-check the restart notice when the window regains focus](https://github.com/farion1231/cc-switch/commit/05d978b50a7b8e5d6a84ebc87cdf7ee8c744b066) | farion1231 |
| 2026-12-15 | [fix(proxy): keep Codex tool results next to their calls when a user m…](https://github.com/farion1231/cc-switch/commit/26ade86e8457c54805e0c43070850457fe063dd7) | farion1231 |
| 2026-12-15 | [test(qoder): reduce provider form query overhead (#10609)](https://github.com/farion1231/cc-switch/commit/788c88aff4f7810a921001cce5f6b11f2f2d4876) | iSanae233 |
| 2026-12-15 | [chore(tsconfig): drop baseUrl so the config survives TypeScript 7 (#7…](https://github.com/farion1231/cc-switch/commit/2cc9b262f98d048299ae67b8ea072b61e9b137a1) | ntdatt812 |
| 2026-12-15 | [fix(pi): configure LongCat binary thinking (#7201)](https://github.com/farion1231/cc-switch/commit/20edb1bc8fd991be96c2bd81524317408624ddc1) | ffyuuu |
| 2026-12-15 | [docs(deeplink): explain required provider fields (#8133)](https://github.com/farion1231/cc-switch/commit/d5330db33ab4d736c1245995664ed8eb10f22d91) | zydo |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
