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
| ⭐ **Stars** | 158.2k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [752](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.45](https://github.com/farion1231/cc-switch/releases/tag/v4.0.45) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 123.3 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.45](https://github.com/farion1231/cc-switch/releases/tag/v4.0.45) — CC Switch v4.0.45
<sub>2026-11-29 · today</sub>

> **CC Switch v4.0.45**
> 本版本把 Antigravity 的第三方供应商改成和 Claude Code 一样切换即生效：切换时把这张卡写进 `~/.gemini/config/config.json` 的 Enterprise Gateway，新开的 agy 和重启后的 Antigravity 桌面版都会用它，不用再从卡片打开终端。托盘也可以直接切换 Antigravity 的供应商卡片。Antigravity 桌面版的登录会随切号同步。Claude Desktop 的模型映射卡新增「完整 URL」开关，Skills 发现页不再重复下载没有变化的仓库。
> 修复包括：Windows 用户名带空格和括号时「应用」页装不上工具，Codex 用 Fable 5.2 时工具续轮被拦下，agy 查额度不走全局代理、找不到桌面安装器装的 `agy.exe`，AppImage 在较新的 Wayland 系统上启动即崩，Windows 上 Skills「只用软链接」用不了，托盘不显示 GitHub Copilot 额度，Kimi For Coding Global 查不到额度，Codex 聚合模式下独立联网搜索发错供应商，流式工具调用的名字为空，Pi 大会话不再导入用量，Hermes、OpenCode 的远程 MCP 被存成 SSE，MCP 空参数被丢掉，更多表单里的输入法问题，以及读屏软件把英文界面当中文朗读。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-ja.md)**
> ---
> **变更**
> …

### [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — CC Switch v4.0.44
<sub>2026-11-27 · 3d ago</sub>

> **CC Switch v4.0.44**
> 本版本新增对 ZCode（智谱的编程客户端）的支持：可以管理它的供应商和模型上限、MCP、Skills、提示词，查看会话并导入用量。Antigravity 账号改为全部交给 agy 自己处理：添加账号会打开终端，在 agy 里登录；额度用 agy 的 `/usage` 查，CC Switch 不再替 agy 登录、续期或查询。Claude Desktop 新增 Command Code 预设。
> 修复包括：Codex 经 Chat Completions 中转调用 Gemini 时工具调用被拒，账号文件读不出时已保存的账号被覆盖，清理第三方 Key 残留时丢了暂存的 ChatGPT 登录，删除冲突的环境变量会删掉所有同名的行，获取模型列表混进图片、视频等非对话模型，skills.sh 装不上只放在 `.claude/skills` 下的技能，托盘面板过早出现滚动条，只显示 Grok Build 时授权中心没有 xAI 卡，本地路由转换流式响应时单个事件不限大小，以及几处报错和提示文字。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-ja.md)**
> ---
> **新增**
> …

### [v4.0.43](https://github.com/farion1231/cc-switch/releases/tag/v4.0.43) — CC Switch v4.0.43
<sub>2026-11-26 · 4d ago</sub>

> **CC Switch v4.0.43**
> 本版本为授权中心增加了「自动查询额度」开关：关掉后，官方账号的额度只在你点刷新时才查，适合经代理上网、不想在代理就绪前直连官方服务的情况。托盘里也能直接切换 Antigravity 官方账号，每个账号旁边显示剩余额度。「应用」页现在认得 OpenCode 2，能正确检查更新、升级和卸载；OpenCode 2.4 的会话也能显示助手回复了。用量统计的速度只算成功的请求，并剔除中转缓冲后一次性吐出的异常值。
> 修复包括：先用 Chat Completions 供应商、再在直连模式下切回官方 ChatGPT 时 Codex 会话无法继续，macOS 每次退出后菜单栏图标位置被重置，`~/.gemini/.env` 里带引号的值，带块注释的 OpenClaw 配置被写坏，删除环境变量后 shell 配置丢了末尾换行，以及 Pi 的插件识别和更新问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-ja.md)**
> ---
> **新增**
> …

### [v4.0.42](https://github.com/farion1231/cc-switch/releases/tag/v4.0.42) — CC Switch v4.0.42
<sub>2026-11-25 · 5d ago</sub>

