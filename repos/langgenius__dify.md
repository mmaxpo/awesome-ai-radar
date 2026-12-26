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
| ⭐ **Stars** | 163.7k |
| 🍴 **Forks** | 26.0k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/langgenius/dify/issues) |
| 💻 **Languages** | Python 57% · TypeScript 40% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `gpt` `llm` `openai` `python` `agent` `workflow` `genai` `automation` `low-code` `mcp` `no-code` `agentic-ai` `agentic-framework` `agentic-workflow` `claude` `skills` `deepseek` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-04-12 |
| 📦 **Latest release** | [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 843.6 MB |
| 🌐 **Website** | https://dify.ai |

## 📦 Recent releases

### [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — v1.21.1
<sub>2026-12-25 · yesterday</sub>

> **Dify 1.21.1 lets you build and test apps from Claude Code or Codex and choose what each connected MCP agent can access.** Point and Talk turns a spoken or typed request into edits on your workflow canvas. Studio opens faster, and long-running Celery workers get a fix for a Redis memory leak. If you run a rolling deployment, review the worker upgrade order before you start.
> [Breaking Changes](#user-content-breaking-changes) · [New Features](#user-content-new-features) · [Improvements](#user-content-improvements) · [Security Enhancements & Bug Fixes](#user-content-security-enhancements--bug-fixes) · [Configuration & Deployment Changes](#user-content-configuration--deployment-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> <h2 id="breaking-changes">Breaking Changes</h2>
> > [!WARNING]
> > **Upgrade workflow resume workers first and roll them back last.** Graphon 0.10.0 reads older reply checkpoints and writes v4 when a run pauses. Workers on 1.21.0 cannot read v4. Drain old consumers before any upgraded component can save a pause. See the [rollout and rollback steps](#user-content-upgrade-guide). (#48066)
> * **Custom Web deployments need a new build and start command.** Dify Web now runs as a Vite single-page app with React Router v8 and a Hono server. Replace Next.js or vinext launch scripts with `pnpm -C web run build` and `pnpm -C web run start`. Keep your `NEXT_PUBLIC_*` settings, including `NEXT_PUBLIC_BASE_PATH`. The production server reads `.env*` values literally, so resolve `${VAR}` references before deployment. The official Web image handles the new entry point. (#49098)
> …

### [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — v1.21.0
<sub>2026-12-11 · 15d ago</sub>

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
| 2026-12-26 | [feat(dify-ui,dify-ui-docs,web): add CSPProvider and wire runtime CSP …](https://github.com/langgenius/dify/commit/e7a3b7b91235e24366a96a626ffb5d72998fb747) | lyzno1 |
| 2026-12-26 | [refactor(web): unify IconPickerTrigger affordance and migrate all cal…](https://github.com/langgenius/dify/commit/0d8941b0ea60a137e60384d936a7010c4fd94488) | lyzno1 |
| 2026-12-26 | [ci(web): shard browser tests across 3 runners (#49608)](https://github.com/langgenius/dify/commit/6c17473eff776ce0f6cfbe4ea40b3fc61be973ec) | lyzno1 |
| 2026-12-26 | [perf(web): speed up 12 slow unit specs (batch 3) (#49609)](https://github.com/langgenius/dify/commit/e9a28be857e880f0f2b2e97bc1fa0803d44e2da0) | lyzno1 |
| 2026-12-26 | [perf(web): speed up slowest unit specs (batch 2) and migrate 8 pure s…](https://github.com/langgenius/dify/commit/40e4bec5fe6381d6dbd1f3871e48404c6810f9b0) | lyzno1 |
| 2026-12-26 | [perf(web): skip non-JS V8 coverage parsing and redundant browser rese…](https://github.com/langgenius/dify/commit/5e5580a960042509049d7c8596a0be25a04ec6c0) | lyzno1 |
| 2026-12-26 | [perf(web): remove unnecessary timer and suspense waits in slow browse…](https://github.com/langgenius/dify/commit/83d00dbec98c7e60f1555401fac21cfc6fdbb621) | lyzno1 |
| 2026-12-26 | [perf(web): eliminate decorative grid DOM bloat and real timer waits i…](https://github.com/langgenius/dify/commit/0779abdac9c7658305f71cbddecc71f9990af6da) | lyzno1 |
| 2026-12-26 | [perf(web): decouple workflow test providers from console service (#49…](https://github.com/langgenius/dify/commit/5be3ff4cff920e78d9408fecb30b2f8f545d6a7e) | lyzno1 |
| 2026-12-26 | [perf(web): decouple shared utils and i18n hooks from console service …](https://github.com/langgenius/dify/commit/c9fd988bbbdd30a5d95d7ffd464287759afbcf05) | lyzno1 |

[See all commits ↗](https://github.com/langgenius/dify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langgenius/dify.git
```
