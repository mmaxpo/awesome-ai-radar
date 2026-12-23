# agno-agi/agno

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/agno-agi/agno)

> The proactive agent platform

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
| ⭐ **Stars** | 43.6k |
| 🍴 **Forks** | 6.5k |
| 🐞 **Open issues + PRs** | [2.2k](https://github.com/agno-agi/agno/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `developer-tools` `python` `agents` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.5](https://github.com/agno-agi/agno/releases/tag/v3.3.5) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 350.0 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.5](https://github.com/agno-agi/agno/releases/tag/v3.3.5)
<sub>2026-12-18 · 4d ago</sub>

> **Changelog**
> **New Features:**
> - **Decision Models**: A new model type that answers typed questions with probabilities instead of generating text. Ask yes/no (`Noul` / `Predicate`), `Choice` and `Score` questions with `decide()` / `adecide()`. Providers: `Jev` (TypeSafe), `PerplexityDecisions`, `GeminiDecisions` and `OpenAIDecisions`. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/basic.py).
>   - **On Agents**: `Agent(model=Jev(), output_schema=Ticket)` answers every `output_schema` field in one request. `run.content` is the filled schema and `run.decisions` has the typed answers with their probabilities. Settings a decision model cannot use, such as `tools`, `instructions` and `knowledge`, raise an error that names the setting. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/agent_triage.py).
>   - **With the OS Manager**: With `OSManager(decision_model=...)`, a decision model decides whether an untagged Slack thread reply needs an answer before Super Agent runs, so thanks and side conversations no longer start a run. Opt-in. If the decision model fails or times out, Super Agent runs as before. Tagged messages and DMs are always answered. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/17_slack/thread_followups_decision_model.py).
> - **AgentOS MCP Server**:
> …

### [v3.3.4](https://github.com/agno-agi/agno/releases/tag/v3.3.4)
<sub>2026-12-14 · 8d ago</sub>

> **Changelog**
> **New Features:**
> - **Company Findings**: Routines and agents can report discoveries on a Goal with `report_finding` and the `report-finding` skill, then list and acknowledge them with `list_goal_findings`, `acknowledge_goal_findings` and the `/company/findings` routes, and see them in Attention. Super Agent's proactive check also shares pending Findings in Slack with their evidence links. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/23_findings.py).
> - **MCP Link Requests**: With `MCPTools(pause_on_elicitation=True)`, an agent's run now also pauses when an MCP tool asks the user to open a link, such as a sign-in or payment page. The requirement shows the links in `tool_execution.url_requests` and `needs_url_action` is true, and `confirm()` or `reject()` sends the answer back to the server, which may ask again. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/mcp/elicitation/url_mode/link_run.py).
> - **Slack Generated Views**: The Slack bot can now reply with native Slack views: metrics, bar, line, area and pie charts, tables, and follow-up choices that the person who asked can click. On by default; set `Slack(..., generated_views=False)` to turn it off.
> **Improvements:**
> …

### [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3)
<sub>2026-12-11 · 11d ago</sub>

