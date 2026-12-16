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
| ⭐ **Stars** | 163.1k |
| 🍴 **Forks** | 25.8k |
| 🐞 **Open issues + PRs** | [1.6k](https://github.com/langgenius/dify/issues) |
| 💻 **Languages** | Python 58% · TypeScript 39% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `ai` `gpt` `llm` `openai` `python` `agent` `nextjs` `workflow` `genai` `automation` `low-code` `mcp` `no-code` `agentic-ai` `agentic-framework` `agentic-workflow` `claude` `skills` `deepseek` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-04-12 |
| 📦 **Latest release** | [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 777.4 MB |
| 🌐 **Website** | https://dify.ai |

## 📦 Recent releases

### [1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0) — v1.21.0
<sub>2026-12-11 · 4d ago</sub>

> **Dify 1.21.0 opens your workspace to personal agents, external A2A agents, and tighter Agent guardrails.** Connect MCP hosts directly to Dify's OpenAPI endpoints, export app and Agent logs as CSV, and control Chatflow Agent sessions and per-tool call limits. Opt-in deployments can also try **External Agents (BYOA)** to orchestrate A2A agents inside workflows.
> [Breaking Changes](#user-content-breaking-changes) · [New Features](#user-content-new-features) · [Improvements](#user-content-improvements) · [Security Enhancements & Bug Fixes](#user-content-security-enhancements--bug-fixes) · [Configuration and Integration Changes](#user-content-configuration-and-integration-changes) · [Database Migrations](#user-content-database-migrations) · [Upgrade Guide](#user-content-upgrade-guide)
> <h2 id="breaking-changes">Breaking Changes</h2>
> > [!WARNING]
> > Review these breaking changes before upgrading to **1.21.0**.
> >
> …

### [1.20.0](https://github.com/langgenius/dify/releases/tag/1.20.0) — v1.20.0
<sub>2026-11-18 · 27d ago</sub>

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
| 2026-12-15 | [chore(lint): remove react/memo-dependencies oxlint suppressions (#48627)](https://github.com/langgenius/dify/commit/2e18831f9cd8c09aa7dab2fb99175fc258218211) | hyoban |
| 2026-12-15 | [test(api): bring the workflow trace tests under strict pyrefly (#46393)](https://github.com/langgenius/dify/commit/d87373db8863134c50a1b60fedd830fd7b872436) | MindOfqc |
| 2026-12-15 | [chore(lint): clear react/memo-dependencies suppressions in app/compon…](https://github.com/langgenius/dify/commit/95a3681a4ca185f6ed9af81a2958e761b6d91931) | hyoban |
| 2026-12-15 | [refactor(dify-ui,web,dify-ui-docs): unify component size props to sm/…](https://github.com/langgenius/dify/commit/0e4c3d08f850ae0dcbeee179461750258664b8be) | lyzno1 |
| 2026-12-15 | [fix(dify-ui): omit redundant default type="button" on Base UI button …](https://github.com/langgenius/dify/commit/e71979bfe7d9b011218efef5225b73cb042a8478) | lyzno1 |
| 2026-12-15 | [chore(lint): clear react/memo-dependencies suppressions in app/compon…](https://github.com/langgenius/dify/commit/c904bb1e4e05a7b4ffd99e5fd4b527b4aa6b4435) | hyoban |
| 2026-12-15 | [fix(ci): run web tests when the console plan-limit message sources ch…](https://github.com/langgenius/dify/commit/1a6d7d4b63c6115c70e1983165d8077b60538bef) | hyoban |
| 2026-12-15 | [refactor(agent): reuse Agent and App lookups and map HTTP errors in c…](https://github.com/langgenius/dify/commit/658a675ea6f44480ff6f88962f495660bd3bd661) | hjlarry |
| 2026-12-15 | [fix(web): prevent prompt edits from disappearing during reconnects (#…](https://github.com/langgenius/dify/commit/6ed2b124eeab3ff6eb317ec17edc893d2498073a) | WTW0313 |
| 2026-12-15 | [refactor(agent): isolate workspace skill reads for configuration and …](https://github.com/langgenius/dify/commit/d078687376e70eee997048f565a8a7d38ca5912e) | hjlarry |

[See all commits ↗](https://github.com/langgenius/dify/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langgenius/dify.git
```
