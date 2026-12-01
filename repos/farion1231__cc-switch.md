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
| ⭐ **Stars** | 158.5k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [793](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.46](https://github.com/farion1231/cc-switch/releases/tag/v4.0.46) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.2 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.46](https://github.com/farion1231/cc-switch/releases/tag/v4.0.46) — CC Switch v4.0.46
<sub>2026-12-01 · today</sub>

> **CC Switch v4.0.46**
> 本版本为 Antigravity 增加了路由、故障转移和聚合模式：和 Claude Code、Codex 一样，可以经本地路由转发、记录用量，一家出错时自动换下一家，也可以把多家供应商的模型放进 agy 的同一个模型列表。Antigravity 的路由和聚合模式暂时还不支持和 OpenAI Responses、Anthropic Messages 格式之间的转换，后续会做。Antigravity 的模型可以填显示名、上下文窗口、输出上限和思考等级，路由时在 agy 的模型菜单里直接切换思考强度。设置里的全局代理现在覆盖 CC Switch 启动的所有程序：打开终端、安装升级工具、MCP 连通性检查和登录终端都会走它。
> 修复包括：Claude Code 经 OpenAI 兼容中转用 Gemini 模型时缓存命中率归零，模型映射后 Claude Code 丢掉思考块，Codex 显式模型列表提前压缩上下文，Windows 后台查 Antigravity 额度弹出终端，Antigravity 官方卡默认不显示额度，Claude Code 带长附件的请求丢失耗时和首字时间，WorkBuddy 获取模型列表丢掉图片模型，以及 Antigravity 添加账号时的多处问题。
> > ⚠️ Antigravity 的直连模式暂不支持第三方模型的思考等级：直连时 agy 不会给网关模型发思考强度，选的档位不生效。要用第三方平台提供的模型（比如中转的 Gemini 模型）调思考等级，请打开路由或聚合模式。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-ja.md)**
> ---
> …

### [v4.0.45](https://github.com/farion1231/cc-switch/releases/tag/v4.0.45) — CC Switch v4.0.45
<sub>2026-11-29 · 2d ago</sub>

> **CC Switch v4.0.45**
> 本版本把 Antigravity 的第三方供应商改成和 Claude Code 一样切换即生效：切换时把这张卡写进 `~/.gemini/config/config.json` 的 Enterprise Gateway，新开的 agy 和重启后的 Antigravity 桌面版都会用它，不用再从卡片打开终端。托盘也可以直接切换 Antigravity 的供应商卡片。Antigravity 桌面版的登录会随切号同步。Claude Desktop 的模型映射卡新增「完整 URL」开关，Skills 发现页不再重复下载没有变化的仓库。
> 修复包括：Windows 用户名带空格和括号时「应用」页装不上工具，Codex 用 Fable 5.2 时工具续轮被拦下，agy 查额度不走全局代理、找不到桌面安装器装的 `agy.exe`，AppImage 在较新的 Wayland 系统上启动即崩，Windows 上 Skills「只用软链接」用不了，托盘不显示 GitHub Copilot 额度，Kimi For Coding Global 查不到额度，Codex 聚合模式下独立联网搜索发错供应商，流式工具调用的名字为空，Pi 大会话不再导入用量，Hermes、OpenCode 的远程 MCP 被存成 SSE，MCP 空参数被丢掉，更多表单里的输入法问题，以及读屏软件把英文界面当中文朗读。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-ja.md)**
> ---
> **变更**
> …

### [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — CC Switch v4.0.44
<sub>2026-11-27 · 4d ago</sub>

> **CC Switch v4.0.44**
> 本版本新增对 ZCode（智谱的编程客户端）的支持：可以管理它的供应商和模型上限、MCP、Skills、提示词，查看会话并导入用量。Antigravity 账号改为全部交给 agy 自己处理：添加账号会打开终端，在 agy 里登录；额度用 agy 的 `/usage` 查，CC Switch 不再替 agy 登录、续期或查询。Claude Desktop 新增 Command Code 预设。
> 修复包括：Codex 经 Chat Completions 中转调用 Gemini 时工具调用被拒，账号文件读不出时已保存的账号被覆盖，清理第三方 Key 残留时丢了暂存的 ChatGPT 登录，删除冲突的环境变量会删掉所有同名的行，获取模型列表混进图片、视频等非对话模型，skills.sh 装不上只放在 `.claude/skills` 下的技能，托盘面板过早出现滚动条，只显示 Grok Build 时授权中心没有 xAI 卡，本地路由转换流式响应时单个事件不限大小，以及几处报错和提示文字。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-ja.md)**
> ---
> **新增**
> …