> **Changelog**
> **New Features**
> - **Human-in-the-loop MCP elicitation:** `MCPTools(pause_on_elicitation=True)` pauses an Agent run when an MCP server requests input. The requested fields appear as standard user-input requirements, and `continue_run` / `acontinue_run` sends the answers back to the same MCP call, including repeated requests. Elicitation handlers also receive `run_context`. ([#12234](https://github.com/agno-agi/agno/pull/12234))
> - **Composable Company Routine skills:** `Routine.skills` selects ordered packaged skills for Python/YAML declarations, HTTP creation, and sync/async Company tools. The release includes `scan-sources` for discovery and coverage reporting and `propose-task` for evidence-backed proposals. Existing templates and explicit instructions remain compatible. ([#12341](https://github.com/agno-agi/agno/pull/12341))
> - **Routine skill discovery:** `GET /config` exposes the names and descriptions of built-in Routine skills through `company.routine_skills`, allowing clients to build a skill picker without hardcoding available skills. ([#12355](https://github.com/agno-agi/agno/pull/12355))
> - **Checkpoint-aware queue retries:** durable-queue retries for Agents and Teams using `checkpoint="tool-batch"` resume from the latest completed tool-batch checkpoint under the same run ID instead of restarting the whole run. Reclaims, errors, timeouts, shutdown requeues, and operator requeues are supported. ([#12074](https://github.com/agno-agi/agno/pull/12074))
> …

### [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2)
<sub>2026-12-08 · 14d ago</sub>

> **Changelog**
> **New Features**
> - **NanoBananaTools**: ([#12263](https://github.com/agno-agi/agno/pull/12263))
>   - Nano Banana 3 is the default model (`gemini-nano-banana-3`). `gemini-2.5-flash-image` is still accepted when passed explicitly.
>   - `create_image` uses the images attached to the run as reference images, so an agent can edit or restyle a photo instead of only generating from text. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/nano_banana_tools.py).
> - **Company Attention Sources**: each item from `GET /company/attention/items` has `sources`, a list of `{source_id, type, reference, link}` naming the GitHub issue, Slack thread or other Source a Routine proposed the Task from. It is empty for Tasks a person created, for Projects, and for callers without `sources:read`. ([#12236](https://github.com/agno-agi/agno/pull/12236))
> …

### [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1)
<sub>2026-12-07 · 15d ago</sub>

> **Changelog**
> **New Features**
> - **Proactive Super Agent:** `OSManager(proactive=True)` can post one actionable Company decision at a time to Slack, including proposed work, questions requiring a person, reviews, and failures. Checks prioritize decisions that can change an outcome now and avoid reposting the same decision. ([#12187](https://github.com/agno-agi/agno/pull/12187), [#12228](https://github.com/agno-agi/agno/pull/12228))
> - **Company Attention:** Tasks can explicitly ask a person a question while remaining `in_review`, and Company attention responses include how long each Task has waited. New typed attention items and counts cover proposed Projects, proposed Tasks, questions, reviews, and failures. ([#12189](https://github.com/agno-agi/agno/pull/12189), [#12214](https://github.com/agno-agi/agno/pull/12214))
> - **GitHub and Slack Goal Sources:** Company Goals can read GitHub issues and pull requests or recent threads from a Slack channel, allowing Routines to propose Tasks with source links and evidence hashes. ([#12188](https://github.com/agno-agi/agno/pull/12188), [#12190](https://github.com/agno-agi/agno/pull/12190))
> - **Editable and deploy-synced Goals:** `PATCH /company/sources/{source_id}` edits an existing Source without losing its identity or historical Task evidence. `Goal(sync_on_deploy=True)` reconciles explicitly declared Goal, Routine, and Source fields while preserving operator edits and reporting conflicts. ([#12213](https://github.com/agno-agi/agno/pull/12213), [#12217](https://github.com/agno-agi/agno/pull/12217))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [test: fix stale integration tests failing on release `3.3.6` (#12621)](https://github.com/agno-agi/agno/commit/3c71d133bb46643803bf32e2cbe62a2f904f2394) | sannya-singal |
| 2026-12-23 | [fix: make Mnemoverse cookbook feedback opt-in and remove import-time …](https://github.com/agno-agi/agno/commit/920551f658139868bbc939020a4dd140eaabe8fe) | Himanshu040604 |
| 2026-12-23 | [feat: invoke registered tools without borrowing run context (#12606)](https://github.com/agno-agi/agno/commit/d6fff6b7ac84428f0a853424ff4522851571afc8) | ashpreetbedi |
| 2026-12-23 | [feat: charge public quotas from request-scoped tools (#12605)](https://github.com/agno-agi/agno/commit/bc0f64c9e84938131fe824410630b5c8c4e8eac1) | ashpreetbedi |
| 2026-12-23 | [fix: apply approvers' blank and null edits, refuse clearing required …](https://github.com/agno-agi/agno/commit/5de7870a8269ba1dba3702dca754a0ca111bad2b) | Himanshu040604 |
| 2026-12-23 | [feat: share typed tool results across agents, teams and MCP (#12585)](https://github.com/agno-agi/agno/commit/37773b489cf242333176eab145b486e10df21f99) | ashpreetbedi |
| 2026-12-23 | [[fix] Keep Gemini function responses separate from following user tex…](https://github.com/agno-agi/agno/commit/de1560e19ffabd0c71d4565d01bb0834a316fddc) | saquibjawedbit |
| 2026-12-22 | [fix: unify PostgreSQL engines and keep credentials out of component c…](https://github.com/agno-agi/agno/commit/42783f1acc5da6ff149bce823a14676a073cb96c) | ashpreetbedi |
| 2026-12-22 | [feat: run, wait for and check background runs with AgentOSClient (#12…](https://github.com/agno-agi/agno/commit/7811969c20741e3a93fff654ad75ea5aa684eb52) | ashpreetbedi |
| 2026-12-22 | [fix: a Task run continues when its approval is resolved (#12461)](https://github.com/agno-agi/agno/commit/85e5fae95b7f67fb959c0325a4282808e34a99c2) | ysolanky |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
