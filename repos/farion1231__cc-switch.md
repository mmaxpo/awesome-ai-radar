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
| ⭐ **Stars** | 164.7k |
| 🍴 **Forks** | 10.7k |
| 🐞 **Open issues + PRs** | [795](https://github.com/farion1231/cc-switch/issues) |
| 💻 **Languages** | Rust 65% · TypeScript 35% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-tools` `claude-code` `desktop-app` `open-source` `rust` `tauri` `codex` `mcp` `provider-management` `wsl-support` `opencode` `skills` `skills-management` `hermes` `grok` `grokbuild` `pi` `deepseek-harness` `kimi-code` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2025-08-04 |
| 📦 **Latest release** | [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 141.2 MB |
| 🌐 **Website** | https://ccswitch.io |

## 📦 Recent releases

### [v4.0.64](https://github.com/farion1231/cc-switch/releases/tag/v4.0.64) — CC Switch v4.0.64
<sub>2026-12-27 · today</sub>

> **CC Switch v4.0.64**
> 现在可以只留下自己用的应用和功能：用不到的应用停用后，CC Switch 不再显示它，也不再读写它的配置；MCP、Skills、路由等功能也可以单独关掉。
> 新增第 20 个应用 Step Code。Codex 重启 CC Switch 后首条请求报 401、同一账号的多个工作区互相串号，也都修好了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.64-ja.md)**
> **升级前请看**
> - **升级后会再打开一次使用教程**：这次可以在教程里选择要管理的应用和功能。默认勾选检测到的应用，以及已经在 CC Switch 里使用的应用；**请确认正在用的都勾上了**：没勾的会停用，正在用路由的会退回直连。选错了可以随时在「应用」页重新启用。不想改就在第一步点「跳过」，会保持全部启用。
> …

### [v4.0.63](https://github.com/farion1231/cc-switch/releases/tag/v4.0.63) — CC Switch v4.0.63
<sub>2026-12-26 · yesterday</sub>

> **CC Switch v4.0.63**
> 在 Codex 会话中途调整推理强度，经路由使用第三方供应商时现在会真正生效。Windows 上应用内更新后，Claude Code、Codex 等工具不会再突然变成没安装。
> 修复了保存设置时可能把当前供应商换回旧的那家。Skills 检查更新快了很多，Kimi For Coding 预设也换成了 1M 上下文。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.63-ja.md)**
> **升级前请看**
> - **用 Kimi For Coding 的**：`kimi-for-coding` 现在支持 1M 上下文，但已经添加的供应商不会自动更新。Claude Code 用户请编辑供应商，在配置 JSON 的 `env` 里把 `CLAUDE_CODE_MAX_CONTEXT_TOKENS` 和 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 都改成 `1048576`，再勾选「声明支持 1M」。也可以用预设重新添加一次。高速版 `kimi-for-coding-highspeed` 仍是 256K，不要改。
> …

### [v4.0.62](https://github.com/farion1231/cc-switch/releases/tag/v4.0.62) — CC Switch v4.0.62
<sub>2026-12-25 · 2d ago</sub>

> **CC Switch v4.0.62**
> 修复了 Codex 会话的两个问题：开着 Codex 时迁移会话历史，之后的对话会丢；聚合里的旧模型用不了时，整个会话卡死。
> 保存正在使用的 Codex 供应商时，也不会再清掉你在 Codex 里选的设置。用量页的输出速度更接近实际，Ultrafast 请求有了单独的标识和价格。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.62-ja.md)**
> ---
> **Codex**
> …

### [v4.0.61](https://github.com/farion1231/cc-switch/releases/tag/v4.0.61) — CC Switch v4.0.61
<sub>2026-12-23 · 4d ago</sub>

> **CC Switch v4.0.61**
> Claude Code 的聚合模式可以给 Haiku、Sonnet、Opus、Fable 四个档位分别选模型，后台任务和子代理不用再跟着用最贵的那个。
> 修复了 Codex 经路由使用部分供应商时没有终端和改文件工具，以及 Claude Code 接 DeepSeek 时忘记之前的思考、越跑越慢。Antigravity 切换账号也更可靠了。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.61-ja.md)**
> ---
> **聚合模式**
> …

### [v4.0.60](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60) — CC Switch v4.0.60
<sub>2026-12-21 · 6d ago</sub>

> **CC Switch v4.0.60**
> 切换供应商后，Codex、Claude Desktop 和 Antigravity 的桌面版可以直接在提示里一键重启。会话页能看到新版 OpenClaw 的会话了。
> 修复了 Codex 接部分第三方供应商时压缩上下文一直失败、会话无法继续。Codex 的长会话经路由发给 ChatGPT 时，上传的数据也少了很多。
> **[English →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-en.md) | [日本語版 →](https://github.com/farion1231/cc-switch/blob/main/docs/release-notes/v4.0.60-ja.md)**
> ---
> **桌面版一键重启**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [feat(presets): add WahoAI as a full sponsor](https://github.com/farion1231/cc-switch/commit/d00c72d6f3c31779f7f194577064493e0d2b9fc7) | farion1231 |
| 2026-12-28 | [feat(usage): track Grok Build Desktop token usage](https://github.com/farion1231/cc-switch/commit/6c1400001ca0a7e0bb776d3bfeef5466b344f694) | farion1231 |
| 2026-12-28 | [fix(quota): color only the percentage in German and Turkish](https://github.com/farion1231/cc-switch/commit/425bb44204e8f12aa912d519b9ffa4d8a96a383d) | farion1231 |
| 2026-12-28 | [fix(quota): stop merged rows from spreading out the card quota column](https://github.com/farion1231/cc-switch/commit/770cd0071b7e94a76f21d87428bce863568e04f4) | farion1231 |
| 2026-12-28 | [fix(proxy): finish usage logs for streams sent with a Content-Length](https://github.com/farion1231/cc-switch/commit/8f6f6cd924a3bd79e48501f58e565e9e5f801443) | farion1231 |
| 2026-12-28 | [feat(grokbuild): support Grok Build Desktop accounts, API keys, MCP a…](https://github.com/farion1231/cc-switch/commit/f346916d5e974e1554d927e229612dcd8512d9f1) | funkpopo |
| 2026-12-28 | [fix(tray-panel): unify zero and negative balance display with positiv…](https://github.com/farion1231/cc-switch/commit/5667438b8dfd7e2b85a98058fc0ad92b105f1fac) | allenxu09 |
| 2026-12-28 | [feat(agy): support upstream streaming overrides and clarify model acc…](https://github.com/farion1231/cc-switch/commit/0a1f5d2cf18e2622f670500fe18c7ee8a869c785) | allenxu09 |
| 2026-12-28 | [feat(usage): export usage statistics and request logs to Excel and CS…](https://github.com/farion1231/cc-switch/commit/0a3490bcb087ac839493537a838f6dd119cc0b57) | lv-xiaoke |
| 2026-12-28 | [fix(codex): preserve image tool discovery through local routing (#8800)](https://github.com/farion1231/cc-switch/commit/11de586dd580097761ff8f06e1f7b266fa370596) | Dante-dan |

[See all commits ↗](https://github.com/farion1231/cc-switch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/farion1231/cc-switch.git
```
