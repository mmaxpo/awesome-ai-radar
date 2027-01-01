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
| ⭐ **Stars** | 43.7k |
| 🍴 **Forks** | 6.5k |
| 🐞 **Open issues + PRs** | [2.2k](https://github.com/agno-agi/agno/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `developer-tools` `python` `agents` `ai` `ai-agents` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2022-05-04 |
| 📦 **Latest release** | [v3.3.7](https://github.com/agno-agi/agno/releases/tag/v3.3.7) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 355.0 MB |
| 🌐 **Website** | https://docs.agno.com |

## 📦 Recent releases

### [v3.3.7](https://github.com/agno-agi/agno/releases/tag/v3.3.7)
<sub>2026-12-31 · yesterday</sub>

> _No notes._

### [v3.3.6](https://github.com/agno-agi/agno/releases/tag/v3.3.6)
<sub>2026-12-23 · 8d ago</sub>

> **Changelog**
> **New Features:**
> - **DocsKnowledge**: Index a documentation site from its root URL or `llms.txt` with `DocsKnowledge(db=db, url=...)` and serve it through an Agent, Team or AgentOS, with incremental refresh, hybrid search and full-page reads. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/07_knowledge/06_docs_knowledge/01_index.py).
>   - **Page context**: Page-backed Knowledge and `DocsKnowledge` share one search result format across Agent, Team and MCP, and follow-up reads are pinned to the published revision. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/07_knowledge/06_docs_knowledge/10_page_context.py).
> - **Per-turn context**: `Agent(context=...)` and `Team(context=...)` take a string or a sync or async callable. It is resolved once per run, placed just before the user input, and kept out of saved history, memory and compaction. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/02_agents/03_context_management/prefetch_knowledge.py).
> - **Typed tool results**: With `@tool(output_schema=...)` a tool can return a `ToolResult` with text for the model, a typed object for MCP clients and `is_error` for an expected failure. One definition works on an Agent, a Team and an MCP server. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/14_mcp/shared_tool_result.py).
> …

### [v3.3.5](https://github.com/agno-agi/agno/releases/tag/v3.3.5)
<sub>2026-12-18 · 13d ago</sub>

> **Changelog**
> **New Features:**
> - **Decision Models**: A new model type that answers typed questions with probabilities instead of generating text. Ask yes/no (`Noul` / `Predicate`), `Choice` and `Score` questions with `decide()` / `adecide()`. Providers: `Jev` (TypeSafe), `PerplexityDecisions`, `GeminiDecisions` and `OpenAIDecisions`. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/basic.py).
>   - **On Agents**: `Agent(model=Jev(), output_schema=Ticket)` answers every `output_schema` field in one request. `run.content` is the filled schema and `run.decisions` has the typed answers with their probabilities. Settings a decision model cannot use, such as `tools`, `instructions` and `knowledge`, raise an error that names the setting. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/90_models/typesafe/agent_triage.py).
>   - **With the OS Manager**: With `OSManager(decision_model=...)`, a decision model decides whether an untagged Slack thread reply needs an answer before Super Agent runs, so thanks and side conversations no longer start a run. Opt-in. If the decision model fails or times out, Super Agent runs as before. Tagged messages and DMs are always answered. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/17_slack/thread_followups_decision_model.py).
> - **AgentOS MCP Server**:
> …

### [v3.3.4](https://github.com/agno-agi/agno/releases/tag/v3.3.4)
<sub>2026-12-14 · 17d ago</sub>

> **Changelog**
> **New Features:**
> - **Company Findings**: Routines and agents can report discoveries on a Goal with `report_finding` and the `report-finding` skill, then list and acknowledge them with `list_goal_findings`, `acknowledge_goal_findings` and the `/company/findings` routes, and see them in Attention. Super Agent's proactive check also shares pending Findings in Slack with their evidence links. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/05_agent_os/30_company/23_findings.py).
> - **MCP Link Requests**: With `MCPTools(pause_on_elicitation=True)`, an agent's run now also pauses when an MCP tool asks the user to open a link, such as a sign-in or payment page. The requirement shows the links in `tool_execution.url_requests` and `needs_url_action` is true, and `confirm()` or `reject()` sends the answer back to the server, which may ask again. See [cookbook](https://github.com/agno-agi/agno/blob/main/cookbook/91_tools/mcp/elicitation/url_mode/link_run.py).
> - **Slack Generated Views**: The Slack bot can now reply with native Slack views: metrics, bar, line, area and pie charts, tables, and follow-up choices that the person who asked can click. On by default; set `Slack(..., generated_views=False)` to turn it off.
> **Improvements:**
> …

