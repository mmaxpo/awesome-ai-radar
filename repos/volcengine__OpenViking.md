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
| ⭐ **Stars** | 43.8k |
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 53% · TypeScript 26% · Rust 9% · JavaScript 4% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [cli@0.5.6](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.6) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 464.3 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [cli@0.5.6](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.6)
<sub>2026-12-14 · 2d ago</sub>

> _No notes._

### [python-sdk@0.1.24](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.24)
<sub>2026-12-14 · 3d ago</sub>

> _No notes._

### [v0.5.9](https://github.com/volcengine/OpenViking/releases/tag/v0.5.9)
<sub>2026-12-14 · 3d ago</sub>

> **中文**
> **主要更新**
> - **基于时间戳版本的条件写入（CAS）**：`GET /api/v1/content/read` 新增 `with_meta=true`（CLI 为 `ov read --with-meta`，Python / Go / TypeScript SDK 同步支持），返回文件的毫秒级 `meta.timestamp_version`；`POST /api/v1/content/write` 和 `batch_write` 新增 `expected_timestamp_version`，在写锁内重检最新元数据，不匹配或文件缺失时返回 HTTP `409 CONFLICT`（`conflict_type="timestamp_version_mismatch"`）（[#9075](https://github.com/volcengine/OpenViking/pull/9075)、[#9097](https://github.com/volcengine/OpenViking/pull/9097)）。
> - **读取文件自身的索引摘要**：`GET /api/v1/content/abstract`、`ov abstract` 及各 SDK 现在对文件 URI 直接返回该文件 L2 向量记录上的 `abstract`（不再回退到父目录 `.abstract.md`），便于按文件轻量查看索引摘要；文件无 L2 记录时返回 `404 NOT_FOUND`（[#9247](https://github.com/volcengine/OpenViking/pull/9247)）。
> - **适配器全文 Grep、严格模式、结果提示与文件大小**：支持自定义存储适配器声明全文索引 Grep 能力，新增 `grep.engine="fulltext"` 配置；`POST /api/v1/search/grep`、MCP `grep`、`ov grep` 与 Python SDK 新增 `strict=true` 绕过全文索引候选直接扫描文件系统；走索引候选路径时响应附带 `search_mode` 和 `notice` 提示（[#8856](https://github.com/volcengine/OpenViking/pull/8856)）；Grep 匹配结果同时返回完整文件大小并在客户端展示（[#9269](https://github.com/volcengine/OpenViking/pull/9269)）。
> - **离线模型队列与 AIMD 限流恢复**：离线 VLM / Embedding 调用按模型资源共享队列，引入基于 AIMD 的自适应并发与限流恢复、凭证切换重入队及语义进度断点续传，并新增按模型类型区分的 AIMD 窗口与 Token 审计指标（[#9098](https://github.com/volcengine/OpenViking/pull/9098)、[#9331](https://github.com/volcengine/OpenViking/pull/9331)）。
> …

### [openviking-superagent-windows@0.5.8-final-preview.1-windows-preview-04469169e758](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.5.8-final-preview.1-windows-preview-04469169e758) — OpenViking SuperAgent Windows preview 0.5.8-final-preview.1-windows-preview-0446… _(pre-release)_
<sub>2026-12-10 · 7d ago</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.5.8-final-preview.1` from 04469169e75833aecf203b3d2ff1fc930f965c91.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.5.8-final-preview.1` release.
> …

### [openviking-superagent@0.5.8-final-preview.1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.8-final-preview.1) — OpenViking SuperAgent 0.5.8-final-preview.1 _(pre-release)_
<sub>2026-12-10 · 7d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.8-final-preview.1/install.sh | sh -s -- --version 0.5.8-final-preview.1
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [refactor(task): split store backends and clean legacy config (#9517)](https://github.com/volcengine/OpenViking/commit/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524) | MaojiaSheng |
| 2026-12-17 | [fix(ragfs): preserve NotFound during LocalFS removal (#9496)](https://github.com/volcengine/OpenViking/commit/b10795dcaeda8d179a1e2373672c29b366b4addd) | chuanbao666 |
| 2026-12-17 | [refactor(service): group modules by feature (#9501)](https://github.com/volcengine/OpenViking/commit/492ac1439af7b0efd2b3cff2d0e82cf53854d112) | MaojiaSheng |
| 2026-12-17 | [fix(parse): 图片 URI 重写复用 markdown_safe_viking_uri (#9492)](https://github.com/volcengine/OpenViking/commit/950062704c35de907c6acb819c0653115dd2b92a) | qin-ptr |
| 2026-12-17 | [fix(ovpack): remove default full dump size and count limits (#9489)](https://github.com/volcengine/OpenViking/commit/ac8316acec89a232b3e4e95f9fb94944915b865d) | zhanglistar |
| 2026-12-17 | [fix(parse): 回退图片 URI 编码并统一入库侧空格转下划线 (#9487)](https://github.com/volcengine/OpenViking/commit/35b7b294f0840753f2913bfdf39d16dc05feb550) | qin-ctx |
| 2026-12-17 | [docs: document 429 rate-limit backoff (#9485)](https://github.com/volcengine/OpenViking/commit/5c3324f9bd5ba86b7e3160ace9f7c80c6687df53) | MaojiaSheng |
| 2026-12-17 | [fix(docs): scale CodeBuddy icon within agent connect canvas (#9486)](https://github.com/volcengine/OpenViking/commit/59bb467f412a851367f69734ca9c6645e256bef2) | zhouliangyi-dance |
| 2026-12-17 | [feat(dsh-plugin): support per-session privacy policy (normal, read-on…](https://github.com/volcengine/OpenViking/commit/e5612e818ee2eafaf4b8d2580104f547285ec1bc) | gallonp |
| 2026-12-17 | [feat(compile): add run retention and snapshot cleanup (#9078)](https://github.com/volcengine/OpenViking/commit/73ff6c8e266851080995050b9a967e06a366fcd7) | fujiajie666 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
