# assistant-ui/assistant-ui

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/assistant-ui/assistant-ui)

> Typescript/React Library for AI Chat 💬🚀

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | React chat UI for AI agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 13.6k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [38](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 278.6 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · yesterday</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · yesterday</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

### [pypi/assistant-stream@0.0.40](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.40)
<sub>2026-12-10 · yesterday</sub>

> **What's Changed**
> * chore: update versions by @github-actions[bot] in https://github.com/assistant-ui/assistant-ui/pull/11258
> * fix(setup-agent): preserve quoted multiline dotenv values by @rupic-app[bot] in https://github.com/assistant-ui/assistant-ui/pull/11257
> * fix(with-pydantic-ai-durable): create IDs on plain HTTP by @okisdev in https://github.com/assistant-ui/assistant-ui/pull/11266
> * fix: durable server replies store what the tab stores, signed reasoning included by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11260
> * chore(python): aligns assistant-stream at 0.0.40 by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11273
> …

### [@assistant-ui/react@0.15.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.40)
<sub>2026-12-10 · yesterday</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - @assistant-ui/core@0.3.40
>   - assistant-cloud@0.3.1

### [@assistant-ui/core@0.3.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.40)
<sub>2026-12-10 · yesterday</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - assistant-cloud@0.3.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(ui): geo map survives unmount during zoom (#11291)](https://github.com/assistant-ui/assistant-ui/commit/ec26e445471cc45e2abd119816d80b36c607b8ae) | Yonom |
| 2026-12-11 | [docs(examples): visitors can try Agentbase in-page (#11287)](https://github.com/assistant-ui/assistant-ui/commit/333e4f98495e6c68ac9898a0b1e8f3a1ff444937) | aiellie |
| 2026-12-11 | [feat(python): durable server runs appear in Assistant Cloud (#11263)](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf) | Yonom |
| 2026-12-11 | [revert: coverage back to two shards (#11283)](https://github.com/assistant-ui/assistant-ui/commit/0e5ccdac1bbe09f2b6d3acabfc10bcc8469e4ca5) | Yonom |
| 2026-12-11 | [ci(coverage): runs coverage on three shards (#11278)](https://github.com/assistant-ui/assistant-ui/commit/63c86e6337b63a971f9c6d1f0eb3711c1acc9ee4) | Kinfe123 |
| 2026-12-11 | [ci(release): the release PR runs the required checks before merge (#1…](https://github.com/assistant-ui/assistant-ui/commit/215eeacf820dff686354a1bd0156cadbe67b987a) | Kinfe123 |
| 2026-12-11 | [fix(core): stop cloud thread polling when disabled or hidden (#11262)](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc) | egg119 |
| 2026-12-10 | [chore: update versions (#11265)](https://github.com/assistant-ui/assistant-ui/commit/fd8b3545b429271862e7a0e9d50728bc07dd2d1e) | github-actions[bot] |
| 2026-12-10 | [chore(python): assistant-stream 0.0.40 (#11273)](https://github.com/assistant-ui/assistant-ui/commit/26340d42b61d16066f8ffed51f34bcc738715afe) | Yonom |
| 2026-12-10 | [fix: durable server replies store what the tab stores, signed reasoni…](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
