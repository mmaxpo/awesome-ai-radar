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
| ⭐ **Stars** | 159.1k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [738](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 64% · TypeScript 36% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.47](https://github.com/farion1231/cc-switch/releases/tag/v4.0.47) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 125.3 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.47](https://github.com/farion1231/cc-switch/releases/tag/v4.0.47) — CC Switch v4.0.47
<sub>2026-12-02 · 2d ago</sub>

> **CC Switch v4.0.47**
> 本版本为云同步增加了加密：填了加密密钥后，WebDAV 和 S3 同步的数据在本机加密后再上传，存储服务商看不到其中的 API Key，密钥不一致的设备也不会误覆盖云端数据。用量统计的热力图点一下某天就能在原地看当天的合计和按小时趋势，按住 Shift 还能选一段连续日期。授权中心不再自动收录你没添加过的登录。Antigravity 的第三方模型在 Gemini 原生协议下可以读图片，CodeBuddy IDE 插件的用量也能导入了。
> 修复包括：Windows 上 Antigravity 添加账号时关掉终端仍要等到超时，只装了 Antigravity 桌面版时不显示额度，Codex CLI 0.172 刷新登录后托管的官方账号请求失败，`codex login --with-api-key` 的登录在第一次切到第三方时被删，聚合模式丢掉 Codex 会话请求头，Windows 上供应商 ID 带中文时 Claude Code 打开终端失败，Claude Code 在 stable 通道时一直提示可更新，OpenClaw 编辑时新加的模型选不到，OpenCode OMO 写入失败后状态不一致，以及 macOS 右键菜单总是英文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.47-ja.md)**
> ---
> **新增**
> …

### [v4.0.46](https://github.com/farion1231/cc-switch/releases/tag/v4.0.46) — CC Switch v4.0.46
<sub>2026-12-01 · 3d ago</sub>

> **CC Switch v4.0.46**
> 本版本为 Antigravity 增加了路由、故障转移和聚合模式：和 Claude Code、Codex 一样，可以经本地路由转发、记录用量，一家出错时自动换下一家，也可以把多家供应商的模型放进 agy 的同一个模型列表。Antigravity 的路由和聚合模式暂时还不支持和 OpenAI Responses、Anthropic Messages 格式之间的转换，后续会做。Antigravity 的模型可以填显示名、上下文窗口、输出上限和思考等级，路由时在 agy 的模型菜单里直接切换思考强度。设置里的全局代理现在覆盖 CC Switch 启动的所有程序：打开终端、安装升级工具、MCP 连通性检查和登录终端都会走它。
> 修复包括：Claude Code 经 OpenAI 兼容中转用 Gemini 模型时缓存命中率归零，模型映射后 Claude Code 丢掉思考块，Codex 显式模型列表提前压缩上下文，Windows 后台查 Antigravity 额度弹出终端，Antigravity 官方卡默认不显示额度，Claude Code 带长附件的请求丢失耗时和首字时间，WorkBuddy 获取模型列表丢掉图片模型，以及 Antigravity 添加账号时的多处问题。
> > ⚠️ Antigravity 的直连模式暂不支持第三方模型的思考等级：直连时 agy 不会给网关模型发思考强度，选的档位不生效。要用第三方平台提供的模型（比如中转的 Gemini 模型）调思考等级，请打开路由或聚合模式。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.46-ja.md)**
> ---
> …

### [v4.0.45](https://github.com/farion1231/cc-switch/releases/tag/v4.0.45) — CC Switch v4.0.45
<sub>2026-11-29 · 4d ago</sub>

> **CC Switch v4.0.45**
> 本版本把 Antigravity 的第三方供应商改成和 Claude Code 一样切换即生效：切换时把这张卡写进 `~/.gemini/config/config.json` 的 Enterprise Gateway，新开的 agy 和重启后的 Antigravity 桌面版都会用它，不用再从卡片打开终端。托盘也可以直接切换 Antigravity 的供应商卡片。Antigravity 桌面版的登录会随切号同步。Claude Desktop 的模型映射卡新增「完整 URL」开关，Skills 发现页不再重复下载没有变化的仓库。
> 修复包括：Windows 用户名带空格和括号时「应用」页装不上工具，Codex 用 Fable 5.2 时工具续轮被拦下，agy 查额度不走全局代理、找不到桌面安装器装的 `agy.exe`，AppImage 在较新的 Wayland 系统上启动即崩，Windows 上 Skills「只用软链接」用不了，托盘不显示 GitHub Copilot 额度，Kimi For Coding Global 查不到额度，Codex 聚合模式下独立联网搜索发错供应商，流式工具调用的名字为空，Pi 大会话不再导入用量，Hermes、OpenCode 的远程 MCP 被存成 SSE，MCP 空参数被丢掉，更多表单里的输入法问题，以及读屏软件把英文界面当中文朗读。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.45-ja.md)**
> ---
> **变更**
> …

