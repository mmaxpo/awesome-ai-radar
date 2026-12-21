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
| ⭐ **Stars** | 43.9k |
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 53% · TypeScript 26% · Rust 10% · JavaScript 4% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` `magpie-plugin` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [cli@0.5.7](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.7) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 476.3 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [cli@0.5.7](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.7)
<sub>2026-12-21 · today</sub>

> _No notes._

### [python-sdk@0.1.25](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.25)
<sub>2026-12-21 · today</sub>

> _No notes._

### [v0.5.10](https://github.com/volcengine/OpenViking/releases/tag/v0.5.10)
<sub>2026-12-21 · today</sub>

> **中文**
> v0.5.10 新增统一元数据存储入口（SQLite / MySQL / PostgreSQL / HTTP）及 File → SQLite 迁移工具、ROOT 全量备份与恢复，精简开源 MCP 工具集并移除目录 TTL，同时在检索结果中返回文件大小，并修复存储、网关、解析与 Compile 等多处问题。
> **主要更新**
> - **统一元数据存储入口与 SQLite 后端**：新增 SQLite 账号存储，配置 `server.account_store.provider: sqlite` 后默认写入 `<storage.workspace>/_system/accounts.db`（[#9416](https://github.com/volcengine/OpenViking/pull/9416)）；`storage.meta_store` 统一装配 Account、Task/Work、Watch 和 Compile 四类 Store，支持 `file`、`sqlite`、`http`、`mysql`、`postgres`。SQLite 模式需提供 `params.encryption_key`（Base64 编码的 32 字节密钥，用于 Watch 私密状态），`busy_timeout_ms` 默认 `5000`，四个数据库按 Store 分别存放在 `storage.workspace` 下（[#9447](https://github.com/volcengine/OpenViking/pull/9447)、[#9515](https://github.com/volcengine/OpenViking/pull/9515)）。新增 Task/Work、Watch、Compile 与 Account 的 HTTP 存储 Provider，可将持久化委托给外部存储服务，并新增 `server.account_store.bootstrap_default_account` 控制启动时是否创建默认账号（[#9325](https://github.com/volcengine/OpenViking/pull/9325)）。新增 File → SQLite 离线迁移工具 `scripts/maintenance/meta_store`，保留原数据、API Key 与已有 OAuth 授权（[#9515](https://github.com/volcengine/OpenViking/pull/9515)）。
> - **ROOT 全量备份与恢复**：新增覆盖所有已注册账号的全量备份与恢复，包含身份与分组、账号配置、内容、向量、ACL、冻结文件策略、MCP 注册信息与 Live Context 绑定，不包含部署配置和 API Key。HTTP 接口为 `POST /api/v1/admin/full-backup`、`POST /api/v1/admin/full-restore` 与 `POST /api/v1/admin/full-restore/upload`，提交后返回 HTTP `202` 和 `task_id`，产物沿用 `/api/v1/pack/download/{task_id}` 系列接口下载；CLI 为 `ov backup --full --sudo` 与 `ov restore <source> --full --sudo`，恢复源支持目录、`full-dump.json` 或 ZIP/ZIP64 `.ovpack`。全量恢复要求本地 VikingFS 与独占工作区进程锁，执行期间需停止其他写入方；全量转储默认不限总大小与文件数，可通过 `pack.full_dump_max_bytes` / `pack.full_dump_max_files` 设置上限；Python / Go / TypeScript SDK 仍只提供账号级备份恢复（[#9285](https://github.com/volcengine/OpenViking/pull/9285)、[#9348](https://github.com/volcengine/OpenViking/pull/9348)、[#9457](https://github.com/volcengine/OpenViking/pull/9457)、[#9464](https://github.com/volcengine/OpenViking/pull/9464)、[#9489](https://github.com/volcengine/OpenViking/pull/9489)、[#9535](https://github.com/volcengine/OpenViking/pull/9535)、[#9544](https://github.com/volcengine/OpenViking/pull/9544)、[#9546](https://github.com/volcengine/OpenViking/pull/9546)、[#9549](https://github.com/volcengine/OpenViking/pull/9549)、[#9550](https://github.com/volcengine/OpenViking/pull/9550)）。OVPack 向量快照恢复改为每批 10 条调用 `upsert_many`，减少网络往返（[#9407](https://github.com/volcengine/OpenViking/pull/9407)）。
> - **检索与 Grep**：`find` / `search` 结果新增可为空的 `size` 字段（HTTP、Python、Go / TypeScript SDK 与 MCP 输出），大小来自索引元数据，检索时无需额外读取文件；存量记录在非强制 reindex 后回填，未知大小返回 `null`（[#9340](https://github.com/volcengine/OpenViking/pull/9340)）。支持账号级 `viking://system/strategy/search/context_quotas.json`，按 `purpose` 声明内置分类桶与自定义 URI 桶的检索配额，请求级 `quotas` 仍优先，ADMIN 可写入该目录（[#9349](https://github.com/volcengine/OpenViking/pull/9349)）。`ov grep` 新增 `-l` / `--files-with-matches`，HTTP 接口与 Python SDK 对应新增 `files_with_matches`，只返回去重后的匹配文件 URI，并统一 CLI 帮助与文档中的输出参数分组（[#9540](https://github.com/volcengine/OpenViking/pull/9540)）。
> …

