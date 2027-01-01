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
| ⭐ **Stars** | 164.1k |
| 🍴 **Forks** | 26.1k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/langgenius/dify/issues) |
| 💻 **Languages** | Python 57% · TypeScript 40% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `gpt` `llm` `openai` `python` `agent` `workflow` `genai` `automation` `low-code` `mcp` `no-code` `agentic-ai` `agentic-framework` `agentic-workflow` `claude` `skills` `deepseek` |
| 🕒 **Last activity** | 2026-12-31 (yesterday) |
| 📅 **Created** | 2023-04-12 |
| 📦 **Latest release** | [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 853.6 MB |
| 🌐 **Website** | https://dify.ai |

## 📦 Recent releases

### [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — v1.21.1
<sub>2026-12-25 · 7d ago</sub>

> **Dify 1.21.1 lets you build and test apps from Claude Code or Codex and choose what each connected MCP agent can access.** Point and Talk turns a spoken or typed request into edits on your workflow canvas. Studio opens faster, and long-running Celery workers get a fix for a Redis memory leak. If you run a rolling deployment, review the worker upgrade order before you start.
> [Breaking Changes](#user-content-breaking-changes) · [New Features](#user-content-new-features) · [Improvements](#user-content-improvements) · [Security Enhancements & Bug Fixes](#user-content-security-enhancements--bug-fixes) · [Configuration & Deployment Changes](#user-content-configuration--deployment-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> <h2 id="breaking-changes">Breaking Changes</h2>
> > [!WARNING]
> > **Upgrade workflow resume workers first and roll them back last.** Graphon 0.10.0 reads older reply checkpoints and writes v4 when a run pauses. Workers on 1.21.0 cannot read v4. Drain old consumers before any upgraded component can save a pause. See the [rollout and rollback steps](#user-content-upgrade-guide). (#48066)
> * **Custom Web deployments need a new build and start command.** Dify Web now runs as a Vite single-page app with React Router v8 and a Hono server. Replace Next.js or vinext launch scripts with `pnpm -C web run build` and `pnpm -C web run start`. Keep your `NEXT_PUBLIC_*` settings, including `NEXT_PUBLIC_BASE_PATH`. The production server reads `.env*` values literally, so resolve `${VAR}` references before deployment. The official Web image handles the new entry point. (#49098)
> …

### [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — v1.21.0
<sub>2026-12-11 · 21d ago</sub>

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
<sub>2026-10-23 · 2mo ago</sub>

> Dify 1.18.0 brings **Agents that route workflows**, **portable app packages**, **deeper visibility into nested workflow runs**, and the opt-in **Agent Knowledge Base** experience. OpenAPI and the new difyctl expand how you build and manage apps from the command line.
> > [!IMPORTANT]
> > **Read the upgrade guide below before deploying.** Upgrade the API, workers, Agent Backend, and Agent runtime images together. Local Agent sandboxes require a non-empty authentication token, and Agent Backend uses a new run protocol. Source installations require Python 3.13. Install the new difyctl client and sign in again. Preserve your existing `PASSWORD_PEPPER` configuration.
> **Release highlights**
> **Agents that choose the next step**
> Let an Agent decide which workflow branch to take. Enable **Output Routes**, give each route a selection condition, and connect it to the next step—such as resolving a request directly or handing it to a specialist. The read-only `switch` output exposes the chosen route. (#42599)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [refactor(api): inject session maker into app workflow cleanup (#49802)](https://github.com/langgenius/dify/commit/fb80c51c13c98d4cfe8633a3cfaa1cd8967867dc) | Mattenhaim |
| 2026-12-30 | [test(tools): remove object.__new__ in test_tool_manager.py (#49912)](https://github.com/langgenius/dify/commit/fe362b76eb74023b5cbc5374dd74b17e13fc320f) | ejajmahmud |
| 2026-12-30 | [refactor(web): remove duplicated copies of stored state (#49926)](https://github.com/langgenius/dify/commit/c0deb5e06a5d8a16726c1a2f78e796f87d83c162) | lyzno1 |
| 2026-12-30 | [fix(deps): upgrade pypdf to 7.2.0 for API and Agent (#49928)](https://github.com/langgenius/dify/commit/6c8ed18900356c0f7f846d6f7f5a0da7dd1c6dc5) | xhdnoah |
| 2026-12-30 | [perf: index workflow_app_logs on (tenant_id, app_id, created_at) for …](https://github.com/langgenius/dify/commit/bbf1073c592f04006d3bf32840edeea632e77724) | Theysua |
| 2026-12-30 | [fix(api): prevent SSRF proxy tunnel slot leak, unbounded pool timeout…](https://github.com/langgenius/dify/commit/75f8ec8ab6fbc3e1c32e477d582be1becfddf5f9) | QuantumGhost |
| 2026-12-30 | [refactor(web): give the resize handle one design and contract (#49916)](https://github.com/langgenius/dify/commit/b55c8e4a1cbc7258623d5fb82d19dad4d4b5b355) | lyzno1 |
| 2026-12-30 | [refactor(web): read workflow layout preferences directly from storage…](https://github.com/langgenius/dify/commit/abab6e31d2589f4ee7a0790d64f83bfc4f863b24) | lyzno1 |
| 2026-12-30 | [fix(agent): enforce 255-char identity validation and handle PostgreSQ…](https://github.com/langgenius/dify/commit/be5df301c6be4e04a10ba2d0c5cb0d37342d9e7c) | zyssyz123 |
| 2026-12-30 | [test(tools): construct PluginToolProviderController via __init__ in t…](https://github.com/langgenius/dify/commit/964d806d36abc8f086858af1cb259eb012b2cee0) | jdabid |

[See all commits ↗](https://github.com/langgenius/dify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langgenius/dify.git
```
