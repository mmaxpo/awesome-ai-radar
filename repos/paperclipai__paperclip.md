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
| ⭐ **Stars** | 120.7k |
| 🍴 **Forks** | 20.2k |
| 🐞 **Open issues + PRs** | [6.8k](https://github.com/paperclipai/paperclip/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 4% · Rust 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-orchestration` `agentic-ai` `ai-agents` `autonomous-agents` `claude-code` `codex` `mcp` `multi-agent` `openclaw` `workflow-automation` `acpx` `ai-engineering` `ai-governance` `ai-tools` `claude` `claude-skills` `hermes` `agent-skills` `llm` `project-management` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-03-02 |
| 📦 **Latest release** | [v2026.1202.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1202.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 587.5 MB |
| 🌐 **Website** | https://paperclip.ing |

## 📦 Recent releases

### [v2026.1202.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1202.0)
<sub>2026-12-03 · 6d ago</sub>

> **Paperclip v2026.1202.0**
> > Released: 2026-12-02
> Paperclip v2026.1202.0 carries 1,222 commits, promoted from `2026.1120.0-beta.0`. The headline is reliability you can see: when a run is cut off and cannot resume exactly, the task now continues in a fresh run from its last saved work, restarts and deploys no longer spend the failure budget, and Retry, queue position, and a new **Move it forward now** action say what will actually happen. Around that: connected apps become first-class in task chat — interactive MCP App widgets, app questions answered in chat, live tool progress, and app-published skills — plus Tailscale networks for SSH environments, plugin-provided connectors, Fable 5.2 and GPT-6.2, a redesigned Routines page and Settings → Secrets, Inbox requests you can claim and transfer, per-agent interaction permissions, and Claude runs that wait for their own background commands. Underneath, the server does much less database and memory work per active agent, and remote sandbox follow-ups default to a warm sandbox.
> **Breaking Changes**
> - **Assistant connections (MCP) are always on.** The experimental `enablePublicMcp` setting is retired: its default is now `true`, a stored or patched `false` is ignored, and the Experimental toggle and enable prompts are gone. Any authenticated instance with a valid public URL now serves `/mcp/paperclip` discovery, OAuth, and tools without a setup step; a connection still exists only after a person approves OAuth consent for one company, and that person or an admin can revoke it. There is no instance-wide switch to turn the endpoint off, so if you had kept it off deliberately, restrict `/mcp/paperclip` at your reverse proxy. ([#22015](https://github.com/paperclipai/paperclip/pull/22015))
> - **Native tasks with pull request deliverables stay open until the PR is merged.** Before accepting Done, the server checks every non-archived `pull_request` work product and GitHub PR artifact against GitHub, and only a verified merge passes; open, draft, closed-unmerged, unavailable, or malformed PRs keep the task open with corrective feedback and the existing bounded continuation. Entering a configured review stage does not require a merge, PR links mentioned only in prose are not deliverables, no human approval step is added, and tasks already finished are not touched. ([#22244](https://github.com/paperclipai/paperclip/pull/22244))
> …

### [v2026.1207.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1207.0)
<sub>2026-12-08 · yesterday</sub>

> **Paperclip v2026.1207.0**
> > Released: 2026-12-07
> Paperclip v2026.1207.0 carries 465 commits, promoted from `2026.1203.0-beta.0`. The headline is a headless way to run a board: the `paperclipai` package now also installs a `pc` command and a `paperclipai/sdk` export, with channels, claimable task queues with leases, compare-and-swap labels, and versioned result schemas, all usable from the CLI, the API, and the public MCP tools. Around that: Google Antigravity becomes a regular harness choice, the AWS connector and GitHub review bots leave Experimental, Connectors becomes a Plugins marketplace, runs show which startup step they are on instead of "Thinking", personal archiving returns to task views, artifact comments get one-tap reactions, and the board works properly on phones. Google Workspace connections now delete content read from Google when access ends and keep Google technical information for at most 30 days.
> **Breaking Changes**
> - **Deployment-wide OAuth clients are sent only to the provider they are configured for.** `PAPERCLIP_TOOL_OAUTH_CLIENT_ID`/`_SECRET` and the per-provider `PAPERCLIP_TOOL_OAUTH_<PROVIDER>_CLIENT_ID`/`_SECRET` now apply only to gallery apps, and the secret goes only to the app's pinned token endpoint or a token endpoint on the same host as its fixed URLs. A pasted custom MCP server no longer receives the deployment client and fails with `oauth_instance_client_endpoint_mismatch`; add an OAuth client on that connection instead. ([#22649](https://github.com/paperclipai/paperclip/pull/22649))
> **Highlights**
> …

### [v2026.1117.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1117.0)
<sub>2026-11-18 · 20d ago</sub>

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

### [v2026.1012.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1012.0)
<sub>2026-10-12 · 1mo ago</sub>

> **Paperclip v2026.1012.0**
> > Released: 2026-10-12
> Paperclip v2026.1012.0 carries 130 commits, promoted from `2026.1006.0-beta.0`. The headline is that outside assistants can now join your team: Claude Code, Codex, OpenCode, and any MCP client can connect to Paperclip as a signed-in person, review work, and delegate tasks, all behind an experimental setting. Around that: Chat leads the navigation with each agent's tasks and artifacts beside the conversation, the Connections catalog pulls in accounts you already linked in Composio and Arcade, connections carry usage instructions that reach your agents automatically, Claude Sonnet 5.5 and GPT-6.1 Sol arrive with refreshed harnesses, and agents can safely update company skills. Underneath, Codex runs survive server restarts and model-capacity errors, workspace restore locks move to crash-safe SQLite file locks, and default agent instructions shrink to a fraction of their former size.
> **Breaking Changes**
> - **Workspace restore locks change protocol; stop every old process before upgrading.** Restore and agent-file collection locks are now OS-backed SQLite file locks under `<instance root>/locks/directory-merge/`, released by the kernel when a process crashes. Old and new versions must not write to the same instance root at once: drain and stop all old server and worker processes (including other hosts or containers) before upgrading or rolling back, then move any leftover legacy `<hash>.lock/` directories to a scratch location. Never delete or move the new `.lock.sqlite` files. See `doc/workspace-restore-locks.md`. ([#14869](https://github.com/paperclipai/paperclip/pull/14869))
> - **Stored tool grants are enforced as written.** A grant whose `scope.allow` list does not match a tool, connection, or application no longer falls through to a broader policy; grants with unknown selectors or malformed restrictions now deny access. Review custom grants after upgrading if an agent loses a tool it previously used. ([#14915](https://github.com/paperclipai/paperclip/pull/14915))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Prepare JavaScript worktrees without fetching Rust (#24354)](https://github.com/paperclipai/paperclip/commit/dd61a1fcadf53d97ac3952b4aaec65cff2a7e78a) | nickyleach |
| 2026-12-09 | [docs(release): stable notes for the 2026.1209.0-beta.0 soak (v2026.12…](https://github.com/paperclipai/paperclip/commit/f7af6cb283b18526fd29f8856144d0f2d3aff38c) | devinfoley |
| 2026-12-09 | [feat(ui): add configure kebab menu to chat list agent rows (#24348)](https://github.com/paperclipai/paperclip/commit/0111a1e561f0aca59a73e86a43daf6d551059eea) | cryppadotta |
| 2026-12-09 | [fix(sentry): report a native Runner mismatch only after its wait deci…](https://github.com/paperclipai/paperclip/commit/eb790a579a33d35a90ac94e3e700a3c1246cd62d) | paperclipbugbot |
| 2026-12-09 | [fix(ui): add decision card and stage fencing for human review and app…](https://github.com/paperclipai/paperclip/commit/77b1ae22b20122326a36c88a6fa9e2bfc41d2345) | cryppadotta |
| 2026-12-09 | [feat(ui): add animated connecting card to managed Slack setup (#24329)](https://github.com/paperclipai/paperclip/commit/1c85fed944da94eb1fced2fcc23861c580a2acbc) | cryppadotta |
| 2026-12-09 | [fix(server): use live claimed Cloud origin for public MCP connections…](https://github.com/paperclipai/paperclip/commit/c2f2ffebb83aa68f8703bc632241ba1bae97dd91) | cryppadotta |
| 2026-12-09 | [fix(ui): ignore WebGL context restore on a character canvas whose ren…](https://github.com/paperclipai/paperclip/commit/6bbfbe30d26cf2024020f0d037906948b5386f2b) | paperclipbugbot |
| 2026-12-09 | [fix(ui): show platform icon in chat-channel task header (#24342)](https://github.com/paperclipai/paperclip/commit/105f608bf2a7ba3311e5799fa1c6627af77fe9e6) | cryppadotta |
| 2026-12-09 | [fix(recovery): recover in_progress issues stranded after a succeeded …](https://github.com/paperclipai/paperclip/commit/fb411bc615ab4922a7300f45d0bc8b5c9cabdfb5) | cryppadotta |

[See all commits ↗](https://github.com/paperclipai/paperclip/commits)

## ⬇️ Get it

```bash
git clone https://github.com/paperclipai/paperclip.git
```
