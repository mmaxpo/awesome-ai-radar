# volcengine/OpenViking

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/volcengine/OpenViking)

> Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Context database for agents: memory + RAG + skills |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 44.1k |
| 🍴 **Forks** | 3.8k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 45% · TypeScript 22% · JavaScript 19% · Rust 8% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` `magpie-plugin` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 480.7 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — OpenViking SuperAgent 0.6.0
<sub>2026-12-24 · today</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.6.0/install.sh | sh -s -- --version 0.6.0
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.6.0-windows-preview-b8340cc3dbd1) — OpenViking SuperAgent Windows preview 0.6.0-windows-preview-b8340cc3dbd1 _(pre-release)_
<sub>2026-12-24 · yesterday</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.6.0` from b8340cc3dbd13414f71f79cd7104233f03887222.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.6.0` release.
> …

### [cli@0.5.8](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.8)
<sub>2026-12-24 · yesterday</sub>

> _No notes._

### [v0.6.0](https://github.com/volcengine/OpenViking/releases/tag/v0.6.0)
<sub>2026-12-24 · yesterday</sub>

> **中文**
> v0.6.0 将 OpenViking SuperAgent 合入主仓库，新增 `viking://buckets` 命名空间并把会话图片持久化到记忆，Compile 统一为一条先规划、再校验的流水线，同时减少检索、存储与 PostgreSQL 链路的冗余 I/O，并移除一批旧接口。
> **主要更新**
> - **OpenViking SuperAgent 进入主仓库**：`superagent/` 目录包含守护进程、控制台、CLI、安装脚本与文档，把本机的编码 Agent 接到 OpenViking 与飞书、Slack、Telegram、微信等消息渠道（[#9830](https://github.com/volcengine/OpenViking/pull/9830)）。OpenViking 检索工具新增 `grep` / `glob` 与分层读取、列举（[#9786](https://github.com/volcengine/OpenViking/pull/9786)）；是否允许发邮件改由 Soul 决定（[#9832](https://github.com/volcengine/OpenViking/pull/9832)）；群聊分享规则、受众识别和报告投递重新对齐（[#9845](https://github.com/volcengine/OpenViking/pull/9845)）；原生 Termux arm64 支持版本升级（[#9251](https://github.com/volcengine/OpenViking/pull/9251)）。SuperAgent 有独立版本与安装包，见 `openviking-superagent@0.6.0`。
> - **buckets 命名空间与多模态记忆**：新增 `viking://buckets/temp/`，按用户和日期存放临时上传，默认保留 2 天（[#9681](https://github.com/volcengine/OpenViking/pull/9681)）；会话中的图片在写入消息前存到 `viking://buckets/user/{user_id}/memory/`，消息和提取出的记忆保留可长期访问的 `viking://` 图片引用，仅本人可读（[#9732](https://github.com/volcengine/OpenViking/pull/9732)）。
> - **Compile**：所有编译统一走 Map → Shuffle → Reduce 流水线，分片前先规划页面，写入时校验页面与引用，失败的 worker 相互隔离（[#9679](https://github.com/volcengine/OpenViking/pull/9679)）；重构 Reduce 分组与批次合并（[#9802](https://github.com/volcengine/OpenViking/pull/9802)、[#9812](https://github.com/volcengine/OpenViking/pull/9812)）；修改模型或指令后保留增量基线，可用 `--args '{"is_full_mode":true}'` 对已保存的配置强制全量运行一次（[#9742](https://github.com/volcengine/OpenViking/pull/9742)）；新增 `ov compile rules` 快捷命令（[#9807](https://github.com/volcengine/OpenViking/pull/9807)）和代码仓库 Wiki 示例 Skill（[#9710](https://github.com/volcengine/OpenViking/pull/9710)）。
> …

### [python-sdk@0.1.26](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.26)
<sub>2026-12-24 · yesterday</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Feat/compile taxonomy (#9850)](https://github.com/volcengine/OpenViking/commit/2c492899579746e65b91a40b538abb67c309e254) | lihaozheCharlie1 |
| 2026-12-25 | [fix(react): close the file tree hover hint when the pointer leaves (#…](https://github.com/volcengine/OpenViking/commit/8b9eefd78f36ada06525d0e7aadb6daa7f4f60b6) | openviking-superagent |
| 2026-12-25 | [feat(directory-expire): 支持 account 粒度目录过期清理 (#9870)](https://github.com/volcengine/OpenViking/commit/adbda7e9ac6de0ff148dbf0667fe9bb752ca73d8) | qin-ctx |
| 2026-12-25 | [perf(superagent): deduplicate Router preferences and preserve sender …](https://github.com/volcengine/OpenViking/commit/5b363f47d7f5ca59fd0cd1bcd98d75a9514d3bf0) | PapriKey |
| 2026-12-25 | [feat(parse): 飞书人员提及显示姓名和邮箱 (#9851)](https://github.com/volcengine/OpenViking/commit/dbd69e8aed12c0b1af6f355f0d28e6b0109f111a) | zhoujh01 |
| 2026-12-25 | [refactor(task): 拆分 TaskEmitter 与任务 handlers 目录并将清理域更名为 target (#9883)](https://github.com/volcengine/OpenViking/commit/9db4da5c3d54c62973887e5962533eff69411f3b) | qin-ctx |
| 2026-12-25 | [fix(fs): 修复 Windows LocalFS stat 目录误报不存在 (#9879)](https://github.com/volcengine/OpenViking/commit/1f0b34a3f5d77e25078cad3fa1edec30b8a4c9bd) | hezhang-1216 |
| 2026-12-25 | [perf(grep): defer file metadata lookups and make ignore probing confi…](https://github.com/volcengine/OpenViking/commit/62d0d2817e139ad18a8f581fdfadd9163bff13f1) | wangtao9 |
| 2026-12-25 | [fix(fs): HTTP stat 固定刷新元信息 (#9871)](https://github.com/volcengine/OpenViking/commit/7f4648114829a26d6a51a513e3c4f7f46db79e44) | hezhang-1216 |
| 2026-12-25 | [fix(superagent): show held group messages as context only (#9875)](https://github.com/volcengine/OpenViking/commit/5533c8c44fedc96ec1a437d00523c7506f09fd65) | yaokuku123 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
