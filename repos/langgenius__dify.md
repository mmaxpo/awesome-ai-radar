# langgenius/dify

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/langgenius/dify)

> Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Build agentic workflows and RAG apps, self-hostable |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 163.4k |
| 🍴 **Forks** | 25.9k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/langgenius/dify/issues) |
| 💻 **Languages** | Python 58% · TypeScript 39% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `gpt` `llm` `openai` `python` `agent` `nextjs` `workflow` `genai` `automation` `low-code` `mcp` `no-code` `agentic-ai` `agentic-framework` `agentic-workflow` `claude` `skills` `deepseek` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-04-12 |
| 📦 **Latest release** | [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 806.2 MB |
| 🌐 **Website** | https://dify.ai |

## 📦 Recent releases

### [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — v1.21.0
<sub>2026-12-11 · 9d ago</sub>

> **Dify 1.21.0 opens your workspace to personal agents, external A2A agents, and tighter Agent guardrails.** Connect MCP hosts directly to Dify's OpenAPI endpoints, export app and Agent logs as CSV, and control Chatflow Agent sessions and per-tool call limits. Opt-in deployments can also try **External Agents (BYOA)** to orchestrate A2A agents inside workflows.
> [Breaking Changes](#user-content-breaking-changes) · [New Features](#user-content-new-features) · [Improvements](#user-content-improvements) · [Security Enhancements & Bug Fixes](#user-content-security-enhancements--bug-fixes) · [Configuration and Integration Changes](#user-content-configuration-and-integration-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> <h2 id="breaking-changes">Breaking Changes</h2>
> > [!WARNING]
> > Review these breaking changes before upgrading to **1.21.0**.
> >
> …

### [1.20.0](https://github.com/langgenius/dify/releases/tag/1.20.0) — v1.20.0
<sub>2026-11-18 · 1mo ago</sub>

> **Dify 1.20.0 keeps your traces flowing and your knowledge bases safer.** Export traces to any OpenTelemetry collector, keep Langfuse working after its legacy ingestion endpoint retirement, and scan uploaded knowledge files for malware before they are indexed. Chatflows can show Agent tool activity as it happens, and personal access tokens let scripts and agents call the Dify OpenAPI on your behalf. The bundled plugin daemon is upgraded to **0.6.15-local**.
> [New Features](#user-content-new-features) · [Configuration and Integration Changes](#user-content-configuration-and-integration-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> **New Features**
> **New HITL: bring approvals into your team's messaging tools**
> **Integrate human review into your workflows via email and the messaging tools your team already uses.** New HITL introduces shared channels, centralized contacts, notification templates, and verified approval forms—allowing your team to configure recipients once and reuse them across Human Input nodes, and is now enabled by default (`NEXT_PUBLIC_ENABLE_HITL_IM=true`). (#44864, #45945)
> * **Reach approvers where they work.** Configure email and an IM platform—**Slack, Feishu/Lark, Microsoft Teams, DingTalk, or WeCom**—to deliver workflow review requests through your team's existing channels.
> …

### [1.19.0](https://github.com/langgenius/dify/releases/tag/1.19.0) — v1.19.0 - Trace Your Workflows, Layer by Layer
<sub>2026-11-04 · 1mo ago</sub>

> **Dify 1.19.0 brings nested workflow tracing to your observability tools.** Follow a workflow into the Workflow Tools it calls, inspect the steps inside each invocation, and keep the LLM context alongside the execution tree.
> This release also makes Workflow Tools portable with App packages, adds Skill Hub automation, and makes Agent files easier to upload and preview. The bundled plugin daemon is upgraded to **0.6.14-local**.
> [Release highlights](#user-content-release-highlights) · [Upgrade guide](#user-content-upgrade-guide) · [Detailed changes](#user-content-detailed-changes)
> <a id="release-highlights"></a>
> **Release highlights**
> **Nested workflow tracing**
> …

### [1.18.0](https://github.com/langgenius/dify/releases/tag/1.18.0) — v1.18.0 — Smarter Agent Routing, Portable Apps, Deeper Workflow Visibility
<sub>2026-10-23 · 1mo ago</sub>

> Dify 1.18.0 brings **Agents that route workflows**, **portable app packages**, **deeper visibility into nested workflow runs**, and the opt-in **Agent Knowledge Base** experience. OpenAPI and the new difyctl expand how you build and manage apps from the command line.
> > [!IMPORTANT]
> > **Read the upgrade guide below before deploying.** Upgrade the API, workers, Agent Backend, and Agent runtime images together. Local Agent sandboxes require a non-empty authentication token, and Agent Backend uses a new run protocol. Source installations require Python 3.13. Install the new difyctl client and sign in again. Preserve your existing `PASSWORD_PEPPER` configuration.
> **Release highlights**
> **Agents that choose the next step**
> Let an Agent decide which workflow branch to take. Enable **Output Routes**, give each route a selection condition, and connect it to the next step—such as resolving a request directly or handing it to a specialist. The read-only `switch` output exposes the chosen route. (#42599)
> …

### [1.17.1](https://github.com/langgenius/dify/releases/tag/1.17.1) — v1.17.1 - Bug Fixes and Improvements
<sub>2026-09-10 · 3mo ago</sub>

> > [!WARNING]
> > **Self-hosted deployments using the bundled Weaviate must complete a manual, staged upgrade before starting 1.17.1.** The bundled Weaviate server moves from `1.27.0` to `1.39.2` — 12 minor versions — and skipping minors **is unsupported**. Pulling and restarting can silently and permanently break vector search. See Upgrade Guide below. Fresh deployments, external Weaviate, and other vector stores are unaffected.
> **New Features**
> **Dataset-Scoped Knowledge Base API Keys**
> - Knowledge base service-API keys were scoped to the whole workspace: one key could read and write every knowledge base in the tenant, so giving an integration access to a single knowledge base meant giving it access to all of them. Keys can now be bound to specific knowledge bases from the knowledge base's API access panel, with a workspace / this-knowledge-base scope selector at creation time. A bound key returns `403` for any other dataset — both documents and retrieval — and for endpoints that carry no dataset ID, such as list-all. Existing keys are unbound and keep their workspace-wide behavior, so nothing changes when you upgrade. (#37569)
> **Keyboard Movement for Workflow Nodes and Comments**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [fix(web): compose TestApiContent with createSheetHandle to restore fi…](https://github.com/langgenius/dify/commit/dc1f8e6b454dbca3cc0fb883c47e30d6bac6c36d) | lyzno1 |
| 2026-12-20 | [docs(dify-ui-docs): remove Drawer non-modal demo that duplicates Shee…](https://github.com/langgenius/dify/commit/e312d72f48cef119c1af985b1e350506447623fe) | lyzno1 |
| 2026-12-20 | [feat(dify-ui): improve Drawer motion, overscroll bleed, safe area, an…](https://github.com/langgenius/dify/commit/9ca9bd1277cac1505d9dc440c18c6ab3eaa1d92e) | lyzno1 |
| 2026-12-20 | [fix(api): unpin Debian Bookworm system library versions in Dockerfile…](https://github.com/langgenius/dify/commit/4947b3dbca07675002d3b979d512021aad0a685f) | lyzno1 |
| 2026-12-20 | [fix(web): add DrawerTitle and RTL swipe direction to mobile nav drawe…](https://github.com/langgenius/dify/commit/23f3720237f8d4ddd8a7f8b1a8f470d74137819c) | lyzno1 |
| 2026-12-20 | [docs(dify-ui): drop product screens and brand names from docs demos (…](https://github.com/langgenius/dify/commit/ae8bcbeabcf63a213c93938550ae559ddf078b60) | lyzno1 |
| 2026-12-20 | [fix(e2e): switch default stable chat model from deprecated gpt-5-nano…](https://github.com/langgenius/dify/commit/4f66da1875a134a69fae516b10b563826f553ff3) | lyzno1 |
| 2026-12-20 | [refactor(web): migrate custom tool drawers to Sheet and ConfigCredent…](https://github.com/langgenius/dify/commit/ba76076c93c5d1fcf6cb2272889e95f7473270e8) | lyzno1 |
| 2026-12-20 | [refactor(web): migrate document segment drawers to Sheet and remove C…](https://github.com/langgenius/dify/commit/20b7848a3d62817ea68f5ec999f7e73c2c1091e2) | lyzno1 |
| 2026-12-20 | [refactor(web): migrate workflow log detail drawer to Sheet (#48986)](https://github.com/langgenius/dify/commit/182e4250ba4e3a5968fca9e178b28aac0c172eaa) | lyzno1 |

[See all commits ↗](https://github.com/langgenius/dify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langgenius/dify.git
```
