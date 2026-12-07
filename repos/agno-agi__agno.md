# agno-agi/agno

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/agno-agi/agno)

> The self-managing agent platform

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Fast framework for agents with memory, tools and teams |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 43.4k |
| 🍴 **Forks** | 6.4k |
| 🐞 **Open issues + PRs** | [2.0k](https://github.com/agno-agi/agno/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `developer-tools` `python` `agents` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 340.6 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1)
<sub>2026-12-07 · today</sub>

> **Changelog**
> **New Features**
> - **Proactive Super Agent:** `OSManager(proactive=True)` can post one actionable Company decision at a time to Slack, including proposed work, questions requiring a person, reviews, and failures. Checks prioritize decisions that can change an outcome now and avoid reposting the same decision. ([#12187](https://github.com/agno-agi/agno/pull/12187), [#12228](https://github.com/agno-agi/agno/pull/12228))
> - **Company Attention:** Tasks can explicitly ask a person a question while remaining `in_review`, and Company attention responses include how long each Task has waited. New typed attention items and counts cover proposed Projects, proposed Tasks, questions, reviews, and failures. ([#12189](https://github.com/agno-agi/agno/pull/12189), [#12214](https://github.com/agno-agi/agno/pull/12214))
> - **GitHub and Slack Goal Sources:** Company Goals can read GitHub issues and pull requests or recent threads from a Slack channel, allowing Routines to propose Tasks with source links and evidence hashes. ([#12188](https://github.com/agno-agi/agno/pull/12188), [#12190](https://github.com/agno-agi/agno/pull/12190))
> - **Editable and deploy-synced Goals:** `PATCH /company/sources/{source_id}` edits an existing Source without losing its identity or historical Task evidence. `Goal(sync_on_deploy=True)` reconciles explicitly declared Goal, Routine, and Source fields while preserving operator edits and reporting conflicts. ([#12213](https://github.com/agno-agi/agno/pull/12213), [#12217](https://github.com/agno-agi/agno/pull/12217))
> …

### [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0)
<sub>2026-12-02 · 5d ago</sub>

> **Changelog**
> **Breaking Changes**
> - **Company Product → Goal:** `/company/products` moves to `/company/goals`; request/response fields become `goal_id` and `objective`; tools, storage, permissions, and filesystem paths use Goal terminology. Python/config aliases such as `Product`, `products=`, and `products:*` remain, but old REST fields return 422 and stored components using Product tool names must be updated. ([#11852](https://github.com/agno-agi/agno/pull/11852))
> - **Authorization semantics:** token scopes now count alongside stored roles by default. Deployments that intend the role store to decide alone must set `Authorization(trust_token_scopes=False)`. Type-wide scopes such as `agents:run`, `teams:run`, and `teams:*:run` no longer cover Super Agent, Platform Builder, or Mini Agent; grant their explicit component scopes or use `PLATFORM` / `agent_os:admin`. ([#11866](https://github.com/agno-agi/agno/pull/11866), [#11868](https://github.com/agno-agi/agno/pull/11868), [#11991](https://github.com/agno-agi/agno/pull/11991))
> - **Company Task context:** executors no longer receive every Company wiki or Goal page automatically. Attach required pages, Tasks, files, or evidence explicitly, or include the context in the Task brief. ([#11922](https://github.com/agno-agi/agno/pull/11922), [#11925](https://github.com/agno-agi/agno/pull/11925))
> - **Routine auto-accept:** person-created Routines now enable automatic Task acceptance by default. Send `auto_accept=false` to preserve manual acceptance. Transition readers must tolerate move entries without `target`. ([#11923](https://github.com/agno-agi/agno/pull/11923))
> …

### [v3.2.1](https://github.com/agno-agi/agno/releases/tag/v3.2.1)
<sub>2026-11-17 · 19d ago</sub>

> **Changelog**
> **New Features:**
> - **Session Compactions**: `GET /sessions/{session_id}/compactions` lists a session's compactions on `SqliteDb` and `PostgresDb`, newest first, with how many messages each replaced and the token count before and after.
> - **Company Files**: A Task's files and the shared notes can now be read over the API with `GET /company/tasks/{task_id}/files` and `GET /company/notes`, each with a `/{path}` route to read one file. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/16_company_file_tree.py).
> **Improvements:**
> - **LinearTools, DiscordTools and ModelsLabTools**: Now take a `timeout` (default 30 seconds, 120 for ModelsLab) that applies to every request.
> …

### [v3.2.0](https://github.com/agno-agi/agno/releases/tag/v3.2.0)
<sub>2026-11-12 · 24d ago</sub>

> **Summary**
> Agno v3.2 makes Super Agent faster and more capable with direct tools, expands Company task governance and coordination, introduces database-backed AgentOS homepage metrics, upgrades A2A to the v1.0 protocol, updates the Slack interface to use the Bolt SDK and makes external agents first-class stored components.
> **Changelog**
> **Breaking changes**
> - **OS Manager defaults and validation:** `OSManager.tool_call_limit` now defaults to 24 (was 8), and `num_history_runs` defaults to 5 (was 7). AgentOS refuses startup when `OSManager(root=...)` is combined with custom tools named `read_file`, `list_files`, or `search_content`.
> - **A2A v1.0:** AgentOS and `A2AClient` now run on the official `a2a-sdk` 1.x, so upgrade the Agno server and client together. ([#10956](https://github.com/agno-agi/agno/pull/10956))
> …

### [v3.1.12](https://github.com/agno-agi/agno/releases/tag/v3.1.12)
<sub>2026-10-29 · 1mo ago</sub>

> **Changelog**
> **New Features:**
> - **Native Approvals for Harness Agents**: Claude's and Codex's own permission requests now reach the AgentOS approval UI. When the agent has a database, including one AgentOS supplies, a native request persists a PAUSED run that shows up in the existing chat and Approvals views, and Resolve plus Continue Run delivers the decision back to the same native execution without replaying the prompt. The harness's own policy decides when to ask — Claude keeps its `permission_mode` and explicit permission callbacks, Codex supports `approval_policy="on-request" | "untrusted" | "never"` alongside its existing SDK `auto_review` and `deny_all` modes — so there is no separate Agno setting to turn on. Decisions are validated against the exact action requested, with sync and async continuation, cancellation, expiry and storage-failure handling, and sandboxed agents keep this across Docker and AgentCore: capability negotiation, a decision RPC, fenced persistence, reattachment after an API-worker loss, separate approval-wait and execution budgets, and no replay after process loss. Note that a `CodexAgent` with no approval settings now runs under the native `on-request` policy, so a request that previously went nowhere pauses the run instead; `hitl_timeout` (default 900s) bounds how long it waits. See `cookbook/frameworks/human_in_the_loop/`.
> - **Initially Disabled Company Routines**: `Routine(enabled=False)` lets a template ship an inactive Routine that a user turns on later from the UI, with `True` still the default. Disabled Routines are created atomically, stay linked to their Product and visible in listings, are skipped by the scheduler, and keep the user's saved choice across restarts. The flag is honored in Python and YAML bootstrap, the setup and creation APIs, the sync and async Company Manager, and the Company tools. Duplicate create requests still return `409` and cannot enable an existing Routine, and the existing pause/resume endpoints enable it without recreating it. See `cookbook/05_agent_os/30_company/11_disabled_routine.py`.
> - **Headline Numbers on Charts**: `ChartTools.create_chart()` takes an optional preformatted `value` — a total or latest value such as `"$22.3K"` or `"94%"` — emitted as `"value"` in the chart block and rendered by Agno OS beside the chart title. The docstring tells the model to leave it out when no single number summarizes the chart, so averages and rates are not summed.
> **Improvements:**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [chore: Release v3.3.1 (#12131)](https://github.com/agno-agi/agno/commit/f8656b1748f7e7eb1af873f3614e3889c5a51f3d) | kausmeows |
| 2026-12-07 | [feat: filter Company Attention by creator and recipient (#12233)](https://github.com/agno-agi/agno/commit/9a21005a157261d28d232376726f781b082264a6) | ashpreetbedi |
| 2026-12-07 | [feat: Source coverage in Intake runs, and Source and Routine counts o…](https://github.com/agno-agi/agno/commit/5945a2e6ab67d653bc230707250026a13dfd49f0) | mishramonalisha76 |
| 2026-12-07 | [fix: release test failures in Company and Super Agent (#12232)](https://github.com/agno-agi/agno/commit/6252b4853cd558b0c8821f025549d8be1a241684) | kausmeows |
| 2026-12-07 | [feat: surface actionable decisions in proactive Slack checks (#12228)](https://github.com/agno-agi/agno/commit/ec49f49b68c8d1426d81394431e21bb56f544198) | ashpreetbedi |
| 2026-12-07 | [feat: add `elicitation_handler` to MCPTools for MCP elicitation (#12130)](https://github.com/agno-agi/agno/commit/0287046cc5e7d1ef2b2e2ce544a36201a9478572) | sannya-singal |
| 2026-12-07 | [style: restyle the MCP approve page with the AgentOS design tokens (#…](https://github.com/agno-agi/agno/commit/02fe7713cf62e3858394ac4b4f62499ba09bbebc) | Ayush0054 |
| 2026-12-07 | [fix: a dict input reaches the model for agents, teams and workflow st…](https://github.com/agno-agi/agno/commit/9a86f914753af0b56821f6092e67b21621a801e7) | kausmeows |
| 2026-12-07 | [test: the Company file tree test counts files in a Goal that does not…](https://github.com/agno-agi/agno/commit/13e8e9c1e8a9b14a66468029e99df2f4a483c3c8) | kausmeows |
| 2026-12-07 | [feat: reply to Slack thread follow-ups after an @mention (#10183)](https://github.com/agno-agi/agno/commit/ab7d56992b56a3193abce03fb1f10c9c818a4ee7) | Himanshu040604 |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
