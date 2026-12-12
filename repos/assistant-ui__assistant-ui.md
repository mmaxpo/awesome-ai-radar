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
| 🐞 **Open issues + PRs** | [27](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 278.7 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · 2d ago</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · 2d ago</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

### [pypi/assistant-stream@0.0.40](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.40)
<sub>2026-12-10 · 2d ago</sub>

> **What's Changed**
> * chore: update versions by @github-actions[bot] in https://github.com/assistant-ui/assistant-ui/pull/11258
> * fix(setup-agent): preserve quoted multiline dotenv values by @rupic-app[bot] in https://github.com/assistant-ui/assistant-ui/pull/11257
> * fix(with-pydantic-ai-durable): create IDs on plain HTTP by @okisdev in https://github.com/assistant-ui/assistant-ui/pull/11266
> * fix: durable server replies store what the tab stores, signed reasoning included by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11260
> * chore(python): aligns assistant-stream at 0.0.40 by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11273
> …

### [@assistant-ui/react@0.15.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.40)
<sub>2026-12-10 · 2d ago</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - @assistant-ui/core@0.3.40
>   - assistant-cloud@0.3.1

### [@assistant-ui/core@0.3.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.40)
<sub>2026-12-10 · 2d ago</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - assistant-cloud@0.3.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(assistant-stream): durable runs retain approval interrupts (#11277)](https://github.com/assistant-ui/assistant-ui/commit/1c2c9fdbf7146ef3f8f3afaae2166363d0506b57) | Yonom |
| 2026-12-12 | [feat(cloud): keeps superseded replies as branches (#11175)](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) | Yonom |
| 2026-12-12 | [chore(deps): hold vercel updates until trust checks pass (#11201)](https://github.com/assistant-ui/assistant-ui/commit/c84a6a74ffbb43f2cc0858c5d26f7600310cf7f0) | Yonom |
| 2026-12-12 | [ci(workflows): pin updated review and publish actions (#11198)](https://github.com/assistant-ui/assistant-ui/commit/05b68cb3b34d5421dcbc87091111e86fccceda09) | Yonom |
| 2026-12-12 | [feat(docs): embeds appOS examples with appos-host (#11298)](https://github.com/assistant-ui/assistant-ui/commit/e089a7032079cb4a1ceeac28ae5903bdd5098597) | Yonom |
| 2026-12-12 | [test(cloud): drive lease poll timers deterministically (#11276)](https://github.com/assistant-ui/assistant-ui/commit/4db5943d389fdc0b9f1edbd6287fa06354046faf) | Kinfe123 |
| 2026-12-12 | [test(python): catches mismatched reply IDs and post-lease writes (#11…](https://github.com/assistant-ui/assistant-ui/commit/0bb2eb17e41f3dbd21996a72a7f5e255ba5ae288) | dsmolchanov |
| 2026-12-12 | [fix(core): bounds off-page cloud running-thread reads (#11288)](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2) | egg119 |
| 2026-12-12 | [fix(python): preserve saved replies on retry after restart (#11286)](https://github.com/assistant-ui/assistant-ui/commit/0e11301c8bf2ff009a90cd88d3735c1de9e28644) | dsmolchanov |
| 2026-12-12 | [fix(setup): setup CSS builds without undeclared plugins (#11297)](https://github.com/assistant-ui/assistant-ui/commit/687f6edac6da711dca1b74ccc4d0b5becc2039b2) | okisdev |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