### [cli@0.5.6](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.6)
<sub>2026-12-14 · 7d ago</sub>

> _No notes._

### [python-sdk@0.1.24](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.24)
<sub>2026-12-14 · 7d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(config): preserve unset pgvector fields during resolution (#9671)](https://github.com/volcengine/OpenViking/commit/0b0884516ef171862557c409c6e87723ee2672b8) | xixi-box |
| 2026-12-21 | [fix(privacy): take the credential revision lock under the caller's le…](https://github.com/volcengine/OpenViking/commit/e0e18f8ba3c839fdc3d4312c8f07986945cf8604) | jermen |
| 2026-12-21 | [fix(parse): 折叠本地 PDF 解析中的 CJK 部首码点为常用汉字 (#9662)](https://github.com/volcengine/OpenViking/commit/8fc248b8392e647b2ab5cf4efacdd8237e1d575f) | qin-ptr |
| 2026-12-21 | [fix(memory): include the parser error in JSON extraction format retri…](https://github.com/volcengine/OpenViking/commit/b5e1859ab36cae02f44ddd75c6ede9ac4892485c) | Tong-bit-art |
| 2026-12-21 | [refactor(session): 清理 Session 死代码、同步包装并移出 compile 整理器 (#9668)](https://github.com/volcengine/OpenViking/commit/c4f7590fbd2cc52b6fd3ee4201977d37c7843574) | qin-ctx |
| 2026-12-21 | [fix(plugins): probe and scope legacy peer recall under actor scope (#…](https://github.com/volcengine/OpenViking/commit/c188ad71c27e755c1a662213a910faf65b4bdb4e) | wycocoyu |
| 2026-12-21 | [perf!: 优化 Snapshot 与 Admin 链路 I/O 并移除 /stats/memories (#9657)](https://github.com/volcengine/OpenViking/commit/b47ac586145e25eb6cf17eae5f3b17fc6d380927) | qin-ctx |
| 2026-12-21 | [feat(models): 为离线记忆与训练接入 AIMD (#9649)](https://github.com/volcengine/OpenViking/commit/9acbe91813c1e13a734cfd6352e18277a0a29423) | zhoujh01 |
| 2026-12-21 | [docs: add QwenPaw integration guide for OpenViking (#9629)](https://github.com/volcengine/OpenViking/commit/99eb6de62c972f9c40e7adb369b19e3cd2202f2b) | xypang33-sketch |
| 2026-12-21 | [fix(parse): 用单遍括号扫描替换 Markdown 相对链接正则 (#9656)](https://github.com/volcengine/OpenViking/commit/e6566bf071ce74a5d8ee99e962a36851b80d8b1b) | qin-ptr |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