### [v3.3.3](https://github.com/agno-agi/agno/releases/tag/v3.3.3)
<sub>2026-12-11 · 20d ago</sub>

> **Changelog**
> **New Features**
> - **Human-in-the-loop MCP elicitation:** `MCPTools(pause_on_elicitation=True)` pauses an Agent run when an MCP server requests input. The requested fields appear as standard user-input requirements, and `continue_run` / `acontinue_run` sends the answers back to the same MCP call, including repeated requests. Elicitation handlers also receive `run_context`. ([#12234](https://github.com/agno-agi/agno/pull/12234))
> - **Composable Company Routine skills:** `Routine.skills` selects ordered packaged skills for Python/YAML declarations, HTTP creation, and sync/async Company tools. The release includes `scan-sources` for discovery and coverage reporting and `propose-task` for evidence-backed proposals. Existing templates and explicit instructions remain compatible. ([#12341](https://github.com/agno-agi/agno/pull/12341))
> - **Routine skill discovery:** `GET /config` exposes the names and descriptions of built-in Routine skills through `company.routine_skills`, allowing clients to build a skill picker without hardcoding available skills. ([#12355](https://github.com/agno-agi/agno/pull/12355))
> - **Checkpoint-aware queue retries:** durable-queue retries for Agents and Teams using `checkpoint="tool-batch"` resume from the latest completed tool-batch checkpoint under the same run ID instead of restarting the whole run. Reclaims, errors, timeouts, shutdown requeues, and operator requeues are supported. ([#12074](https://github.com/agno-agi/agno/pull/12074))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [feat: add a standalone tiktoken extra (#12802)](https://github.com/agno-agi/agno/commit/f68c2e1da859a14bd54e355b149e31d90e839548) | ashpreetbedi |
| 2027-01-01 | [[cookbook] Add ViewChat OpenInference observability example (#12783)](https://github.com/agno-agi/agno/commit/665830a3d6ceaac951d3408401d200e0142a3e09) | uriva |
| 2027-01-01 | [feat: discover, ingest and refresh selected knowledge pages (#12788)](https://github.com/agno-agi/agno/commit/d3665b3700a5df435cb77378d81c7277274ce13c) | ashpreetbedi |
| 2026-12-31 | [feat: add WebsiteKnowledge for synchronized website search and readin…](https://github.com/agno-agi/agno/commit/f4c67f9754b6dc0fe6686e6aaa3a5b961a148ee0) | ashpreetbedi |
| 2026-12-31 | [fix: persist cancellation of queued workflow continuations (#12792)](https://github.com/agno-agi/agno/commit/5a08836a2ff6f4268112ad4f93175429e97bf59a) | kausmeows |
| 2026-12-31 | [fix: populate session_state on TeamRunCompletedEvent (#7671)](https://github.com/agno-agi/agno/commit/f77990f802c670e022a32976353f08c925565791) | rodrigocoliveira |
| 2026-12-31 | [fix: forward limit as keyword argument in Reranker.arerank (#12242)](https://github.com/agno-agi/agno/commit/f5a928e4f3b3903c3976ddec9a86578d34777219) | themanoj-025 |
| 2026-12-31 | [[fix] Sort SQLite knowledge contents with asc()/desc() (#12641)](https://github.com/agno-agi/agno/commit/7553dd73e591087433e4b029712b6e1fe6a50f9d) | kun654 |
| 2026-12-31 | [cookbook: Add Unstructured Transform MCP example for hosted document …](https://github.com/agno-agi/agno/commit/4edb8ccccdf01bf72d4a7acf06cf4521e11360d9) | ryannikolaidis |
| 2026-12-31 | [chore: release 3.3.7 (#12780)](https://github.com/agno-agi/agno/commit/10852708ffd69dcdc11dafb07d81c5c8bfb041b0) | ysolanky |

[See all commits ↗](https://github.com/agno-agi/agno/commits)

## ⬇️ Get it

```bash
git clone https://github.com/agno-agi/agno.git
```