### [v4.0.43](https://github.com/farion1231/cc-switch/releases/tag/v4.0.43) — CC Switch v4.0.43
<sub>2026-11-26 · 5d ago</sub>

> **CC Switch v4.0.43**
> 本版本为授权中心增加了「自动查询额度」开关：关掉后，官方账号的额度只在你点刷新时才查，适合经代理上网、不想在代理就绪前直连官方服务的情况。托盘里也能直接切换 Antigravity 官方账号，每个账号旁边显示剩余额度。「应用」页现在认得 OpenCode 2，能正确检查更新、升级和卸载；OpenCode 2.4 的会话也能显示助手回复了。用量统计的速度只算成功的请求，并剔除中转缓冲后一次性吐出的异常值。
> 修复包括：先用 Chat Completions 供应商、再在直连模式下切回官方 ChatGPT 时 Codex 会话无法继续，macOS 每次退出后菜单栏图标位置被重置，`~/.gemini/.env` 里带引号的值，带块注释的 OpenClaw 配置被写坏，删除环境变量后 shell 配置丢了末尾换行，以及 Pi 的插件识别和更新问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-ja.md)**
> ---
> **新增**
> …

### [v4.0.42](https://github.com/farion1231/cc-switch/releases/tag/v4.0.42) — CC Switch v4.0.42
<sub>2026-11-25 · 6d ago</sub>

> **CC Switch v4.0.42**
> 本版本让 **GitHub Copilot** 供应商支持 Copilot 的 **Auto 自动选模型**：在 Claude、Codex 或 Claude Desktop 的模型列表里选「GitHub Copilot 自动选择」，每次对话由 Copilot 决定用哪个模型，Copilot Free 账号也能用。
> 本版本还修复了 4.0.41 引入的问题：所有应用的供应商卡片都显示「agy 在用」，副标题也被换成 Antigravity 账号邮箱。另外，Antigravity 官方卡换号时，系统钥匙串第一次读回失败不会再把已经换好的账号绑定撤销。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(agy): report Windows terminal exit and window close via named pip…](https://github.com/farion1231/cc-switch/commit/64c9fb44ada69bc932381a09f0e4403af86a3f85) | funkpopo |
| 2026-12-01 | [feat(usage): add inline detail drawer and range selection to heatmap …](https://github.com/farion1231/cc-switch/commit/b00a3efb387f7ea052551d4823ae66ba1e7e85f0) | RLlufee |
| 2026-12-01 | [perf: cut redundant IPC on page switches, plugins and auth center; sk…](https://github.com/farion1231/cc-switch/commit/0663c0dadf0a86274c88fdd2421044c713ec5d37) | funkpopo |
| 2026-12-01 | [refactor(skills): unify flat layout, toolbar, and header refresh acro…](https://github.com/farion1231/cc-switch/commit/5637b12ec3161be8c61927b29ecec1a44f76cd2d) | allenxu09 |
| 2026-12-01 | [feat(sync): add optional client-side encryption for WebDAV and S3 syn…](https://github.com/farion1231/cc-switch/commit/103ed399a744423276f23454e0ab72bb563ef618) | fodangithub |
| 2026-12-01 | [fix(claude-account): stash the displaced default login instead of ado…](https://github.com/farion1231/cc-switch/commit/92d69a079f263b57784614626186cc32ea881e9d) | farion1231 |
| 2026-12-01 | [fix(auth): stop auto-importing uncollected logins into the account ta…](https://github.com/farion1231/cc-switch/commit/30f54adcf47615086cc7557878cc99b1abb577d8) | funkpopo |
| 2026-12-01 | [fix(proxy): preserve Codex session headers in aggregation (#10155)](https://github.com/farion1231/cc-switch/commit/6e53984caa20612b3c4b85b889e53d88995084a3) | NostalgiaJohn |
| 2026-12-01 | [feat(presets): add Codex Gemini preset (#9822)](https://github.com/farion1231/cc-switch/commit/52b18b9f560a22da6d59fab19c3c697f29dccbcd) | HadesScience |
| 2026-12-01 | [fix(terminal): compile the exit-file launcher only off Windows](https://github.com/farion1231/cc-switch/commit/3261fecd1baf21e5638fb1b0f06191c8beecaba4) | farion1231 |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
