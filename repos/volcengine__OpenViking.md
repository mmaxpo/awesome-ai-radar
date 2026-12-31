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
| 💻 **Languages** | Python 44% · TypeScript 21% · JavaScript 19% · Rust 9% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` `magpie-plugin` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 492.6 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [openviking-superagent@0.6.0](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.6.0) — OpenViking SuperAgent 0.6.0
<sub>2026-12-24 · 7d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.6.0/install.sh | sh -s -- --version 0.6.0
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent-windows@0.6.0-windows-preview-b8340cc3dbd1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.6.0-windows-preview-b8340cc3dbd1) — OpenViking SuperAgent Windows preview 0.6.0-windows-preview-b8340cc3dbd1 _(pre-release)_
<sub>2026-12-24 · 7d ago</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.6.0` from b8340cc3dbd13414f71f79cd7104233f03887222.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.6.0` release.
> …

### [cli@0.5.8](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.8)
<sub>2026-12-24 · 7d ago</sub>

> _No notes._

### [v0.6.0](https://github.com/volcengine/OpenViking/releases/tag/v0.6.0)
<sub>2026-12-24 · 7d ago</sub>

> **中文**
> v0.6.0 将 OpenViking SuperAgent 合入主仓库，新增 `viking://buckets` 命名空间并把会话图片持久化到记忆，Compile 统一为一条先规划、再校验的流水线，同时减少检索、存储与 PostgreSQL 链路的冗余 I/O，并移除一批旧接口。
> **主要更新**
> - **OpenViking SuperAgent 进入主仓库**：`superagent/` 目录包含守护进程、控制台、CLI、安装脚本与文档，把本机的编码 Agent 接到 OpenViking 与飞书、Slack、Telegram、微信等消息渠道（[#9830](https://github.com/volcengine/OpenViking/pull/9830)）。OpenViking 检索工具新增 `grep` / `glob` 与分层读取、列举（[#9786](https://github.com/volcengine/OpenViking/pull/9786)）；是否允许发邮件改由 Soul 决定（[#9832](https://github.com/volcengine/OpenViking/pull/9832)）；群聊分享规则、受众识别和报告投递重新对齐（[#9845](https://github.com/volcengine/OpenViking/pull/9845)）；原生 Termux arm64 支持版本升级（[#9251](https://github.com/volcengine/OpenViking/pull/9251)）。SuperAgent 有独立版本与安装包，见 `openviking-superagent@0.6.0`。
> - **buckets 命名空间与多模态记忆**：新增 `viking://buckets/temp/`，按用户和日期存放临时上传，默认保留 2 天（[#9681](https://github.com/volcengine/OpenViking/pull/9681)）；会话中的图片在写入消息前存到 `viking://buckets/user/{user_id}/memory/`，消息和提取出的记忆保留可长期访问的 `viking://` 图片引用，仅本人可读（[#9732](https://github.com/volcengine/OpenViking/pull/9732)）。
> - **Compile**：所有编译统一走 Map → Shuffle → Reduce 流水线，分片前先规划页面，写入时校验页面与引用，失败的 worker 相互隔离（[#9679](https://github.com/volcengine/OpenViking/pull/9679)）；重构 Reduce 分组与批次合并（[#9802](https://github.com/volcengine/OpenViking/pull/9802)、[#9812](https://github.com/volcengine/OpenViking/pull/9812)）；修改模型或指令后保留增量基线，可用 `--args '{"is_full_mode":true}'` 对已保存的配置强制全量运行一次（[#9742](https://github.com/volcengine/OpenViking/pull/9742)）；新增 `ov compile rules` 快捷命令（[#9807](https://github.com/volcengine/OpenViking/pull/9807)）和代码仓库 Wiki 示例 Skill（[#9710](https://github.com/volcengine/OpenViking/pull/9710)）。
> …

### [python-sdk@0.1.26](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.26)
<sub>2026-12-24 · 7d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [fix(console): 统一下拉、折叠、间距与 Agent 名称 (#10242)](https://github.com/volcengine/OpenViking/commit/241b1bab9f4ffe196de1a7d8745a42663260ef4e) | ZaynJarvis |
| 2026-12-31 | [fix(web-studio): keep request-log selected states readable in dark th…](https://github.com/volcengine/OpenViking/commit/313b9d85d5f600121db9f8b6f6a3fd3301cfdfa4) | LIEGU0317 |
| 2026-12-31 | [perf(ragfs): add native append binding and S3FS append support (#10247)](https://github.com/volcengine/OpenViking/commit/30a560bd20dd93cb9b06c9e7cfbddaa8dd7a1ee9) | zhanglistar |
| 2026-12-31 | [feat(frontend): add built-in STEP (ISO 10303) 3D preview with Rust/WA…](https://github.com/volcengine/OpenViking/commit/af8250683fb63dc41ea94ce5c907ff0aa1b80192) | LaamGinghong |
| 2026-12-31 | [fix(studio): clarify connection and optional management API keys (#9897)](https://github.com/volcengine/OpenViking/commit/f331fcba0687aaa638ff363f5210d2f60d5288e7) | cixing5g |
| 2026-12-31 | [fix(studio): hand over new user keys instead of signing in as the use…](https://github.com/volcengine/OpenViking/commit/26bf73e64d6db710bbe4aa0ef22c59449501ab7b) | mdwsk88 |
| 2026-12-31 | [refactor(ragfs): remove legacy KVFS/SQLFS/MemFS backends and unused s…](https://github.com/volcengine/OpenViking/commit/97550bfd67ff83c60c65411884276bb425fd90e1) | zhanglistar |
| 2026-12-31 | [fix(compile): guide workers after invalid tool reads (#10033)](https://github.com/volcengine/OpenViking/commit/f2bf724f5f417822acdaccd3d99ad69c1d15cd53) | Zlongyang |
| 2026-12-31 | [fix(docker): include pgvector extra in official Docker image (#9886)](https://github.com/volcengine/OpenViking/commit/7547727b53df9c38f74c050ba3f39711082f890d) | first-rhineo |
| 2026-12-31 | [feat(frontend): display compile schedules in local time and transmit …](https://github.com/volcengine/OpenViking/commit/4d6d1b005b8994614346952fc7a22a42752808fd) | LaamGinghong |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
