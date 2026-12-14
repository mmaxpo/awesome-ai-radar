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
| ⭐ **Stars** | 121.9k |
| 🍴 **Forks** | 20.4k |
| 🐞 **Open issues + PRs** | [6.9k](https://github.com/paperclipai/paperclip/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 4% · Rust 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-orchestration` `agentic-ai` `ai-agents` `autonomous-agents` `claude-code` `codex` `mcp` `multi-agent` `openclaw` `workflow-automation` `acpx` `ai-engineering` `ai-governance` `ai-tools` `claude` `claude-skills` `hermes` `agent-skills` `llm` `project-management` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-03-02 |
| 📦 **Latest release** | [v2026.1214.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0) — 2026-12-14 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 595.3 MB |
| 🌐 **Website** | https://paperclip.ing |

## 📦 Recent releases

### [v2026.1214.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1214.0)
<sub>2026-12-14 · today</sub>

> **Paperclip v2026.1214.0**
> > Released: 2026-12-14
> Paperclip v2026.1214.0 carries 376 commits, promoted from `2026.1209.0-beta.0`. This is a quality release on top of v2026.1207.0: the board gets noticeably faster on large companies, task lists page through everything instead of stopping at 100 rows, and the sidebar's Recents now follow you across browsers. Composers learn proper list editing and remember your model and effort, you can change a task's status straight from the breadcrumb, Stop works while a run is still getting ready, and LinkedIn, SpreadJam, and Okara join the plugin catalog. Underneath, a long tail of contributed fixes lands across the Claude, Codex, Gemini, Pi, Hermes, OpenCode, and OpenClaw harnesses, the CLI, and Windows hosts.
> **Highlights**
> - **A faster board.** Task lists, the Mine inbox, attention summaries, chat loading, live runs, recent tasks, project lists, search, and the budget overview do less database work per request, and the UI stops refetching everything after a reload or a burst of activity on another page. Four migrations add the supporting indexes online (see the Upgrade Guide). ([#23893](https://github.com/paperclipai/paperclip/pull/23893), [#23890](https://github.com/paperclipai/paperclip/pull/23890), [#23943](https://github.com/paperclipai/paperclip/pull/23943), [#23750](https://github.com/paperclipai/paperclip/pull/23750), [#23850](https://github.com/paperclipai/paperclip/pull/23850), [#23946](https://github.com/paperclipai/paperclip/pull/23946), [#23854](https://github.com/paperclipai/paperclip/pull/23854), [#23897](https://github.com/paperclipai/paperclip/pull/23897), [#24007](https://github.com/paperclipai/paperclip/pull/24007), [#23875](https://github.com/paperclipai/paperclip/pull/23875))
> - **Every task list pages.** Personal, organization, status, archive, classic, and sandbox task lists share one pagination control; Recent, Unread, and Everything page through all touched tasks instead of a shared 100-task cutoff, Unread is filtered on the server before paging, and Blocked gets older pages. Loaded rows stay visible while a later page loads or fails, with a retry button. ([#23564](https://github.com/paperclipai/paperclip/pull/23564))
> …

### [v2026.1202.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1202.0)
<sub>2026-12-03 · 11d ago</sub>

> **Paperclip v2026.1202.0**
> > Released: 2026-12-02
> Paperclip v2026.1202.0 carries 1,222 commits, promoted from `2026.1120.0-beta.0`. The headline is reliability you can see: when a run is cut off and cannot resume exactly, the task now continues in a fresh run from its last saved work, restarts and deploys no longer spend the failure budget, and Retry, queue position, and a new **Move it forward now** action say what will actually happen. Around that: connected apps become first-class in task chat — interactive MCP App widgets, app questions answered in chat, live tool progress, and app-published skills — plus Tailscale networks for SSH environments, plugin-provided connectors, Fable 5.2 and GPT-6.2, a redesigned Routines page and Settings → Secrets, Inbox requests you can claim and transfer, per-agent interaction permissions, and Claude runs that wait for their own background commands. Underneath, the server does much less database and memory work per active agent, and remote sandbox follow-ups default to a warm sandbox.
> **Breaking Changes**
> - **Assistant connections (MCP) are always on.** The experimental `enablePublicMcp` setting is retired: its default is now `true`, a stored or patched `false` is ignored, and the Experimental toggle and enable prompts are gone. Any authenticated instance with a valid public URL now serves `/mcp/paperclip` discovery, OAuth, and tools without a setup step; a connection still exists only after a person approves OAuth consent for one company, and that person or an admin can revoke it. There is no instance-wide switch to turn the endpoint off, so if you had kept it off deliberately, restrict `/mcp/paperclip` at your reverse proxy. ([#22015](https://github.com/paperclipai/paperclip/pull/22015))
> - **Native tasks with pull request deliverables stay open until the PR is merged.** Before accepting Done, the server checks every non-archived `pull_request` work product and GitHub PR artifact against GitHub, and only a verified merge passes; open, draft, closed-unmerged, unavailable, or malformed PRs keep the task open with corrective feedback and the existing bounded continuation. Entering a configured review stage does not require a merge, PR links mentioned only in prose are not deliverables, no human approval step is added, and tasks already finished are not touched. ([#22244](https://github.com/paperclipai/paperclip/pull/22244))
> …

### [v2026.1207.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1207.0)
<sub>2026-12-08 · 6d ago</sub>

> **Paperclip v2026.1207.0**
> > Released: 2026-12-07
> Paperclip v2026.1207.0 carries 465 commits, promoted from `2026.1203.0-beta.0`. The headline is a headless way to run a board: the `paperclipai` package now also installs a `pc` command and a `paperclipai/sdk` export, with channels, claimable task queues with leases, compare-and-swap labels, and versioned result schemas, all usable from the CLI, the API, and the public MCP tools. Around that: Google Antigravity becomes a regular harness choice, the AWS connector and GitHub review bots leave Experimental, Connectors becomes a Plugins marketplace, runs show which startup step they are on instead of "Thinking", personal archiving returns to task views, artifact comments get one-tap reactions, and the board works properly on phones. Google Workspace connections now delete content read from Google when access ends and keep Google technical information for at most 30 days.
> **Breaking Changes**
> - **Deployment-wide OAuth clients are sent only to the provider they are configured for.** `PAPERCLIP_TOOL_OAUTH_CLIENT_ID`/`_SECRET` and the per-provider `PAPERCLIP_TOOL_OAUTH_<PROVIDER>_CLIENT_ID`/`_SECRET` now apply only to gallery apps, and the secret goes only to the app's pinned token endpoint or a token endpoint on the same host as its fixed URLs. A pasted custom MCP server no longer receives the deployment client and fails with `oauth_instance_client_endpoint_mismatch`; add an OAuth client on that connection instead. ([#22649](https://github.com/paperclipai/paperclip/pull/22649))
> **Highlights**
> …

### [v2026.1117.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1117.0)
<sub>2026-11-18 · 26d ago</sub>

> **Paperclip v2026.1117.0**
> > Released: 2026-11-17
> Paperclip v2026.1117.0 carries 1,586 commits, promoted from `2026.1110.0-beta.0`. The headline is a new default workspace: the Coordinator layout and Agent Chat are now standard, and task chat shows what a Runner agent actually did — its plan, inline diffs, tool calls, subagents, and a plan you can approve. Around that: agents that can set up connections within delegated authority, a full YAML editor for agent configuration, context-window and usage-limit readouts with a one-click Compact, proactive chat messages and automatic mid-turn steering for Codex and Pi, Codex image generation, and 1Password, Supabase, Vercel, and boxd in the catalog. Underneath, Runner runs continue through restarts, crashes, and container redeploys in far more cases, local Codex and OpenCode agents stay warm for much faster follow-ups, sandbox workspaces can survive a server replacement on S3-backed installs, the board keeps working through dropped connections, and run logs and skill packages move out of PostgreSQL into your configured storage.
> **Breaking Changes**
> - **The built-in Google Workspace connector is off by default.** While Paperclip's Google app verification is pending, the unified Google Workspace connection introduced in v2026.1106.0 is gated behind a new experimental setting: with it off, the connector is hidden from Apps and its setup, discovery, and tool execution are blocked — including connections saved on v2026.1106.0 — and the Composio and Arcade Google apps appear instead. To keep a Google Workspace connection working, turn on **Settings → Experimental → Google Workspace connector (Paperclip)** (`enableGoogleWorkspaceConnector`). ([#19247](https://github.com/paperclipai/paperclip/pull/19247))
> - **Every subtask gets its own execution workspace.** Child tasks no longer share the parent's checkout, branch, or unmerged changes, on every creation path (API, `create_task`, chat suggestions, plugins, and the New sub-task dialog); `inheritExecutionWorkspaceFromIssueId` now copies only the project and workspace strategy, and an ancestor's `executionWorkspaceId` passed on create is dropped. A child an older release bound to its parent's workspace moves to its own workspace on its next run. Work that relied on a child editing the parent's checkout must merge or push through Git; unrelated tasks can still share a workspace through an explicit `existing` selection. ([#19860](https://github.com/paperclipai/paperclip/pull/19860))
> …

### [v2026.1106.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1106.0)
<sub>2026-11-06 · 1mo ago</sub>

> **Paperclip v2026.1106.0**
> > Released: 2026-11-06
> Paperclip v2026.1106.0 carries 515 commits, promoted from `2026.1023.0-beta.0`. The headline is that the Paperclip Runner is now the default for new agents: new Claude, Codex, OpenCode, and Pi agents start on the native Runner on qualified macOS and Linux hosts, existing agents get a one-click "Upgrade runner" action, and GitHub Copilot joins as a native harness. Around that: project repositories that automatically become skill sources, model-backed prompt injection prevention, agent observability to Braintrust or any OTLP endpoint, a unified Google Workspace connection, bulk edits on the Agents roster, workspaces that compact and expire themselves with encrypted restore points, and Grok Bot and Muse as experimental Runner providers. Underneath, server restarts report ready sooner, the Docker image boots from a precompiled bundle, task pages load faster, and more background services stop polling the database.
> **Breaking Changes**
> - **The Pipelines experiment is removed.** Pipeline boards, stage settings, case automation, review queues, the `pipelines` CLI commands, the `pipelines:write` permission, the `enablePipelines` setting, and the `linkedCases` field on task detail are gone; Cases and Routines remain. Existing pipeline tables and records are preserved untouched and a stored `enablePipelines` value is ignored. ([#16834](https://github.com/paperclipai/paperclip/pull/16834))
> - **Run failures no longer reach Sentry by default.** A backend DSN alone no longer reports agent run failures. Set `PAPERCLIP_SENTRY_RUN_FAILURES=unexpected` to keep the previous filtered policy or `all` to report every failed or timed-out run; the default is `off`. ([#16300](https://github.com/paperclipai/paperclip/pull/16300))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(heartbeat): retry an unfinished remote project auth check before …](https://github.com/paperclipai/paperclip/commit/f8dbf8b39a9d5d2a7766b51be27c3b8dcfd19af6) | paperclipbugbot |
| 2026-12-14 | [chore(deps): raise patched floors for msal-node, tar, ws and dev form…](https://github.com/paperclipai/paperclip/commit/9214c744a6166ac7bd7e44f08c5663d1298cb603) | cryppadotta |
| 2026-12-14 | [fix(ssh): retry an unreachable SSH host during lease acquisition as a…](https://github.com/paperclipai/paperclip/commit/191598f9f1b47f1ee38bb7d95540d1bc84970ac5) | paperclipbugbot |
| 2026-12-14 | [build(docker): refresh OS packages and pin gh and Tailscale to curren…](https://github.com/paperclipai/paperclip/commit/b797d9a6183d4652f8736c0e3239ed8a6fbe989c) | cryppadotta |
| 2026-12-14 | [fix(ui): report which overlay failed when a deferred dialog crashes (…](https://github.com/paperclipai/paperclip/commit/81224ab75d7e18ee465fd0d121d4c2007e0c7ca3) | paperclipbugbot |
| 2026-12-14 | [fix(ui): remove status badge from Projects page rows (#25169)](https://github.com/paperclipai/paperclip/commit/35cce26303760ef80901bd008ada9a345725d0aa) | cryppadotta |
| 2026-12-14 | [fix(ui): drop uncaught errors from scripts WebKit attributes to the p…](https://github.com/paperclipai/paperclip/commit/189a1f183ba35810c0f100b3a57f676963920531) | paperclipbugbot |
| 2026-12-14 | [fix(realtime): accept live-events credentials only from headers (#25153)](https://github.com/paperclipai/paperclip/commit/de99dfce7c3ff6dee8049b67335012ed8fcdcc39) | cryppadotta |
| 2026-12-14 | [fix(auth): add a switch that closes password auth routes (#25152)](https://github.com/paperclipai/paperclip/commit/799447f536298d66bf0cff617b39d78715cde601) | cryppadotta |
| 2026-12-14 | [Accept a per-workspace Cloud server credential and pin trusted header…](https://github.com/paperclipai/paperclip/commit/f714ea450e3c9631e1fd64799bfc631673d9b124) | cryppadotta |

[See all commits ↗](https://github.com/paperclipai/paperclip/commits)

## ⬇️ Get it

```bash
git clone https://github.com/paperclipai/paperclip.git
```
