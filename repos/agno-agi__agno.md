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
| ⭐ **Stars** | 43.5k |
| 🍴 **Forks** | 6.4k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/agno-agi/agno/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `developer-tools` `python` `agents` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 342.4 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2)
<sub>2026-12-08 · yesterday</sub>

> **Changelog**
> **New Features**
> - **NanoBananaTools**: ([#12263](https://github.com/agno-agi/agno/pull/12263))
>   - Nano Banana 3 is the default model (`gemini-nano-banana-3`). `gemini-2.5-flash-image` is still accepted when passed explicitly.
>   - `create_image` uses the images attached to the run as reference images, so an agent can edit or restyle a photo instead of only generating from text. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/nano_banana_tools.py).
> - **Company Attention Sources**: each item from `GET /company/attention/items` has `sources`, a list of `{source_id, type, reference, link}` naming the GitHub issue, Slack thread or other Source a Routine proposed the Task from. It is empty for Tasks a person created, for Projects, and for callers without `sources:read`. ([#12236](https://github.com/agno-agi/agno/pull/12236))
> …

### [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1)
<sub>2026-12-07 · 3d ago</sub>

> **Changelog**
> **New Features**
> - **Proactive Super Agent:** `OSManager(proactive=True)` can post one actionable Company decision at a time to Slack, including proposed work, questions requiring a person, reviews, and failures. Checks prioritize decisions that can change an outcome now and avoid reposting the same decision. ([#12187](https://github.com/agno-agi/agno/pull/12187), [#12228](https://github.com/agno-agi/agno/pull/12228))
> - **Company Attention:** Tasks can explicitly ask a person a question while remaining `in_review`, and Company attention responses include how long each Task has waited. New typed attention items and counts cover proposed Projects, proposed Tasks, questions, reviews, and failures. ([#12189](https://github.com/agno-agi/agno/pull/12189), [#12214](https://github.com/agno-agi/agno/pull/12214))
> - **GitHub and Slack Goal Sources:** Company Goals can read GitHub issues and pull requests or recent threads from a Slack channel, allowing Routines to propose Tasks with source links and evidence hashes. ([#12188](https://github.com/agno-agi/agno/pull/12188), [#12190](https://github.com/agno-agi/agno/pull/12190))
> - **Editable and deploy-synced Goals:** `PATCH /company/sources/{source_id}` edits an existing Source without losing its identity or historical Task evidence. `Goal(sync_on_deploy=True)` reconciles explicitly declared Goal, Routine, and Source fields while preserving operator edits and reporting conflicts. ([#12213](https://github.com/agno-agi/agno/pull/12213), [#12217](https://github.com/agno-agi/agno/pull/12217))
> …

### [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0)
<sub>2026-12-02 · 8d ago</sub>

> **Changelog**
> **Breaking Changes**
> - **Company Product → Goal:** `/company/products` moves to `/company/goals`; request/response fields become `goal_id` and `objective`; tools, storage, permissions, and filesystem paths use Goal terminology. Python/config aliases such as `Product`, `products=`, and `products:*` remain, but old REST fields return 422 and stored components using Product tool names must be updated. ([#11852](https://github.com/agno-agi/agno/pull/11852))
> - **Authorization semantics:** token scopes now count alongside stored roles by default. Deployments that intend the role store to decide alone must set `Authorization(trust_token_scopes=False)`. Type-wide scopes such as `agents:run`, `teams:run`, and `teams:*:run` no longer cover Super Agent, Platform Builder, or Mini Agent; grant their explicit component scopes or use `PLATFORM` / `agent_os:admin`. ([#11866](https://github.com/agno-agi/agno/pull/11866), [#11868](https://github.com/agno-agi/agno/pull/11868), [#11991](https://github.com/agno-agi/agno/pull/11991))
> - **Company Task context:** executors no longer receive every Company wiki or Goal page automatically. Attach required pages, Tasks, files, or evidence explicitly, or include the context in the Task brief. ([#11922](https://github.com/agno-agi/agno/pull/11922), [#11925](https://github.com/agno-agi/agno/pull/11925))
> - **Routine auto-accept:** person-created Routines now enable automatic Task acceptance by default. Send `auto_accept=false` to preserve manual acceptance. Transition readers must tolerate move entries without `target`. ([#11923](https://github.com/agno-agi/agno/pull/11923))
> …

### [v3.2.1](https://github.com/agno-agi/agno/releases/tag/v3.2.1)
<sub>2026-11-17 · 23d ago</sub>

> **Changelog**
> **New Features:**
> - **Session Compactions**: `GET /sessions/{session_id}/compactions` lists a session's compactions on `SqliteDb` and `PostgresDb`, newest first, with how many messages each replaced and the token count before and after.
> - **Company Files**: A Task's files and the shared notes can now be read over the API with `GET /company/tasks/{task_id}/files` and `GET /company/notes`, each with a `/{path}` route to read one file. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/16_company_file_tree.py).
> **Improvements:**
> - **LinearTools, DiscordTools and ModelsLabTools**: Now take a `timeout` (default 30 seconds, 120 for ModelsLab) that applies to every request.
> …

### [v3.2.0](https://github.com/agno-agi/agno/releases/tag/v3.2.0)
<sub>2026-11-12 · 28d ago</sub>

> **Summary**
> Agno v3.2 makes Super Agent faster and more capable with direct tools, expands Company task governance and coordination, introduces database-backed AgentOS homepage metrics, upgrades A2A to the v1.0 protocol, updates the Slack interface to use the Bolt SDK and makes external agents first-class stored components.
> **Changelog**
> **Breaking changes**
> - **OS Manager defaults and validation:** `OSManager.tool_call_limit` now defaults to 24 (was 8), and `num_history_runs` defaults to 5 (was 7). AgentOS refuses startup when `OSManager(root=...)` is combined with custom tools named `read_file`, `list_files`, or `search_content`.
> - **A2A v1.0:** AgentOS and `A2AClient` now run on the official `a2a-sdk` 1.x, so upgrade the Agno server and client together. ([#10956](https://github.com/agno-agi/agno/pull/10956))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix: S3CheckpointStore._open_cached no longer crashes or leaks a leas…](https://github.com/agno-agi/agno/commit/27bccf49050dccacaea3a165b0eebbeb21d23229) | eyeofshreyas |
| 2026-12-10 | [feat: pause an agent's run when an MCP tool asks for input and pass `…](https://github.com/agno-agi/agno/commit/2fcda91985b641d6c66ccac96be75de1e9f5e40c) | sannya-singal |
| 2026-12-10 | [fix: ask for the review decision in proactive Slack threads (#12322)](https://github.com/agno-agi/agno/commit/591c3907d3388bc9752041ee6d734e0fec365398) | ashpreetbedi |
| 2026-12-10 | [fix: let Super use configured Slack posting tools (#12319)](https://github.com/agno-agi/agno/commit/8858b2a6b25f05ca0bf31ff0ae7d60324d0cbc8c) | ashpreetbedi |
| 2026-12-10 | [fix: warn once when a Slack thread lookup fails, and add a thread fol…](https://github.com/agno-agi/agno/commit/88039333efdc2f5a9f1f3285dcaea08e3adbccce) | harshsinha03 |
| 2026-12-10 | [test: give the overlapping-activation test a sync stub for sync datab…](https://github.com/agno-agi/agno/commit/1e47d2790cdd91a6dc625b1eebe357c11eb9d010) | sannya-singal |
| 2026-12-10 | [chore: run Validation unit tests on 8 shards in parallel with xdist (…](https://github.com/agno-agi/agno/commit/d4fdd375b7b24b888ef957ec27cfe567b0a1eeed) | sannya-singal |
| 2026-12-09 | [fix: JSON output prompt keeps each enum's Pydantic type (#12006)](https://github.com/agno-agi/agno/commit/cac2dc3bda6d1d887074ffc5d0a85137ddf289f2) | ysolanky |
| 2026-12-09 | [feat: source filter and opt-in pagination on the agents, teams and wo…](https://github.com/agno-agi/agno/commit/5ce920cc797c37cbfac370cc5926f020f19c5b03) | mishramonalisha76 |
| 2026-12-09 | [fix: delete routines and schedules when their goal is deleted (#12260)](https://github.com/agno-agi/agno/commit/315215d023a7a6eb58aab88e8a1cbd1c3de41d21) | ashpreetbedi |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
