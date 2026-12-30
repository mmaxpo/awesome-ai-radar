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
| ⭐ **Stars** | 44.3k |
| 🍴 **Forks** | 3.8k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 45% · TypeScript 22% · JavaScript 19% · Rust 8% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` `magpie-plugin` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 491.0 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — OpenViking SuperAgent 0.6.0
<sub>2026-12-24 · 6d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.6.0/install.sh | sh -s -- --version 0.6.0
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.6.0-windows-preview-b8340cc3dbd1) — OpenViking SuperAgent Windows preview 0.6.0-windows-preview-b8340cc3dbd1 _(pre-release)_
<sub>2026-12-24 · 6d ago</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.6.0` from b8340cc3dbd13414f71f79cd7104233f03887222.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.6.0` release.
> …

### [cli@0.5.8](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.8)
<sub>2026-12-24 · 6d ago</sub>

> _No notes._

### [v0.6.0](https://github.com/volcengine/OpenViking/releases/tag/v0.6.0)
<sub>2026-12-24 · 6d ago</sub>

> **中文**
> v0.6.0 将 OpenViking SuperAgent 合入主仓库，新增 `viking://buckets` 命名空间并把会话图片持久化到记忆，Compile 统一为一条先规划、再校验的流水线，同时减少检索、存储与 PostgreSQL 链路的冗余 I/O，并移除一批旧接口。
> **主要更新**
> - **OpenViking SuperAgent 进入主仓库**：`superagent/` 目录包含守护进程、控制台、CLI、安装脚本与文档，把本机的编码 Agent 接到 OpenViking 与飞书、Slack、Telegram、微信等消息渠道（[#9830](https://github.com/volcengine/OpenViking/pull/9830)）。OpenViking 检索工具新增 `grep` / `glob` 与分层读取、列举（[#9786](https://github.com/volcengine/OpenViking/pull/9786)）；是否允许发邮件改由 Soul 决定（[#9832](https://github.com/volcengine/OpenViking/pull/9832)）；群聊分享规则、受众识别和报告投递重新对齐（[#9845](https://github.com/volcengine/OpenViking/pull/9845)）；原生 Termux arm64 支持版本升级（[#9251](https://github.com/volcengine/OpenViking/pull/9251)）。SuperAgent 有独立版本与安装包，见 `openviking-superagent@0.6.0`。
> - **buckets 命名空间与多模态记忆**：新增 `viking://buckets/temp/`，按用户和日期存放临时上传，默认保留 2 天（[#9681](https://github.com/volcengine/OpenViking/pull/9681)）；会话中的图片在写入消息前存到 `viking://buckets/user/{user_id}/memory/`，消息和提取出的记忆保留可长期访问的 `viking://` 图片引用，仅本人可读（[#9732](https://github.com/volcengine/OpenViking/pull/9732)）。
> - **Compile**：所有编译统一走 Map → Shuffle → Reduce 流水线，分片前先规划页面，写入时校验页面与引用，失败的 worker 相互隔离（[#9679](https://github.com/volcengine/OpenViking/pull/9679)）；重构 Reduce 分组与批次合并（[#9802](https://github.com/volcengine/OpenViking/pull/9802)、[#9812](https://github.com/volcengine/OpenViking/pull/9812)）；修改模型或指令后保留增量基线，可用 `--args '{"is_full_mode":true}'` 对已保存的配置强制全量运行一次（[#9742](https://github.com/volcengine/OpenViking/pull/9742)）；新增 `ov compile rules` 快捷命令（[#9807](https://github.com/volcengine/OpenViking/pull/9807)）和代码仓库 Wiki 示例 Skill（[#9710](https://github.com/volcengine/OpenViking/pull/9710)）。
> …

### [python-sdk@0.1.26](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.26)
<sub>2026-12-24 · 6d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(task): skip non-directory entries in cleanup scan (#9737)](https://github.com/volcengine/OpenViking/commit/6bf53efe61453f2d8ef03680753457e7453028bd) | laoyyu |
| 2026-12-30 | [perf(pyagfs): add native async FS data-plane bindings (#10190)](https://github.com/volcengine/OpenViking/commit/b7f58ac3c6cc912b105635690ac0d4552b0cece1) | zhanglistar |
| 2026-12-30 | [feat(metadata): 向量索引独立 json metadata 列读写与 extra_fields 投影支持 (#10130)](https://github.com/volcengine/OpenViking/commit/2fd9594adab2ee6d126c3798c6e27657a945bd5a) | qin-ctx |
| 2026-12-30 | [fix(ragfs): 修复 S3FS 负缓存未失效导致 PathLock 建目录 500 的问题 (#10192)](https://github.com/volcengine/OpenViking/commit/1c81c5b57f3a18214201414d702270c4262f2c8e) | qin-ctx |
| 2026-12-30 | [fix(parse): 飞书文件夹定时同步未传 source_name 时使用已拉取的显示名 (#10193)](https://github.com/volcengine/OpenViking/commit/06afc5f0ec9a9ce549439dddf038b5b1d7a935a3) | qin-ptr |
| 2026-12-30 | [feat(gateway): return request diagnostics in the reply on request (#1…](https://github.com/volcengine/OpenViking/commit/e58e67ea2728cd90f98ee10295a3cd6854a1dbc3) | t0saki |
| 2026-12-30 | [refactor(parse): 移除 ParserRegistry 中未使用的目录路由与死方法 (#10194)](https://github.com/volcengine/OpenViking/commit/d82c0a9a6afd15419d23ea5da7336245ab42a326) | qin-ptr |
| 2026-12-30 | [Feat/compile image abstract latest (#10183)](https://github.com/volcengine/OpenViking/commit/4a7785903735a736ad786fbbfcbfe343256f50a3) | lihaozheCharlie1 |
| 2026-12-30 | [feat(installer): install missing dependencies with --with-dependencie…](https://github.com/volcengine/OpenViking/commit/8c1d16f45ba5810a18be8b4e53d72974fc32d452) | t0saki |
| 2026-12-30 | [fix(frontend): resolve and copy relative and absolute L1 overview lin…](https://github.com/volcengine/OpenViking/commit/a9b6319ec510c9356032c72b6540588e06389baa) | LaamGinghong |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
