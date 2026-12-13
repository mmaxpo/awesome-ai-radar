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
| 🕒 **Last activity** | 2026-12-12 (yesterday) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 343.0 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3)
<sub>2026-12-11 · 2d ago</sub>

> **Changelog**
> **New Features**
> - **Human-in-the-loop MCP elicitation:** `MCPTools(pause_on_elicitation=True)` pauses an Agent run when an MCP server requests input. The requested fields appear as standard user-input requirements, and `continue_run` / `acontinue_run` sends the answers back to the same MCP call, including repeated requests. Elicitation handlers also receive `run_context`. ([#12234](https://github.com/agno-agi/agno/pull/12234))
> - **Composable Company Routine skills:** `Routine.skills` selects ordered packaged skills for Python/YAML declarations, HTTP creation, and sync/async Company tools. The release includes `scan-sources` for discovery and coverage reporting and `propose-task` for evidence-backed proposals. Existing templates and explicit instructions remain compatible. ([#12341](https://github.com/agno-agi/agno/pull/12341))
> - **Routine skill discovery:** `GET /config` exposes the names and descriptions of built-in Routine skills through `company.routine_skills`, allowing clients to build a skill picker without hardcoding available skills. ([#12355](https://github.com/agno-agi/agno/pull/12355))
> - **Checkpoint-aware queue retries:** durable-queue retries for Agents and Teams using `checkpoint="tool-batch"` resume from the latest completed tool-batch checkpoint under the same run ID instead of restarting the whole run. Reclaims, errors, timeouts, shutdown requeues, and operator requeues are supported. ([#12074](https://github.com/agno-agi/agno/pull/12074))
> …

### [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2)
<sub>2026-12-08 · 4d ago</sub>

> **Changelog**
> **New Features**
> - **NanoBananaTools**: ([#12263](https://github.com/agno-agi/agno/pull/12263))
>   - Nano Banana 3 is the default model (`gemini-nano-banana-3`). `gemini-2.5-flash-image` is still accepted when passed explicitly.
>   - `create_image` uses the images attached to the run as reference images, so an agent can edit or restyle a photo instead of only generating from text. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/nano_banana_tools.py).
> - **Company Attention Sources**: each item from `GET /company/attention/items` has `sources`, a list of `{source_id, type, reference, link}` naming the GitHub issue, Slack thread or other Source a Routine proposed the Task from. It is empty for Tasks a person created, for Projects, and for callers without `sources:read`. ([#12236](https://github.com/agno-agi/agno/pull/12236))
> …

### [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1)
<sub>2026-12-07 · 6d ago</sub>

> **Changelog**
> **New Features**
> - **Proactive Super Agent:** `OSManager(proactive=True)` can post one actionable Company decision at a time to Slack, including proposed work, questions requiring a person, reviews, and failures. Checks prioritize decisions that can change an outcome now and avoid reposting the same decision. ([#12187](https://github.com/agno-agi/agno/pull/12187), [#12228](https://github.com/agno-agi/agno/pull/12228))
> - **Company Attention:** Tasks can explicitly ask a person a question while remaining `in_review`, and Company attention responses include how long each Task has waited. New typed attention items and counts cover proposed Projects, proposed Tasks, questions, reviews, and failures. ([#12189](https://github.com/agno-agi/agno/pull/12189), [#12214](https://github.com/agno-agi/agno/pull/12214))
> - **GitHub and Slack Goal Sources:** Company Goals can read GitHub issues and pull requests or recent threads from a Slack channel, allowing Routines to propose Tasks with source links and evidence hashes. ([#12188](https://github.com/agno-agi/agno/pull/12188), [#12190](https://github.com/agno-agi/agno/pull/12190))
> - **Editable and deploy-synced Goals:** `PATCH /company/sources/{source_id}` edits an existing Source without losing its identity or historical Task evidence. `Goal(sync_on_deploy=True)` reconciles explicitly declared Goal, Routine, and Source fields while preserving operator edits and reporting conflicts. ([#12213](https://github.com/agno-agi/agno/pull/12213), [#12217](https://github.com/agno-agi/agno/pull/12217))
> …

### [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0)
<sub>2026-12-02 · 11d ago</sub>

> **Changelog**
> **Breaking Changes**
> - **Company Product → Goal:** `/company/products` moves to `/company/goals`; request/response fields become `goal_id` and `objective`; tools, storage, permissions, and filesystem paths use Goal terminology. Python/config aliases such as `Product`, `products=`, and `products:*` remain, but old REST fields return 422 and stored components using Product tool names must be updated. ([#11852](https://github.com/agno-agi/agno/pull/11852))
> - **Authorization semantics:** token scopes now count alongside stored roles by default. Deployments that intend the role store to decide alone must set `Authorization(trust_token_scopes=False)`. Type-wide scopes such as `agents:run`, `teams:run`, and `teams:*:run` no longer cover Super Agent, Platform Builder, or Mini Agent; grant their explicit component scopes or use `PLATFORM` / `agent_os:admin`. ([#11866](https://github.com/agno-agi/agno/pull/11866), [#11868](https://github.com/agno-agi/agno/pull/11868), [#11991](https://github.com/agno-agi/agno/pull/11991))
> - **Company Task context:** executors no longer receive every Company wiki or Goal page automatically. Attach required pages, Tasks, files, or evidence explicitly, or include the context in the Task brief. ([#11922](https://github.com/agno-agi/agno/pull/11922), [#11925](https://github.com/agno-agi/agno/pull/11925))
> - **Routine auto-accept:** person-created Routines now enable automatic Task acceptance by default. Send `auto_accept=false` to preserve manual acceptance. Transition readers must tolerate move entries without `target`. ([#11923](https://github.com/agno-agi/agno/pull/11923))
> …

### [v3.2.1](https://github.com/agno-agi/agno/releases/tag/v3.2.1)
<sub>2026-11-17 · 26d ago</sub>

> **Changelog**
> **New Features:**
> - **Session Compactions**: `GET /sessions/{session_id}/compactions` lists a session's compactions on `SqliteDb` and `PostgresDb`, newest first, with how many messages each replaced and the token count before and after.
> - **Company Files**: A Task's files and the shared notes can now be read over the API with `GET /company/tasks/{task_id}/files` and `GET /company/notes`, each with a `/{path}` route to read one file. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/16_company_file_tree.py).
> **Improvements:**
> - **LinearTools, DiscordTools and ModelsLabTools**: Now take a `timeout` (default 30 seconds, 120 for ModelsLab) that applies to every request.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [chore: Release v3.3.3 (#12354)](https://github.com/agno-agi/agno/commit/e699dd45f12f5f54b4570b9571e353c45611db53) | kausmeows |
| 2026-12-11 | [fix: report background results in Slack and select thread follow-ups …](https://github.com/agno-agi/agno/commit/6e52cced830b51bcdc40feb9931ddf637d9d7148) | ashpreetbedi |
| 2026-12-11 | [feat: add Microsoft Teams interface on the Teams SDK (#12339)](https://github.com/agno-agi/agno/commit/ccca7ccca157988118dfc62974c83e6b06a71004) | Himanshu040604 |
| 2026-12-11 | [fix: a Company Task's result arrives in one Slack place, once (#12344)](https://github.com/agno-agi/agno/commit/5227a8598984284c8d1a2c7bb9b8cd1e1d1ba61c) | ashpreetbedi |
| 2026-12-11 | [feat: list the skills a Company Routine can select in /config (#12355)](https://github.com/agno-agi/agno/commit/08b010ba4397b5563405792b7e57d754a3a5a2b5) | Ayush0054 |
| 2026-12-11 | [fix: keep a Task's executor and pending review feedback on a return t…](https://github.com/agno-agi/agno/commit/aa5e8729f66e0fd7d0b70ec001fe862662c9a875) | kausmeows |
| 2026-12-11 | [fix: skip the auto-accept grant check on manual Routine runs when aut…](https://github.com/agno-agi/agno/commit/3bc6b08834bc08c7593b33a48c772b316c134fe0) | mishramonalisha76 |
| 2026-12-11 | [[cookbook] add Importly hosted MCP example (#12335)](https://github.com/agno-agi/agno/commit/b8f8f0a52b73901c0bf32224586a1e5e4cce79b2) | yyildiz |
| 2026-12-10 | [feat: a queue retry resumes a checkpointed run from its last checkpoi…](https://github.com/agno-agi/agno/commit/625be0020a1e97ac1e56437f84464fb214feb3a3) | ysolanky |
| 2026-12-10 | [feat: compose built-in skills in Company Routines (#12341)](https://github.com/agno-agi/agno/commit/1cff3f2212e6e453fa166ba75daffe93d8340264) | ashpreetbedi |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