### [v4.0.44](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44) — CC Switch v4.0.44
<sub>2026-11-27 · 6d ago</sub>

> **CC Switch v4.0.44**
> 本版本新增对 ZCode（智谱的编程客户端）的支持：可以管理它的供应商和模型上限、MCP、Skills、提示词，查看会话并导入用量。Antigravity 账号改为全部交给 agy 自己处理：添加账号会打开终端，在 agy 里登录；额度用 agy 的 `/usage` 查，CC Switch 不再替 agy 登录、续期或查询。Claude Desktop 新增 Command Code 预设。
> 修复包括：Codex 经 Chat Completions 中转调用 Gemini 时工具调用被拒，账号文件读不出时已保存的账号被覆盖，清理第三方 Key 残留时丢了暂存的 ChatGPT 登录，删除冲突的环境变量会删掉所有同名的行，获取模型列表混进图片、视频等非对话模型，skills.sh 装不上只放在 `.claude/skills` 下的技能，托盘面板过早出现滚动条，只显示 Grok Build 时授权中心没有 xAI 卡，本地路由转换流式响应时单个事件不限大小，以及几处报错和提示文字。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.44-ja.md)**
> ---
> **新增**
> …

### [v4.0.43](https://github.com/farion1231/cc-switch/releases/tag/v4.0.43) — CC Switch v4.0.43
<sub>2026-11-26 · 7d ago</sub>

> **CC Switch v4.0.43**
> 本版本为授权中心增加了「自动查询额度」开关：关掉后，官方账号的额度只在你点刷新时才查，适合经代理上网、不想在代理就绪前直连官方服务的情况。托盘里也能直接切换 Antigravity 官方账号，每个账号旁边显示剩余额度。「应用」页现在认得 OpenCode 2，能正确检查更新、升级和卸载；OpenCode 2.4 的会话也能显示助手回复了。用量统计的速度只算成功的请求，并剔除中转缓冲后一次性吐出的异常值。
> 修复包括：先用 Chat Completions 供应商、再在直连模式下切回官方 ChatGPT 时 Codex 会话无法继续，macOS 每次退出后菜单栏图标位置被重置，`~/.gemini/.env` 里带引号的值，带块注释的 OpenClaw 配置被写坏，删除环境变量后 shell 配置丢了末尾换行，以及 Pi 的插件识别和更新问题。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.43-ja.md)**
> ---
> **新增**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(proxy): accept JSON Responses bodies with SSE headers (#10286)](https://github.com/farion1231/cc-switch/commit/fa00460c4623f4aec08568c9fb4d0852e080eb52) | odison |
| 2026-12-03 | [feat(minimax): add MiniMax-M4 to the official MiniMax presets (#10285)](https://github.com/farion1231/cc-switch/commit/7c67cd13c1b87a8ceb0bbe0a1dfec2104df412fa) | SaladDay |
| 2026-12-03 | [fix(proxy): stop Claude Code saving zero usage for OpenAI-format repl…](https://github.com/farion1231/cc-switch/commit/33c4b65e61d4a5999a299d86ddfe7f84d2387b02) | yunboer |
| 2026-12-03 | [fix(proxy): retry Responses requests without rejected optional params…](https://github.com/farion1231/cc-switch/commit/96baeb6eb7b390a5e8d3fdb4cabe4a18b11870c1) | Lingbou |
| 2026-12-03 | [fix(codex): honor baseInstructions in ProxyChat catalogs (#10166)](https://github.com/farion1231/cc-switch/commit/ac987877204a8e52a35b67fa0a53925132a144a0) | Lingbou |
| 2026-12-03 | [fix(proxy): rebuild system-proxy client and retry once on connect fai…](https://github.com/farion1231/cc-switch/commit/45ed28180e2bb39854c3d6da7a35132046ce1fc0) | genffy |
| 2026-12-03 | [feat(sessions): filter Codex history by archive status (#10190)](https://github.com/farion1231/cc-switch/commit/1de9b4ad49f1b354b8d3884a5567dc3540c59514) | zhiwuyazhe-fjr |
| 2026-12-03 | [feat: add onboarding tutorial with multi-language support (#9236)](https://github.com/farion1231/cc-switch/commit/64482a7d6869f0544caf9e62dc6428602e9cfa6e) | funkpopo |
| 2026-12-03 | [fix(linux): preserve main window size across restore (#10241)](https://github.com/farion1231/cc-switch/commit/85b93b1ebbf30a04a1d918b43ffc0345564e0b49) | Railgun-wiki |
| 2026-12-03 | [fix(codex): detect Windows MSIX and PATH .cmd CLIs and prefer newest …](https://github.com/farion1231/cc-switch/commit/31654e795ff8927ed2642cb0cf0f37d3ebf3b9cf) | LeeAstra |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
