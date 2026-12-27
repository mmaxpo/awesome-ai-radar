# paperclipai/paperclip

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/paperclipai/paperclip)

> The open-source app everyone uses to manage agents at work

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Framework for running an organization of agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 124.7k |
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [7.0k](https://github.com/paperclipai/paperclip/issues) |
| 💻 **Languages** | TypeScript 93% · JavaScript 3% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-orchestration` `agentic-ai` `ai-agents` `autonomous-agents` `claude-code` `codex` `mcp` `multi-agent` `openclaw` `workflow-automation` `acpx` `ai-engineering` `ai-governance` `ai-tools` `claude` `claude-skills` `hermes` `agent-skills` `llm` `project-management` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-03-02 |
| 📦 **Latest release** | [v2026.1221.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 676.0 MB |
| 🌐 **Website** | https://paperclip.ing |

## 📦 Recent releases

### [v2026.1221.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0)
<sub>2026-12-22 · 4d ago</sub>

> **Paperclip v2026.1221.0**
> > Released: 2026-12-21
> Paperclip v2026.1221.0 carries 292 commits on top of v2026.1214.0. Companies get hard execution guardrails: a cap on attempted runs, an Emergency STOP that verifies everything actually stopped, and a subscription-only AI billing policy. Tags and key-value labels merge into one color-coded Labels control, question cards accept a written answer and screenshots on every choice, and ten more native connectors join the catalog, among them HubSpot, Figma, Dropbox, Trello, Attio, and Canva. Speko voice calls leave the experimental list. Underneath, the Mine inbox, task detail, sidebar badges, and dashboard do less database work per request.
> **Highlights**
> - **Execution guardrails for a company.** Budget policies can now cap *attempted runs* over a rolling 24-hour, 72-hour, or 7-day window, alongside the existing spend budgets; the count survives restarts and a hit cap opens a budget incident like a spend overrun. Company settings gain an **Emergency STOP** that blocks new starts and retries, cancels queued and running work, terminates active Daytona sandboxes, and keeps the board online so you can see the stop proof (zero active runs, leases, and sandboxes, or which sandbox terminations are still unconfirmed); the stop persists across restarts. A new **AI billing policy** can be set to subscription-only, which refuses metered API-key connections when an agent binds or a run is admitted, with no paid fallback; the default stays "paid allowed". ([#24666](https://github.com/paperclipai/paperclip/pull/24666))
> - **One Labels control, with colors.** Tags and `key=value` labels are now a single Labels surface across the properties pane, task rows, filters, and comments, and both tags and individual `key=value` options can take a color from a 16-swatch palette. Existing tags keep working, including `?labelId` filters and the label REST API; if a tag and a valued label share a key, the valued label wins. New labels show up right away without a reload. ([#24564](https://github.com/paperclipai/paperclip/pull/24564), [#24600](https://github.com/paperclipai/paperclip/pull/24600))
> …

### [v2026.1214.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0)
<sub>2026-12-14 · 12d ago</sub>

> **Paperclip v2026.1214.0**
> > Released: 2026-12-14
> Paperclip v2026.1214.0 carries 376 commits, promoted from `2026.1209.0-beta.0`. This is a quality release on top of v2026.1207.0: the board gets noticeably faster on large companies, task lists page through everything instead of stopping at 100 rows, and the sidebar's Recents now follow you across browsers. Composers learn proper list editing and remember your model and effort, you can change a task's status straight from the breadcrumb, Stop works while a run is still getting ready, and LinkedIn, SpreadJam, and Okara join the plugin catalog. Underneath, a long tail of contributed fixes lands across the Claude, Codex, Gemini, Pi, Hermes, OpenCode, and OpenClaw harnesses, the CLI, and Windows hosts.
> **Highlights**
> - **A faster board.** Task lists, the Mine inbox, attention summaries, chat loading, live runs, recent tasks, project lists, search, and the budget overview do less database work per request, and the UI stops refetching everything after a reload or a burst of activity on another page. Four migrations add the supporting indexes online (see the Upgrade Guide). ([#23893](https://github.com/paperclipai/paperclip/pull/23893), [#23890](https://github.com/paperclipai/paperclip/pull/23890), [#23943](https://github.com/paperclipai/paperclip/pull/23943), [#23750](https://github.com/paperclipai/paperclip/pull/23750), [#23850](https://github.com/paperclipai/paperclip/pull/23850), [#23946](https://github.com/paperclipai/paperclip/pull/23946), [#23854](https://github.com/paperclipai/paperclip/pull/23854), [#23897](https://github.com/paperclipai/paperclip/pull/23897), [#24007](https://github.com/paperclipai/paperclip/pull/24007), [#23875](https://github.com/paperclipai/paperclip/pull/23875))
> - **Every task list pages.** Personal, organization, status, archive, classic, and sandbox task lists share one pagination control; Recent, Unread, and Everything page through all touched tasks instead of a shared 100-task cutoff, Unread is filtered on the server before paging, and Blocked gets older pages. Loaded rows stay visible while a later page loads or fails, with a retry button. ([#23564](https://github.com/paperclipai/paperclip/pull/23564))
> …

### [v2026.1202.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1202.0)
<sub>2026-12-03 · 24d ago</sub>

> **Paperclip v2026.1202.0**
> > Released: 2026-12-02
> Paperclip v2026.1202.0 carries 1,222 commits, promoted from `2026.1120.0-beta.0`. The headline is reliability you can see: when a run is cut off and cannot resume exactly, the task now continues in a fresh run from its last saved work, restarts and deploys no longer spend the failure budget, and Retry, queue position, and a new **Move it forward now** action say what will actually happen. Around that: connected apps become first-class in task chat — interactive MCP App widgets, app questions answered in chat, live tool progress, and app-published skills — plus Tailscale networks for SSH environments, plugin-provided connectors, Fable 5.2 and GPT-6.2, a redesigned Routines page and Settings → Secrets, Inbox requests you can claim and transfer, per-agent interaction permissions, and Claude runs that wait for their own background commands. Underneath, the server does much less database and memory work per active agent, and remote sandbox follow-ups default to a warm sandbox.
> **Breaking Changes**
> - **Assistant connections (MCP) are always on.** The experimental `enablePublicMcp` setting is retired: its default is now `true`, a stored or patched `false` is ignored, and the Experimental toggle and enable prompts are gone. Any authenticated instance with a valid public URL now serves `/mcp/paperclip` discovery, OAuth, and tools without a setup step; a connection still exists only after a person approves OAuth consent for one company, and that person or an admin can revoke it. There is no instance-wide switch to turn the endpoint off, so if you had kept it off deliberately, restrict `/mcp/paperclip` at your reverse proxy. ([#22015](https://github.com/paperclipai/paperclip/pull/22015))
> - **Native tasks with pull request deliverables stay open until the PR is merged.** Before accepting Done, the server checks every non-archived `pull_request` work product and GitHub PR artifact against GitHub, and only a verified merge passes; open, draft, closed-unmerged, unavailable, or malformed PRs keep the task open with corrective feedback and the existing bounded continuation. Entering a configured review stage does not require a merge, PR links mentioned only in prose are not deliverables, no human approval step is added, and tasks already finished are not touched. ([#22244](https://github.com/paperclipai/paperclip/pull/22244))
> …

### [v2026.1207.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1207.0)
<sub>2026-12-08 · 19d ago</sub>

> **Paperclip v2026.1207.0**
> > Released: 2026-12-07
> Paperclip v2026.1207.0 carries 465 commits, promoted from `2026.1203.0-beta.0`. The headline is a headless way to run a board: the `paperclipai` package now also installs a `pc` command and a `paperclipai/sdk` export, with channels, claimable task queues with leases, compare-and-swap labels, and versioned result schemas, all usable from the CLI, the API, and the public MCP tools. Around that: Google Antigravity becomes a regular harness choice, the AWS connector and GitHub review bots leave Experimental, Connectors becomes a Plugins marketplace, runs show which startup step they are on instead of "Thinking", personal archiving returns to task views, artifact comments get one-tap reactions, and the board works properly on phones. Google Workspace connections now delete content read from Google when access ends and keep Google technical information for at most 30 days.
> **Breaking Changes**
> - **Deployment-wide OAuth clients are sent only to the provider they are configured for.** `PAPERCLIP_TOOL_OAUTH_CLIENT_ID`/`_SECRET` and the per-provider `PAPERCLIP_TOOL_OAUTH_<PROVIDER>_CLIENT_ID`/`_SECRET` now apply only to gallery apps, and the secret goes only to the app's pinned token endpoint or a token endpoint on the same host as its fixed URLs. A pasted custom MCP server no longer receives the deployment client and fails with `oauth_instance_client_endpoint_mismatch`; add an OAuth client on that connection instead. ([#22649](https://github.com/paperclipai/paperclip/pull/22649))
> **Highlights**
> …

### [v2026.1117.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1117.0)
<sub>2026-11-18 · 1mo ago</sub>

> **Paperclip v2026.1117.0**
> > Released: 2026-11-17
> Paperclip v2026.1117.0 carries 1,586 commits, promoted from `2026.1110.0-beta.0`. The headline is a new default workspace: the Coordinator layout and Agent Chat are now standard, and task chat shows what a Runner agent actually did — its plan, inline diffs, tool calls, subagents, and a plan you can approve. Around that: agents that can set up connections within delegated authority, a full YAML editor for agent configuration, context-window and usage-limit readouts with a one-click Compact, proactive chat messages and automatic mid-turn steering for Codex and Pi, Codex image generation, and 1Password, Supabase, Vercel, and boxd in the catalog. Underneath, Runner runs continue through restarts, crashes, and container redeploys in far more cases, local Codex and OpenCode agents stay warm for much faster follow-ups, sandbox workspaces can survive a server replacement on S3-backed installs, the board keeps working through dropped connections, and run logs and skill packages move out of PostgreSQL into your configured storage.
> **Breaking Changes**
> - **The built-in Google Workspace connector is off by default.** While Paperclip's Google app verification is pending, the unified Google Workspace connection introduced in v2026.1106.0 is gated behind a new experimental setting: with it off, the connector is hidden from Apps and its setup, discovery, and tool execution are blocked — including connections saved on v2026.1106.0 — and the Composio and Arcade Google apps appear instead. To keep a Google Workspace connection working, turn on **Settings → Experimental → Google Workspace connector (Paperclip)** (`enableGoogleWorkspaceConnector`). ([#19247](https://github.com/paperclipai/paperclip/pull/19247))
> - **Every subtask gets its own execution workspace.** Child tasks no longer share the parent's checkout, branch, or unmerged changes, on every creation path (API, `create_task`, chat suggestions, plugins, and the New sub-task dialog); `inheritExecutionWorkspaceFromIssueId` now copies only the project and workspace strategy, and an ancestor's `executionWorkspaceId` passed on create is dropped. A child an older release bound to its parent's workspace moves to its own workspace on its next run. Work that relied on a child editing the parent's checkout must merge or push through Git; unrelated tasks can still share a workspace through an explicit `existing` selection. ([#19860](https://github.com/paperclipai/paperclip/pull/19860))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(server): preserve secret preflight error codes and classify as mi…](https://github.com/paperclipai/paperclip/commit/9f49a087ceb499522869d86a4f0e81a3a9cbae5e) | cryppadotta |
| 2026-12-27 | [fix(native-runtime): retry transient 40P01 deadlocks in API capture r…](https://github.com/paperclipai/paperclip/commit/4f3482e26845faf517b77c88cefbfd636cdb5de6) | cryppadotta |
| 2026-12-27 | [fix(native-runtime): preserve plugin task settled exit proof and erro…](https://github.com/paperclipai/paperclip/commit/08dc108295c2c017a2082df5cbd50c22c9701517) | cryppadotta |
| 2026-12-27 | [fix(native-runtime): record which predecessor status left an exact re…](https://github.com/paperclipai/paperclip/commit/50ddda90425bd35891692cb0fc9b3decbc788810) | paperclipbugbot |
| 2026-12-27 | [fix(heartbeat): keep a resumed native run waiting when its reviewed c…](https://github.com/paperclipai/paperclip/commit/75770b234f0a28286374061ee8c2eb0d83d6cf83) | paperclipbugbot |
| 2026-12-27 | [fix(server): name the scheduled-retry check in receipt-limit stop rep…](https://github.com/paperclipai/paperclip/commit/14e0591eb23616f36771556e5c9eb1e051c75925) | paperclipbugbot |
| 2026-12-27 | [feat(inbox): add an employee-only three-column decision inbox (#27403)](https://github.com/paperclipai/paperclip/commit/eebc152edba9a237a9832a079c96e0f6c18e392c) | scotttong |
| 2026-12-27 | [fix(native-runtime): name retained Runner state evidence when a suspe…](https://github.com/paperclipai/paperclip/commit/e598764b711b8059902f3cd74f53cfd2b0e7cb2c) | paperclipbugbot |
| 2026-12-27 | [fix(github): settle a follow-up from the run that took it as its obje…](https://github.com/paperclipai/paperclip/commit/c77a4386d5debde5e92ad0639729b8e459a19fb1) | paperclipbugbot |
| 2026-12-27 | [fix(runner): derive outbound WSS URL from HTTPS PAPERCLIP_PUBLIC_URL …](https://github.com/paperclipai/paperclip/commit/3c55edb9311cd95fb80b2139d16b1073e85250ce) | cryppadotta |

[See all commits ↗](https://github.com/paperclipai/paperclip/commits)

## ⬇️ Get it

```bash
git clone https://github.com/paperclipai/paperclip.git
```
