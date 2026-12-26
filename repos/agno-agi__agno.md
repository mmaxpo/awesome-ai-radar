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
| 🕒 **Last activity** | 2026-12-24 (yesterday) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.6](https://github.com/agno-agi/agno/releases/tag/v3.3.6) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 346.7 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.6](https://github.com/agno-agi/agno/releases/tag/v3.3.6)
<sub>2026-12-23 · 2d ago</sub>

> **Changelog**
> **New Features:**
> - **DocsKnowledge**: Index a documentation site from its root URL or `llms.txt` with `DocsKnowledge(db=db, url=...)` and serve it through an Agent, Team or AgentOS, with incremental refresh, hybrid search and full-page reads. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/07_knowledge/06_docs_knowledge/01_index.py).
>   - **Page context**: Page-backed Knowledge and `DocsKnowledge` share one search result format across Agent, Team and MCP, and follow-up reads are pinned to the published revision. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/07_knowledge/06_docs_knowledge/10_page_context.py).
> - **Per-turn context**: `Agent(context=...)` and `Team(context=...)` take a string or a sync or async callable. It is resolved once per run, placed just before the user input, and kept out of saved history, memory and compaction. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/02_agents/03_context_management/prefetch_knowledge.py).
> - **Typed tool results**: With `@tool(output_schema=...)` a tool can return a `ToolResult` with text for the model, a typed object for MCP clients and `is_error` for an expected failure. One definition works on an Agent, a Team and an MCP server. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/14_mcp/shared_tool_result.py).
> …

### [v3.3.5](https://github.com/agno-agi/agno/releases/tag/v3.3.5)
<sub>2026-12-18 · 7d ago</sub>

> **Changelog**
> **New Features:**
> - **Decision Models**: A new model type that answers typed questions with probabilities instead of generating text. Ask yes/no (`Noul` / `Predicate`), `Choice` and `Score` questions with `decide()` / `adecide()`. Providers: `Jev` (TypeSafe), `PerplexityDecisions`, `GeminiDecisions` and `OpenAIDecisions`. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/basic.py).
>   - **On Agents**: `Agent(model=Jev(), output_schema=Ticket)` answers every `output_schema` field in one request. `run.content` is the filled schema and `run.decisions` has the typed answers with their probabilities. Settings a decision model cannot use, such as `tools`, `instructions` and `knowledge`, raise an error that names the setting. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/agent_triage.py).
>   - **With the OS Manager**: With `OSManager(decision_model=...)`, a decision model decides whether an untagged Slack thread reply needs an answer before Super Agent runs, so thanks and side conversations no longer start a run. Opt-in. If the decision model fails or times out, Super Agent runs as before. Tagged messages and DMs are always answered. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/17_slack/thread_followups_decision_model.py).
> - **AgentOS MCP Server**:
> …

### [v3.3.4](https://github.com/agno-agi/agno/releases/tag/v3.3.4)
<sub>2026-12-14 · 11d ago</sub>

> **Changelog**
> **New Features:**
> - **Company Findings**: Routines and agents can report discoveries on a Goal with `report_finding` and the `report-finding` skill, then list and acknowledge them with `list_goal_findings`, `acknowledge_goal_findings` and the `/company/findings` routes, and see them in Attention. Super Agent's proactive check also shares pending Findings in Slack with their evidence links. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/23_findings.py).
> - **MCP Link Requests**: With `MCPTools(pause_on_elicitation=True)`, an agent's run now also pauses when an MCP tool asks the user to open a link, such as a sign-in or payment page. The requirement shows the links in `tool_execution.url_requests` and `needs_url_action` is true, and `confirm()` or `reject()` sends the answer back to the server, which may ask again. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/mcp/elicitation/url_mode/link_run.py).
> - **Slack Generated Views**: The Slack bot can now reply with native Slack views: metrics, bar, line, area and pie charts, tables, and follow-up choices that the person who asked can click. On by default; set `Slack(..., generated_views=False)` to turn it off.
> **Improvements:**
> …

### [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3)
<sub>2026-12-11 · 14d ago</sub>

