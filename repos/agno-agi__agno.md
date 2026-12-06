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
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 339.5 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0)
<sub>2026-12-02 · 4d ago</sub>

> **Changelog**
> **Breaking Changes**
> - **Company Product → Goal:** `/company/products` moves to `/company/goals`; request/response fields become `goal_id` and `objective`; tools, storage, permissions, and filesystem paths use Goal terminology. Python/config aliases such as `Product`, `products=`, and `products:*` remain, but old REST fields return 422 and stored components using Product tool names must be updated. ([#11852](https://github.com/agno-agi/agno/pull/11852))
> - **Authorization semantics:** token scopes now count alongside stored roles by default. Deployments that intend the role store to decide alone must set `Authorization(trust_token_scopes=False)`. Type-wide scopes such as `agents:run`, `teams:run`, and `teams:*:run` no longer cover Super Agent, Platform Builder, or Mini Agent; grant their explicit component scopes or use `PLATFORM` / `agent_os:admin`. ([#11866](https://github.com/agno-agi/agno/pull/11866), [#11868](https://github.com/agno-agi/agno/pull/11868), [#11991](https://github.com/agno-agi/agno/pull/11991))
> - **Company Task context:** executors no longer receive every Company wiki or Goal page automatically. Attach required pages, Tasks, files, or evidence explicitly, or include the context in the Task brief. ([#11922](https://github.com/agno-agi/agno/pull/11922), [#11925](https://github.com/agno-agi/agno/pull/11925))
> - **Routine auto-accept:** person-created Routines now enable automatic Task acceptance by default. Send `auto_accept=false` to preserve manual acceptance. Transition readers must tolerate move entries without `target`. ([#11923](https://github.com/agno-agi/agno/pull/11923))
> …

### [v3.2.1](https://github.com/agno-agi/agno/releases/tag/v3.2.1)
<sub>2026-11-17 · 18d ago</sub>

> **Changelog**
> **New Features:**
> - **Session Compactions**: `GET /sessions/{session_id}/compactions` lists a session's compactions on `SqliteDb` and `PostgresDb`, newest first, with how many messages each replaced and the token count before and after.
> - **Company Files**: A Task's files and the shared notes can now be read over the API with `GET /company/tasks/{task_id}/files` and `GET /company/notes`, each with a `/{path}` route to read one file. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/16_company_file_tree.py).
> **Improvements:**
> - **LinearTools, DiscordTools and ModelsLabTools**: Now take a `timeout` (default 30 seconds, 120 for ModelsLab) that applies to every request.
> …

### [v3.2.0](https://github.com/agno-agi/agno/releases/tag/v3.2.0)
<sub>2026-11-12 · 23d ago</sub>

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

### [v3.1.11](https://github.com/agno-agi/agno/releases/tag/v3.1.11)
<sub>2026-10-27 · 1mo ago</sub>

> **Changelog**
> **New Features:**
> - **Harness Agents in Teams and Workflows**: `ClaudeAgent` and `CodexAgent` can now be members of an Agno `Team` and steps of a `Workflow`, including inside `Parallel`, `Loop`, `Condition` and `Router`. The team leader delegates to them with `delegate_task_to_member` like any other member, each harness runs with its own model, tools and workspace, keeps its own conversation across turns of the same session, and the team or workflow collects its runs as usual. A harness agent with `sandbox=` runs each turn in its own container as a member or step, and AgentOS lists harness members on the team page. See `cookbook/frameworks/harness_teams/` and `cookbook/frameworks/harness_workflows/`.
> - **Session Search**: Added `GET /sessions/filter-schema` and `POST /sessions/search` with nested AND/OR/NOT filters on session name, session/user/component IDs, session type and created/updated timestamps, matching the Traces API. Predicates are applied before counting and pagination in PostgreSQL and SQLite, with a batched fallback for other adapters. Sync and async client methods are included.
> - **Company Tasks**: `POST /company/tasks` accepts `status`, so Tasks can be created in Backlog, Ready or Cancelled. Tasks can move between any stages, Done and Cancelled Tasks can reopen, and title and brief can be edited at any stage. In progress still starts only with a run, and moving out of it while that run is executing or paused is refused.
> - **Company Routines**: Added `POST /company/routines/{id}/cancel`, `/archive`, `/restore` and admin-only `DELETE /company/routines/{id}`. `GET /company/routines` takes `sort_by` and `sort_order`. Pause and resume on an on-demand Routine return `409`, and scheduler runs no longer move `updated_at`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [feat: OSManager(proactive=True) offers waiting work in Slack, each de…](https://github.com/agno-agi/agno/commit/1999ff790dae5748c7c1674a96d8fba2a2abcf5b) | ashpreetbedi |
| 2026-12-06 | [fix: Routine skills: Intake proposes a standalone Task, Refresh repor…](https://github.com/agno-agi/agno/commit/2ed22a562ce2dfe316813a8d8bba04e9015abd86) | ashpreetbedi |
| 2026-12-06 | [feat: a Slack channel as a Goal Source (#12190)](https://github.com/agno-agi/agno/commit/18ecdd230af0342e8bf6303cbf9451aa4873adc8) | ashpreetbedi |
| 2026-12-06 | [feat: cron is the name of a cron expression; cron_expr still works (#…](https://github.com/agno-agi/agno/commit/bf2a944623854a4f67f43a8cba36980b8aece4f8) | ashpreetbedi |
| 2026-12-05 | [feat: a GitHub Source for Company Goals (#12188)](https://github.com/agno-agi/agno/commit/f7425ab03e2ab41f0f4384e93df7022283f48b27) | ashpreetbedi |
| 2026-12-05 | [feat: a Company Task that needs a person's answer, and how long each …](https://github.com/agno-agi/agno/commit/7149fdcaf7c96a50f667865af139445ac3f6714d) | ashpreetbedi |
| 2026-12-05 | [test: two unit tests that fail on a long or slow CI run (#12182)](https://github.com/agno-agi/agno/commit/ab3f8d69c91f442b3901b36494d23dcd36cddd5f) | ashpreetbedi |
| 2026-12-05 | [fix: Super Agent keeps CSV and HTML in the notebook, redoes a release…](https://github.com/agno-agi/agno/commit/be9b61ca7455157f1cd1a7f7021d303462f2332a) | ashpreetbedi |
| 2026-12-05 | [fix: read a request path in the scope check the way the router does (…](https://github.com/agno-agi/agno/commit/939e044e6db02b2dc7e9cb2ee289f7411b662648) | ashpreetbedi |
| 2026-12-05 | [feat: Super Agent runs a Routine when a person asks (#12172)](https://github.com/agno-agi/agno/commit/f7d28cbb0c76aca129355b41d55ab05b97bf185c) | ashpreetbedi |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
