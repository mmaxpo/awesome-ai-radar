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
| ⭐ **Stars** | 43.5k |
| 🍴 **Forks** | 6.5k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/agno-agi/agno/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `developer-tools` `python` `agents` `ai` `ai-agents` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.4](https://github.com/agno-agi/agno/releases/tag/v3.3.4) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 343.9 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.4](https://github.com/agno-agi/agno/releases/tag/v3.3.4)
<sub>2026-12-14 · 3d ago</sub>

> **Changelog**
> **New Features:**
> - **Company Findings**: Routines and agents can report discoveries on a Goal with `report_finding` and the `report-finding` skill, then list and acknowledge them with `list_goal_findings`, `acknowledge_goal_findings` and the `/company/findings` routes, and see them in Attention. Super Agent's proactive check also shares pending Findings in Slack with their evidence links. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/23_findings.py).
> - **MCP Link Requests**: With `MCPTools(pause_on_elicitation=True)`, an agent's run now also pauses when an MCP tool asks the user to open a link, such as a sign-in or payment page. The requirement shows the links in `tool_execution.url_requests` and `needs_url_action` is true, and `confirm()` or `reject()` sends the answer back to the server, which may ask again. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/mcp/elicitation/url_mode/link_run.py).
> - **Slack Generated Views**: The Slack bot can now reply with native Slack views: metrics, bar, line, area and pie charts, tables, and follow-up choices that the person who asked can click. On by default; set `Slack(..., generated_views=False)` to turn it off.
> **Improvements:**
> …

### [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3)
<sub>2026-12-11 · 6d ago</sub>

> **Changelog**
> **New Features**
> - **Human-in-the-loop MCP elicitation:** `MCPTools(pause_on_elicitation=True)` pauses an Agent run when an MCP server requests input. The requested fields appear as standard user-input requirements, and `continue_run` / `acontinue_run` sends the answers back to the same MCP call, including repeated requests. Elicitation handlers also receive `run_context`. ([#12234](https://github.com/agno-agi/agno/pull/12234))
> - **Composable Company Routine skills:** `Routine.skills` selects ordered packaged skills for Python/YAML declarations, HTTP creation, and sync/async Company tools. The release includes `scan-sources` for discovery and coverage reporting and `propose-task` for evidence-backed proposals. Existing templates and explicit instructions remain compatible. ([#12341](https://github.com/agno-agi/agno/pull/12341))
> - **Routine skill discovery:** `GET /config` exposes the names and descriptions of built-in Routine skills through `company.routine_skills`, allowing clients to build a skill picker without hardcoding available skills. ([#12355](https://github.com/agno-agi/agno/pull/12355))
> - **Checkpoint-aware queue retries:** durable-queue retries for Agents and Teams using `checkpoint="tool-batch"` resume from the latest completed tool-batch checkpoint under the same run ID instead of restarting the whole run. Reclaims, errors, timeouts, shutdown requeues, and operator requeues are supported. ([#12074](https://github.com/agno-agi/agno/pull/12074))
> …

### [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2)
<sub>2026-12-08 · 9d ago</sub>

> **Changelog**
> **New Features**
> - **NanoBananaTools**: ([#12263](https://github.com/agno-agi/agno/pull/12263))
>   - Nano Banana 3 is the default model (`gemini-nano-banana-3`). `gemini-2.5-flash-image` is still accepted when passed explicitly.
>   - `create_image` uses the images attached to the run as reference images, so an agent can edit or restyle a photo instead of only generating from text. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/nano_banana_tools.py).
> - **Company Attention Sources**: each item from `GET /company/attention/items` has `sources`, a list of `{source_id, type, reference, link}` naming the GitHub issue, Slack thread or other Source a Routine proposed the Task from. It is empty for Tasks a person created, for Projects, and for callers without `sources:read`. ([#12236](https://github.com/agno-agi/agno/pull/12236))
> …

### [v3.3.1](https://github.com/agno-agi/agno/releases/tag/v3.3.1)
<sub>2026-12-07 · 10d ago</sub>

> **Changelog**
> **New Features**
> - **Proactive Super Agent:** `OSManager(proactive=True)` can post one actionable Company decision at a time to Slack, including proposed work, questions requiring a person, reviews, and failures. Checks prioritize decisions that can change an outcome now and avoid reposting the same decision. ([#12187](https://github.com/agno-agi/agno/pull/12187), [#12228](https://github.com/agno-agi/agno/pull/12228))
> - **Company Attention:** Tasks can explicitly ask a person a question while remaining `in_review`, and Company attention responses include how long each Task has waited. New typed attention items and counts cover proposed Projects, proposed Tasks, questions, reviews, and failures. ([#12189](https://github.com/agno-agi/agno/pull/12189), [#12214](https://github.com/agno-agi/agno/pull/12214))
> - **GitHub and Slack Goal Sources:** Company Goals can read GitHub issues and pull requests or recent threads from a Slack channel, allowing Routines to propose Tasks with source links and evidence hashes. ([#12188](https://github.com/agno-agi/agno/pull/12188), [#12190](https://github.com/agno-agi/agno/pull/12190))
> - **Editable and deploy-synced Goals:** `PATCH /company/sources/{source_id}` edits an existing Source without losing its identity or historical Task evidence. `Goal(sync_on_deploy=True)` reconciles explicitly declared Goal, Routine, and Source fields while preserving operator edits and reporting conflicts. ([#12213](https://github.com/agno-agi/agno/pull/12213), [#12217](https://github.com/agno-agi/agno/pull/12217))
> …

### [v3.3.0](https://github.com/agno-agi/agno/releases/tag/v3.3.0)
<sub>2026-12-02 · 15d ago</sub>

> **Changelog**
> **Breaking Changes**
> - **Company Product → Goal:** `/company/products` moves to `/company/goals`; request/response fields become `goal_id` and `objective`; tools, storage, permissions, and filesystem paths use Goal terminology. Python/config aliases such as `Product`, `products=`, and `products:*` remain, but old REST fields return 422 and stored components using Product tool names must be updated. ([#11852](https://github.com/agno-agi/agno/pull/11852))
> - **Authorization semantics:** token scopes now count alongside stored roles by default. Deployments that intend the role store to decide alone must set `Authorization(trust_token_scopes=False)`. Type-wide scopes such as `agents:run`, `teams:run`, and `teams:*:run` no longer cover Super Agent, Platform Builder, or Mini Agent; grant their explicit component scopes or use `PLATFORM` / `agent_os:admin`. ([#11866](https://github.com/agno-agi/agno/pull/11866), [#11868](https://github.com/agno-agi/agno/pull/11868), [#11991](https://github.com/agno-agi/agno/pull/11991))
> - **Company Task context:** executors no longer receive every Company wiki or Goal page automatically. Attach required pages, Tasks, files, or evidence explicitly, or include the context in the Task brief. ([#11922](https://github.com/agno-agi/agno/pull/11922), [#11925](https://github.com/agno-agi/agno/pull/11925))
> - **Routine auto-accept:** person-created Routines now enable automatic Task acceptance by default. Send `auto_accept=false` to preserve manual acceptance. Transition readers must tolerate move entries without `target`. ([#11923](https://github.com/agno-agi/agno/pull/11923))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [fix: keep the company search test's fake clock out of other threads (…](https://github.com/agno-agi/agno/commit/913d32f069ad1f7762e12e010662a1cb4a6b2aa8) | sannya-singal |
| 2026-12-17 | [feat: run agents on decision models with output_schema (#10886)](https://github.com/agno-agi/agno/commit/d3d94b46ee5053672934d667271c391bdf818bbd) | ysolanky |
| 2026-12-17 | [feat: add decision models with Jev, Perplexity, Gemini and OpenAI (#1…](https://github.com/agno-agi/agno/commit/21933354f2e3954c55a73fcc0d139ec2270609f7) | ysolanky |
| 2026-12-16 | [Enhance README with image and setup instructions](https://github.com/agno-agi/agno/commit/3cc64eecb823ca722d0c822cc52b78bb429d6aa3) | ashpreetbedi |
| 2026-12-16 | [chore: format](https://github.com/agno-agi/agno/commit/6fae3d2a62660080889d80d96033394adbb7b518) | ashpreetbedi |
| 2026-12-16 | [feat: support MCP tasks, URL mode and elicitation in teams (#12415)](https://github.com/agno-agi/agno/commit/50e323f548f98db0ce4f1ffbc5cc7f40df619baa) | sannya-singal |
| 2026-12-16 | [feat: count a Goal's outstanding Findings (#12420)](https://github.com/agno-agi/agno/commit/e5fee0a8a32eef93109a7a71d7238d2937f20f36) | mishramonalisha76 |
| 2026-12-16 | [fix: a failed run's error is one sentence (#12444)](https://github.com/agno-agi/agno/commit/59fdc2baf7087b5507d49924be8cf86e8c377118) | mishramonalisha76 |
| 2026-12-16 | [feat: AgentOS MCP server tasks (#12306)](https://github.com/agno-agi/agno/commit/304a47bb3f4a148b99fe9d0a2a84c63424451db4) | sannya-singal |
| 2026-12-16 | [feat: ask the MCP client's user to resolve paused agent run (#12223)](https://github.com/agno-agi/agno/commit/23118501e96712a16e35c4698207cc2924b3596f) | sannya-singal |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
