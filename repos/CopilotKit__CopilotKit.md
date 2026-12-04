# CopilotKit/CopilotKit

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/CopilotKit/CopilotKit)

> The Frontend Stack for Agents & Generative UI. React, Angular, Mobile, Slack, and more.  Makers of the AG-UI Protocol

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Add in-app AI copilots/agents to React apps |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 39.1k |
| 🍴 **Forks** | 4.9k |
| 🐞 **Open issues + PRs** | [501](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 915.8 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · today</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

### [svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.0)
<sub>2026-12-03 · today</sub>

> This is the first release of `@copilotkit/svelte`, a community-maintained Svelte 5 integration for CopilotKit. It brings the same Copilot Runtime and AG-UI streaming model used across CopilotKit's other frontends to Svelte, with an API that follows Svelte 5 conventions.
> **Features**
> **Initial Svelte 5 SDK (#5905)**
> `@copilotkit/svelte` provides a reactive integration for building AI agent experiences in Svelte, including:
> - **Prebuilt chat UI** — inline `CopilotChat`, plus popup and sidebar surfaces that stay mounted while closed to preserve thread state. Includes streaming Markdown with syntax-highlighted code blocks, message controls, and keyboard/dialog accessibility.
> - **Frontend tools and agent context** — `registerFrontendTool` and `connectAgentContext`, with registrations that clean up alongside their components.
> …

### [v1.91.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.91.0)
<sub>2026-12-01 · 2d ago</sub>

> This release adds opt-in WebMCP exposure for frontend tools, brings pagination to thread message reads, and fixes reconnection and metadata-preservation bugs.

### [v1.90.2](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.90.2)
<sub>2026-11-23 · 10d ago</sub>

> This is a maintenance release that keeps all `monorepo` lane packages in sync at version `1.90.2`. There are no functional changes since the previous release.

### [channels/v0.13.0](https://github.com/CopilotKit/CopilotKit/releases/tag/channels/v0.13.0)
<sub>2026-11-23 · 10d ago</sub>

> This release improves the reliability of approval resumes and interactive pickers across multiple processes and replicas. It also improves resilience when Intelligence thread history fails to replay.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [chore: release svelte v0.1.1 (#8638)](https://github.com/CopilotKit/CopilotKit/commit/bc070aec45d37456b923afca6db34ed786d50ce3) | BenTaylorDev |
| 2026-12-03 | [chore: release svelte v0.1.1](https://github.com/CopilotKit/CopilotKit/commit/2b45b1af33b8bdef16a5b69c0206ee6fe68d27ca) | BenTaylorDev |
| 2026-12-03 | [fix(svelte): run CopilotChat on the shared agent, as React does (#8637)](https://github.com/CopilotKit/CopilotKit/commit/f82d8d031f18fab36fd4a06f7da1d3ec6cfc5d2a) | BenTaylorDev |
| 2026-12-03 | [fix(svelte): ship svelte-package output so the package works from npm…](https://github.com/CopilotKit/CopilotKit/commit/abc83f5606f5f8b3ff5a2412e42ee8ceeee26a1c) | BenTaylorDev |
| 2026-12-03 | [fix(svelte): run CopilotChat on the shared agent, as React does](https://github.com/CopilotKit/CopilotKit/commit/11bf6f42bcc46fcf9f5e3d246960ee3066237914) | BenTaylorDev |
| 2026-12-03 | [fix(svelte): ship svelte-package output so the package works from npm](https://github.com/CopilotKit/CopilotKit/commit/b3898bbacbd3b9635d00e03cb6411045cc899ad5) | BenTaylorDev |
| 2026-12-03 | [chore: release svelte v0.1.0 (#8631)](https://github.com/CopilotKit/CopilotKit/commit/53cd91beca82eaef38a1505fb93128e76069fc4f) | BenTaylorDev |
| 2026-12-03 | [docs: name the LangGraph integration LangChain, and use LangSmith Dep…](https://github.com/CopilotKit/CopilotKit/commit/1d919d27c551b5cd5f028a9b6d554fda1301548a) | BenTaylorDev |
| 2026-12-03 | [chore: release svelte v0.1.0](https://github.com/CopilotKit/CopilotKit/commit/ef4ec71a7730e2228a2f696bf21cb81ba3a96362) | BenTaylorDev |
| 2026-12-03 | [feat(release): add an independent svelte release scope (#8630)](https://github.com/CopilotKit/CopilotKit/commit/72d3f36ea508355ad754ccfb7b581faf3e282671) | BenTaylorDev |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
