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
| ⭐ **Stars** | 44.2k |
| 🍴 **Forks** | 3.8k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 45% · TypeScript 22% · JavaScript 19% · Rust 8% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` `magpie-plugin` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 490.5 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — OpenViking SuperAgent 0.6.0
<sub>2026-12-24 · 4d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.6.0/install.sh | sh -s -- --version 0.6.0
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.6.0-windows-preview-b8340cc3dbd1) — OpenViking SuperAgent Windows preview 0.6.0-windows-preview-b8340cc3dbd1 _(pre-release)_
<sub>2026-12-24 · 4d ago</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.6.0` from b8340cc3dbd13414f71f79cd7104233f03887222.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.6.0` release.
> …

### [cli@0.5.8](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.8)
<sub>2026-12-24 · 4d ago</sub>

> _No notes._

### [v0.6.0](https://github.com/volcengine/OpenViking/releases/tag/v0.6.0)
<sub>2026-12-24 · 4d ago</sub>

> **中文**
> v0.6.0 将 OpenViking SuperAgent 合入主仓库，新增 `viking://buckets` 命名空间并把会话图片持久化到记忆，Compile 统一为一条先规划、再校验的流水线，同时减少检索、存储与 PostgreSQL 链路的冗余 I/O，并移除一批旧接口。
> **主要更新**
> - **OpenViking SuperAgent 进入主仓库**：`superagent/` 目录包含守护进程、控制台、CLI、安装脚本与文档，把本机的编码 Agent 接到 OpenViking 与飞书、Slack、Telegram、微信等消息渠道（[#9830](https://github.com/volcengine/OpenViking/pull/9830)）。OpenViking 检索工具新增 `grep` / `glob` 与分层读取、列举（[#9786](https://github.com/volcengine/OpenViking/pull/9786)）；是否允许发邮件改由 Soul 决定（[#9832](https://github.com/volcengine/OpenViking/pull/9832)）；群聊分享规则、受众识别和报告投递重新对齐（[#9845](https://github.com/volcengine/OpenViking/pull/9845)）；原生 Termux arm64 支持版本升级（[#9251](https://github.com/volcengine/OpenViking/pull/9251)）。SuperAgent 有独立版本与安装包，见 `openviking-superagent@0.6.0`。
> - **buckets 命名空间与多模态记忆**：新增 `viking://buckets/temp/`，按用户和日期存放临时上传，默认保留 2 天（[#9681](https://github.com/volcengine/OpenViking/pull/9681)）；会话中的图片在写入消息前存到 `viking://buckets/user/{user_id}/memory/`，消息和提取出的记忆保留可长期访问的 `viking://` 图片引用，仅本人可读（[#9732](https://github.com/volcengine/OpenViking/pull/9732)）。
> - **Compile**：所有编译统一走 Map → Shuffle → Reduce 流水线，分片前先规划页面，写入时校验页面与引用，失败的 worker 相互隔离（[#9679](https://github.com/volcengine/OpenViking/pull/9679)）；重构 Reduce 分组与批次合并（[#9802](https://github.com/volcengine/OpenViking/pull/9802)、[#9812](https://github.com/volcengine/OpenViking/pull/9812)）；修改模型或指令后保留增量基线，可用 `--args '{"is_full_mode":true}'` 对已保存的配置强制全量运行一次（[#9742](https://github.com/volcengine/OpenViking/pull/9742)）；新增 `ov compile rules` 快捷命令（[#9807](https://github.com/volcengine/OpenViking/pull/9807)）和代码仓库 Wiki 示例 Skill（[#9710](https://github.com/volcengine/OpenViking/pull/9710)）。
> …

### [python-sdk@0.1.26](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.26)
<sub>2026-12-24 · 4d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [fix(superagent): support legacy OV timer writes with opt-in timestamp…](https://github.com/volcengine/OpenViking/commit/fc456f29bea9ac9fa9edade85d97f51561dc093a) | nocvalight |
| 2026-12-28 | [refactor(vectordb): 删除已废弃的数据面 update/update_data 写入链路 (#10064)](https://github.com/volcengine/OpenViking/commit/9e40e7418bb077893f6d54f87decc5f4f8f24341) | qin-ptr |
| 2026-12-28 | [Revert "feat(metadata): 扩展向量索引 description 隔离维护内部与外部元信息 (#9794)" (#10…](https://github.com/volcengine/OpenViking/commit/9921abd5eb7025e5126b59600db0fd9facd90b4f) | qin-ctx |
| 2026-12-28 | [fix(content): ov write的 create mode 在写锁内刷新 stat，拒绝重复创建 (#10058)](https://github.com/volcengine/OpenViking/commit/2d829d54ca710c69b8a6d6aa52747e9278ae0263) | hezhang-1216 |
| 2026-12-28 | [feat(metadata): 扩展向量索引 description 隔离维护内部与外部元信息 (#9794)](https://github.com/volcengine/OpenViking/commit/6422f7849135968d1ba4ff36d920b857fbaae683) | qin-ctx |
| 2026-12-28 | [fix(zcode): keep user prompts before trailing system messages (#10022)](https://github.com/volcengine/OpenViking/commit/1c690b3fa6375e133109474f51b87af4e695eb48) | Kiko0301 |
| 2026-12-28 | [refactor(bot): 删除未接入主线的 openviking_mount 挂载与 FUSE 演示代码 (#10044)](https://github.com/volcengine/OpenViking/commit/bbd0f73e6d0c3cc398d3e5e64f3ab8037203c3c3) | qin-ptr |
| 2026-12-28 | [fix(studio): keep usage details aligned as metric cards resize (#9509)](https://github.com/volcengine/OpenViking/commit/f5b5c9d0babe9184746e6e8bafc4cfe2ae81de12) | hoobnn |
| 2026-12-28 | [fix(windows): 统一修复编码、CRLF、文件句柄与 DirectBackend 兼容问题 (#10045)](https://github.com/volcengine/OpenViking/commit/0e1833b9a9bf878c2da87b6b7c875b2622d8d955) | qin-ptr |
| 2026-12-28 | [fix(snapshot): match history for shortened UTF-8 filenames (#9990)](https://github.com/volcengine/OpenViking/commit/2294a9b7947b047759f811d0db8fbc4a7bd17b9b) | Quan-030 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