> **CC Switch v4.0.42**
> 本版本让 **GitHub Copilot** 供应商支持 Copilot 的 **Auto 自动选模型**：在 Claude、Codex 或 Claude Desktop 的模型列表里选「GitHub Copilot 自动选择」，每次对话由 Copilot 决定用哪个模型，Copilot Free 账号也能用。
> 本版本还修复了 4.0.41 引入的问题：所有应用的供应商卡片都显示「agy 在用」，副标题也被换成 Antigravity 账号邮箱。另外，Antigravity 官方卡换号时，系统钥匙串第一次读回失败不会再把已经换好的账号绑定撤销。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.42-ja.md)**
> ---
> **新增**
> …

### [v4.0.41](https://github.com/farion1231/cc-switch/releases/tag/v4.0.41) — CC Switch v4.0.41
<sub>2026-11-25 · 5d ago</sub>

> **CC Switch v4.0.41**
> 本版本新增 **CodeBuddy** 支持（腾讯的 CLI 和桌面版共用一套配置）：可以管理自定义模型、MCP、Skills、提示词、会话和用量，在授权中心收集多个官方账号，查看套餐、积分和到期时间并随时切换。**Copilot CLI** 的供应商可以一键同步到 VS Code 的 Copilot 插件；**Grok 官方卡**显示订阅等级。
> 本版本还让 Claude 原生转发复用上游连接，主窗口和托盘面板启动时加载的代码更少，后台请求和供应商连通性检查失败时会说明原因，并加固了数据库文件权限、备份文件名、CONNECT 代理和深链接的安全检查。另外修复了 Codex 路由到 Opus / Sonnet 5.5 时工具调用后报「requires adaptive thinking」；Gemini Native 工具调用历史较长时报 400；旧请求的故障转移结果覆盖手动选的路由；Antigravity 卡片绑定的账号和授权中心不同步；Codex 分叉会话的用量一直不入账；Pi 插件被当成 pnpm 处理；Windows 上 Hermes 显示两处安装；macOS 更新后 Dock 栏多出一个图标等问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.41-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.41-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [fix(proxy): demote mid-conversation system messages for Gemini on Ope…](https://github.com/farion1231/cc-switch/commit/0afb1f26de6383f43d304bf3e7ac77c4ffc6d15f) | allenxu09 |
| 2026-11-30 | [perf(ci): tier PR backend checks across OSes and speed up Rust compil…](https://github.com/farion1231/cc-switch/commit/df82e192c621d950bebfb853fc162e7a454f85b7) | allenxu09 |
| 2026-11-30 | [fix(windows): keep Antigravity quota refresh in the background (#10124)](https://github.com/farion1231/cc-switch/commit/a5dd0c042f608fe2864307060ec4a015d25f5bc6) | z570093689 |
| 2026-11-30 | [refactor(codex): replace the card Fast switch with per-model Fast](https://github.com/farion1231/cc-switch/commit/2ef23b3f8669a379c79b9da1f9d941381b677fc7) | farion1231 |
| 2026-11-30 | [fix(codex): reuse official Fast tiers and explain per-model Fast/Lite](https://github.com/farion1231/cc-switch/commit/166d6e818b483ad90585bb424319331e33e0d706) | farion1231 |
| 2026-11-30 | [feat(codex): keep per-model Fast and Lite settings through catalog ro…](https://github.com/farion1231/cc-switch/commit/e8bfa2abb514daa1423ac4073a7967337f6845bc) | bytedance |
| 2026-11-30 | [fix(proxy): rewrite Claude response model to client request model (#1…](https://github.com/farion1231/cc-switch/commit/5047361354ec775d0bc06816ae966ceaff4214dc) | allenxu09 |
| 2026-11-30 | [fix(agy): harden terminal login launch and state handling (#10102)](https://github.com/farion1231/cc-switch/commit/9d6692b1b8dbcba214c813b56d54f4d5525941fa) | jimpablo |
| 2026-11-30 | [fix(agy): sync agyHelp across all 8 locales and launch terminals unde…](https://github.com/farion1231/cc-switch/commit/cd18ab35bac58e3cddee75dcbea937920dcf6b84) | funkpopo |
| 2026-11-30 | [feat(agy): sign in through the desktop app without the CLI, detect on…](https://github.com/farion1231/cc-switch/commit/700ff619d950afd01e1c7e7231b13a37d63dbb4f) | funkpopo |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
