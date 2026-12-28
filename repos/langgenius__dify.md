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
| ⭐ **Stars** | 163.9k |
| 🍴 **Forks** | 26.0k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/langgenius/dify/issues) |
| 💻 **Languages** | Python 57% · TypeScript 41% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `gpt` `llm` `openai` `python` `agent` `workflow` `genai` `automation` `low-code` `mcp` `no-code` `agentic-ai` `agentic-framework` `agentic-workflow` `claude` `skills` `deepseek` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-04-12 |
| 📦 **Latest release** | [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 850.4 MB |
| 🌐 **Website** | https://dify.ai |

## 📦 Recent releases

### [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) — v1.21.1
<sub>2026-12-25 · 3d ago</sub>

> **Dify 1.21.1 lets you build and test apps from Claude Code or Codex and choose what each connected MCP agent can access.** Point and Talk turns a spoken or typed request into edits on your workflow canvas. Studio opens faster, and long-running Celery workers get a fix for a Redis memory leak. If you run a rolling deployment, review the worker upgrade order before you start.
> [Breaking Changes](#user-content-breaking-changes) · [New Features](#user-content-new-features) · [Improvements](#user-content-improvements) · [Security Enhancements & Bug Fixes](#user-content-security-enhancements--bug-fixes) · [Configuration & Deployment Changes](#user-content-configuration--deployment-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> <h2 id="breaking-changes">Breaking Changes</h2>
> > [!WARNING]
> > **Upgrade workflow resume workers first and roll them back last.** Graphon 0.10.0 reads older reply checkpoints and writes v4 when a run pauses. Workers on 1.21.0 cannot read v4. Drain old consumers before any upgraded component can save a pause. See the [rollout and rollback steps](#user-content-upgrade-guide). (#48066)
> * **Custom Web deployments need a new build and start command.** Dify Web now runs as a Vite single-page app with React Router v8 and a Hono server. Replace Next.js or vinext launch scripts with `pnpm -C web run build` and `pnpm -C web run start`. Keep your `NEXT_PUBLIC_*` settings, including `NEXT_PUBLIC_BASE_PATH`. The production server reads `.env*` values literally, so resolve `${VAR}` references before deployment. The official Web image handles the new entry point. (#49098)
> …

### [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — v1.21.0
<sub>2026-12-11 · 17d ago</sub>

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
| 2026-12-28 | [docs(web): note React Compiler is enabled in web/AGENTS.md (#49782)](https://github.com/langgenius/dify/commit/d37a0064d11d5fb757db547f48146ba9ab045bdd) | hyoban |
| 2026-12-28 | [fix: seek to the bookmarked page in long agent conversations (#49749)](https://github.com/langgenius/dify/commit/cbacad7eef6caa861dda6292dd8825c17563e0f8) | iamjoel |
| 2026-12-28 | [test(api): isolate archive deletion audit logs from ambient context (…](https://github.com/langgenius/dify/commit/cb3a4801cae02ca002fd4e4e473edfb03d96d98b) | hyoban |
| 2026-12-28 | [refactor(api): default bundle archive maintenance to the shared sessi…](https://github.com/langgenius/dify/commit/863a110aed394e89222a9daaa12ac3930249803a) | Mattenhaim |
| 2026-12-28 | [refactor(api): construct connection projection models directly (#49770)](https://github.com/langgenius/dify/commit/bd28300a55a70e15e57313646a34cdb54daf4983) | helo060228 |
| 2026-12-28 | [feat(observability): align API and workflow request/trace correlation…](https://github.com/langgenius/dify/commit/8bde963ed1ffe653c04fcbc980f53e8fb5c87487) | zyssyz123 |
| 2026-12-28 | [chore(web): ban direct sessionStorage access in lint (#49757)](https://github.com/langgenius/dify/commit/59bbccaa06b23ffe56217a00dce158bc640de818) | lyzno1 |
| 2026-12-28 | [fix(agent): treat final-answer action variants consistently with is_f…](https://github.com/langgenius/dify/commit/3adc39e7bc5bf46a8c86472f57eb6fbb207c866d) | xiaodu55 |
| 2026-12-28 | [ci: remove E2E GitHub API polling and switch paths-filter to git diff…](https://github.com/langgenius/dify/commit/0d37103769fdbc9e1baddb34425dcb271a126ff0) | hyoban |
| 2026-12-28 | [refactor(api): construct KnowledgeFsBinding directly from AgentKnowle…](https://github.com/langgenius/dify/commit/5599cbbd63e8a0a26472cce0b123d2636f077f47) | helo060228 |

[See all commits ↗](https://github.com/langgenius/dify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langgenius/dify.git
```
