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
| 🐞 **Open issues + PRs** | [31](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 280.4 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30)
<sub>2026-12-12 · 2d ago</sub>

> **Patch Changes**
> - [#11295](https://github.com/assistant-ui/assistant-ui/pull/11295) [`dd92c7e`](https://github.com/assistant-ui/assistant-ui/commit/dd92c7ed5f098a77cd813136717e0dbfead6b03d) - Memoize unchanged Eve messages with `ThreadMessageConverter` during streaming updates and preserve `parentCallId` as `parentId` on nested tool-call parts. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2), [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc), [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99), [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf)]:
>   - @assistant-ui/core@0.3.41
>   - assistant-cloud@0.3.2

### [@assistant-ui/core@0.3.41](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.41)
<sub>2026-12-12 · 2d ago</sub>

> **Patch Changes**
> - [#11288](https://github.com/assistant-ui/assistant-ui/pull/11288) [`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2) - With `unstable_serverRuns`, the off-page reads of the cloud running-threads store are bounded: one tick reads a slice of the running threads that fell off the first page instead of reading all of them on every 3 s tick, a read that failed waits 15 s before it is tried again, and a thread whose read keeps failing stops reading as running instead of spinning forever. ([@egg119](https://github.com/egg119))
> - [#11262](https://github.com/assistant-ui/assistant-ui/pull/11262) [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc) - The cloud running-threads store stops reading where nothing shows its state: a store switched off with `unstable_serverRuns` drops the threads it held instead of reporting them as running forever, and a hidden page holds no timer, so the tab no longer wakes every interval to skip the request — the visible edge reads again at once. ([@egg119](https://github.com/egg119))
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))
> - [#11263](https://github.com/assistant-ui/assistant-ui/pull/11263) [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf) - With `unstable_serverRuns`, the Cloud history no longer reports a run for a reply it stores itself: the durable server reports every run it holds, so each run is reported once. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99)]:
> …

### [assistant-cloud@0.3.2](https://github.com/assistant-ui/assistant-ui/releases/tag/assistant-cloud%400.3.2)
<sub>2026-12-12 · 2d ago</sub>

> **Patch Changes**
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · 4d ago</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · 4d ago</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(react-streamdown): works with rehype-harden 1.1.12 (#11324)](https://github.com/assistant-ui/assistant-ui/commit/94dcc2030409dd270300b0f078b88cf72f4b0dd1) | Yonom |
| 2026-12-14 | [docs(appos): restore embedded examples on full origins (#11331)](https://github.com/assistant-ui/assistant-ui/commit/c44df74adfb7dbd33ffe4dc869156ea1d1e710e4) | Yonom |
| 2026-12-14 | [fix(remote-components): keep CSP meta effective in host documents (#1…](https://github.com/assistant-ui/assistant-ui/commit/ec5658f3802cc0d376774120f505414fe8b8ec98) | Yonom |
| 2026-12-14 | [fix(eve): keeps active replies running and unblocks sibling approvals…](https://github.com/assistant-ui/assistant-ui/commit/5a16112df976c8c402090ae2ab0b7866eae80751) | okisdev |
| 2026-12-14 | [fix(cloud): reject malformed heartbeat intervals on listed thread run…](https://github.com/assistant-ui/assistant-ui/commit/e8bea9c6ce779c98f02de1c19d505400b6de8088) | jimmyallinai |
| 2026-12-14 | [fix(react): preserve external focus during composer autofocus (#11270)](https://github.com/assistant-ui/assistant-ui/commit/c75a4746c433524741aa96f540d317036c5ce6c8) | rupic-app[bot] |
| 2026-12-14 | [fix(tap): releases swapped children on reconnect (#11158)](https://github.com/assistant-ui/assistant-ui/commit/a0be4e9bc5fb1f1ff2a210589c994e9ddd9d6a5b) | Kinfe123 |
| 2026-12-14 | [fix(assistant-stream): clears rejected trailing lines on flush (#11157)](https://github.com/assistant-ui/assistant-ui/commit/1063384d52dbe1970d84205a07c7e3d5545df81d) | Kinfe123 |
| 2026-12-14 | [fix(core): head deletion selects the replacement branch (#11156)](https://github.com/assistant-ui/assistant-ui/commit/c2d87df206498ef6864d5502cba496e81e40af36) | Kinfe123 |
| 2026-12-14 | [fix(python): honors case-insensitive header names (#11305)](https://github.com/assistant-ui/assistant-ui/commit/5b2d87548051d9cc5cf9546446c2881f67e0d0b4) | 521Peter |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
