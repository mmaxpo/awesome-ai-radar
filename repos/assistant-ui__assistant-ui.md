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
| 🐞 **Open issues + PRs** | [29](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 278.1 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · today</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · today</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

### [pypi/assistant-stream@0.0.40](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.40)
<sub>2026-12-10 · today</sub>

> **What's Changed**
> * chore: update versions by @github-actions[bot] in https://github.com/assistant-ui/assistant-ui/pull/11258
> * fix(setup-agent): preserve quoted multiline dotenv values by @rupic-app[bot] in https://github.com/assistant-ui/assistant-ui/pull/11257
> * fix(with-pydantic-ai-durable): create IDs on plain HTTP by @okisdev in https://github.com/assistant-ui/assistant-ui/pull/11266
> * fix: durable server replies store what the tab stores, signed reasoning included by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11260
> * chore(python): aligns assistant-stream at 0.0.40 by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11273
> …

### [@assistant-ui/react@0.15.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.40)
<sub>2026-12-10 · today</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - @assistant-ui/core@0.3.40
>   - assistant-cloud@0.3.1

### [@assistant-ui/core@0.3.40](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.40)
<sub>2026-12-10 · today</sub>

> **Patch Changes**
> - [#11251](https://github.com/assistant-ui/assistant-ui/pull/11251) [`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) - Cloud thread lists take `unstable_serverRuns` for a backend that holds the run leases and stores the replies, such as a durable AG-UI server: the tab opens no lease and stores no reply, a thread opened mid-run loads with `unstable_resume` in place of its stored partial reply, and a thread whose lease is fresh reads as `isRunning` in the list also when it is not open. A settled reply is stored only when the backend did not settle it, under `replyId(message)`, so it is one row whoever writes it. A run reads as stale after two and a half of the heartbeat intervals the server reports, so one missed beat no longer shows a reply as interrupted. `CloudThread` has the thread's `run` when the server reports it, `CloudThreadRun` has `heartbeat_interval_ms`, and `RemoteThreadListAdapter` takes `unstable_runningThreads`. The backend-held lease needs Assistant Cloud v0.2.12 or newer, and the running state in the list v0.2.13 or newer. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`a993453`](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d)]:
>   - assistant-cloud@0.3.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore: update versions (#11265)](https://github.com/assistant-ui/assistant-ui/commit/fd8b3545b429271862e7a0e9d50728bc07dd2d1e) | github-actions[bot] |
| 2026-12-10 | [chore(python): assistant-stream 0.0.40 (#11273)](https://github.com/assistant-ui/assistant-ui/commit/26340d42b61d16066f8ffed51f34bcc738715afe) | Yonom |
| 2026-12-10 | [fix: durable server replies store what the tab stores, signed reasoni…](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) | Yonom |
| 2026-12-10 | [fix(with-pydantic-ai-durable): create IDs on plain HTTP (#11266)](https://github.com/assistant-ui/assistant-ui/commit/0ccaa22f9669880aa89b455a375082b322f91322) | okisdev |
| 2026-12-10 | [fix(setup-agent): preserve quoted multiline dotenv values (#11257)](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) | rupic-app[bot] |
| 2026-12-10 | [chore: update versions (#11258)](https://github.com/assistant-ui/assistant-ui/commit/49576871e4c83e55296ea9513da8532d8b50f76b) | github-actions[bot] |
| 2026-12-10 | [chore(python): assistant-stream 0.0.39 (#11259)](https://github.com/assistant-ui/assistant-ui/commit/4c4e43f1a31988e82150fab9860b9ce2656d937b) | okisdev |
| 2026-12-10 | [feat(cloud): durable servers hold the run lease and store the reply (…](https://github.com/assistant-ui/assistant-ui/commit/a993453d5e0b7863521851e1b56d14c25aa3114d) | Yonom |
| 2026-12-10 | [fix(docs): state the assistant-cloud 0.3 line the runtimes depend on …](https://github.com/assistant-ui/assistant-ui/commit/63da7b5880a5736df79ad1d783900dce1d56e2ed) | Yonom |
| 2026-12-10 | [chore: update versions (#10826)](https://github.com/assistant-ui/assistant-ui/commit/db677e5ef2186fea84d9a91ee79b257e3d32ddb4) | github-actions[bot] |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