> **Changelog**
> **New Features**
> - **Human-in-the-loop MCP elicitation:** `MCPTools(pause_on_elicitation=True)` pauses an Agent run when an MCP server requests input. The requested fields appear as standard user-input requirements, and `continue_run` / `acontinue_run` sends the answers back to the same MCP call, including repeated requests. Elicitation handlers also receive `run_context`. ([#12234](https://github.com/agno-agi/agno/pull/12234))
> - **Composable Company Routine skills:** `Routine.skills` selects ordered packaged skills for Python/YAML declarations, HTTP creation, and sync/async Company tools. The release includes `scan-sources` for discovery and coverage reporting and `propose-task` for evidence-backed proposals. Existing templates and explicit instructions remain compatible. ([#12341](https://github.com/agno-agi/agno/pull/12341))
> - **Routine skill discovery:** `GET /config` exposes the names and descriptions of built-in Routine skills through `company.routine_skills`, allowing clients to build a skill picker without hardcoding available skills. ([#12355](https://github.com/agno-agi/agno/pull/12355))
> - **Checkpoint-aware queue retries:** durable-queue retries for Agents and Teams using `checkpoint="tool-batch"` resume from the latest completed tool-batch checkpoint under the same run ID instead of restarting the whole run. Reclaims, errors, timeouts, shutdown requeues, and operator requeues are supported. ([#12074](https://github.com/agno-agi/agno/pull/12074))
> …

### [v3.3.2](https://github.com/agno-agi/agno/releases/tag/v3.3.2)
<sub>2026-12-08 · 17d ago</sub>

> **Changelog**
> **New Features**
> - **NanoBananaTools**: ([#12263](https://github.com/agno-agi/agno/pull/12263))
>   - Nano Banana 3 is the default model (`gemini-nano-banana-3`). `gemini-2.5-flash-image` is still accepted when passed explicitly.
>   - `create_image` uses the images attached to the run as reference images, so an agent can edit or restyle a photo instead of only generating from text. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/nano_banana_tools.py).
> - **Company Attention Sources**: each item from `GET /company/attention/items` has `sources`, a list of `{source_id, type, reference, link}` naming the GitHub issue, Slack thread or other Source a Routine proposed the Task from. It is empty for Tasks a person created, for Projects, and for callers without `sources:read`. ([#12236](https://github.com/agno-agi/agno/pull/12236))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [chore: release 3.3.6 (#12611)](https://github.com/agno-agi/agno/commit/9e592534ac610099476f37b0f8a1a7fd3332a54f) | ysolanky |
| 2026-12-23 | [feat: grant platform roles evaluation access with caller and target c…](https://github.com/agno-agi/agno/commit/288ae699178ff5611db5899a58c299661528f1f4) | ashpreetbedi |
| 2026-12-23 | [feat: compose evaluation suites and compare local runs (#12613)](https://github.com/agno-agi/agno/commit/c5d6e9bd4b322e6a13b785d7367e0f052cca6b11) | ashpreetbedi |
| 2026-12-23 | [feat: share revision-pinned page context and search tools (#12607)](https://github.com/agno-agi/agno/commit/3f850f3d1b726395341682f061342a4bfe2da77b) | ashpreetbedi |
| 2026-12-23 | [feat: edit a queued run in place (#12298)](https://github.com/agno-agi/agno/commit/3e1e5fe2207844a94dfb235afcf1c468cf3123b4) | ysolanky |
| 2026-12-23 | [fix: preserve read and aread on Super Agent turn contexts (#12610)](https://github.com/agno-agi/agno/commit/c557b940e091a09f1f5f058c71546b4ef09c6bc4) | ashpreetbedi |
| 2026-12-23 | [test: fix stale integration tests failing on release `3.3.6` (#12621)](https://github.com/agno-agi/agno/commit/3c71d133bb46643803bf32e2cbe62a2f904f2394) | sannya-singal |
| 2026-12-23 | [fix: make Mnemoverse cookbook feedback opt-in and remove import-time …](https://github.com/agno-agi/agno/commit/920551f658139868bbc939020a4dd140eaabe8fe) | Himanshu040604 |
| 2026-12-23 | [feat: invoke registered tools without borrowing run context (#12606)](https://github.com/agno-agi/agno/commit/d6fff6b7ac84428f0a853424ff4522851571afc8) | ashpreetbedi |
| 2026-12-23 | [feat: charge public quotas from request-scoped tools (#12605)](https://github.com/agno-agi/agno/commit/bc0f64c9e84938131fe824410630b5c8c4e8eac1) | ashpreetbedi |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
