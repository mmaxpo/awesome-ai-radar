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
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 278.7 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30)
<sub>2026-12-12 · today</sub>

> **Patch Changes**
> - [#11295](https://github.com/assistant-ui/assistant-ui/pull/11295) [`dd92c7e`](https://github.com/assistant-ui/assistant-ui/commit/dd92c7ed5f098a77cd813136717e0dbfead6b03d) - Memoize unchanged Eve messages with `ThreadMessageConverter` during streaming updates and preserve `parentCallId` as `parentId` on nested tool-call parts. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2), [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc), [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99), [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf)]:
>   - @assistant-ui/core@0.3.41
>   - assistant-cloud@0.3.2

### [@assistant-ui/core@0.3.41](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.41)
<sub>2026-12-12 · today</sub>

> **Patch Changes**
> - [#11288](https://github.com/assistant-ui/assistant-ui/pull/11288) [`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2) - With `unstable_serverRuns`, the off-page reads of the cloud running-threads store are bounded: one tick reads a slice of the running threads that fell off the first page instead of reading all of them on every 3 s tick, a read that failed waits 15 s before it is tried again, and a thread whose read keeps failing stops reading as running instead of spinning forever. ([@egg119](https://github.com/egg119))
> - [#11262](https://github.com/assistant-ui/assistant-ui/pull/11262) [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc) - The cloud running-threads store stops reading where nothing shows its state: a store switched off with `unstable_serverRuns` drops the threads it held instead of reporting them as running forever, and a hidden page holds no timer, so the tab no longer wakes every interval to skip the request — the visible edge reads again at once. ([@egg119](https://github.com/egg119))
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))
> - [#11263](https://github.com/assistant-ui/assistant-ui/pull/11263) [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf) - With `unstable_serverRuns`, the Cloud history no longer reports a run for a reply it stores itself: the durable server reports every run it holds, so each run is reported once. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99)]:
> …

### [assistant-cloud@0.3.2](https://github.com/assistant-ui/assistant-ui/releases/tag/assistant-cloud%400.3.2)
<sub>2026-12-12 · today</sub>

> **Patch Changes**
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · 3d ago</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · 3d ago</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [ci(release): version PRs trigger required checks (#11284)](https://github.com/assistant-ui/assistant-ui/commit/b4097e788b566e690bd40eaf974f6a9dc2c24a80) | Yonom |
| 2026-12-12 | [perf(docs): builds appOS examples once (#11306)](https://github.com/assistant-ui/assistant-ui/commit/66260cb96af9bac3a613f2011daf213822310e46) | Yonom |
| 2026-12-12 | [chore: update versions (#11282)](https://github.com/assistant-ui/assistant-ui/commit/8f858fea2a843c6063c8a2b0a20d547f28ec0b56) | github-actions[bot] |
| 2026-12-12 | [fix(assistant-stream): durable runs retain approval interrupts (#11277)](https://github.com/assistant-ui/assistant-ui/commit/1c2c9fdbf7146ef3f8f3afaae2166363d0506b57) | Yonom |
| 2026-12-12 | [feat(cloud): keeps superseded replies as branches (#11175)](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) | Yonom |
| 2026-12-12 | [chore(deps): hold vercel updates until trust checks pass (#11201)](https://github.com/assistant-ui/assistant-ui/commit/c84a6a74ffbb43f2cc0858c5d26f7600310cf7f0) | Yonom |
| 2026-12-12 | [ci(workflows): pin updated review and publish actions (#11198)](https://github.com/assistant-ui/assistant-ui/commit/05b68cb3b34d5421dcbc87091111e86fccceda09) | Yonom |
| 2026-12-12 | [feat(docs): embeds appOS examples with appos-host (#11298)](https://github.com/assistant-ui/assistant-ui/commit/e089a7032079cb4a1ceeac28ae5903bdd5098597) | Yonom |
| 2026-12-12 | [test(cloud): drive lease poll timers deterministically (#11276)](https://github.com/assistant-ui/assistant-ui/commit/4db5943d389fdc0b9f1edbd6287fa06354046faf) | Kinfe123 |
| 2026-12-12 | [test(python): catches mismatched reply IDs and post-lease writes (#11…](https://github.com/assistant-ui/assistant-ui/commit/0bb2eb17e41f3dbd21996a72a7f5e255ba5ae288) | dsmolchanov |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
