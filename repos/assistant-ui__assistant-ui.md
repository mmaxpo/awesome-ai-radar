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
| ⭐ **Stars** | 13.7k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [23](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 281.3 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30)
<sub>2026-12-12 · 3d ago</sub>

> **Patch Changes**
> - [#11295](https://github.com/assistant-ui/assistant-ui/pull/11295) [`dd92c7e`](https://github.com/assistant-ui/assistant-ui/commit/dd92c7ed5f098a77cd813136717e0dbfead6b03d) - Memoize unchanged Eve messages with `ThreadMessageConverter` during streaming updates and preserve `parentCallId` as `parentId` on nested tool-call parts. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2), [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc), [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99), [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf)]:
>   - @assistant-ui/core@0.3.41
>   - assistant-cloud@0.3.2

### [@assistant-ui/core@0.3.41](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.41)
<sub>2026-12-12 · 3d ago</sub>

> **Patch Changes**
> - [#11288](https://github.com/assistant-ui/assistant-ui/pull/11288) [`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2) - With `unstable_serverRuns`, the off-page reads of the cloud running-threads store are bounded: one tick reads a slice of the running threads that fell off the first page instead of reading all of them on every 3 s tick, a read that failed waits 15 s before it is tried again, and a thread whose read keeps failing stops reading as running instead of spinning forever. ([@egg119](https://github.com/egg119))
> - [#11262](https://github.com/assistant-ui/assistant-ui/pull/11262) [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc) - The cloud running-threads store stops reading where nothing shows its state: a store switched off with `unstable_serverRuns` drops the threads it held instead of reporting them as running forever, and a hidden page holds no timer, so the tab no longer wakes every interval to skip the request — the visible edge reads again at once. ([@egg119](https://github.com/egg119))
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))
> - [#11263](https://github.com/assistant-ui/assistant-ui/pull/11263) [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf) - With `unstable_serverRuns`, the Cloud history no longer reports a run for a reply it stores itself: the durable server reports every run it holds, so each run is reported once. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99)]:
> …

### [assistant-cloud@0.3.2](https://github.com/assistant-ui/assistant-ui/releases/tag/assistant-cloud%400.3.2)
<sub>2026-12-12 · 3d ago</sub>

> **Patch Changes**
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · 5d ago</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

### [@assistant-ui/react-ag-ui@0.1.15](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ag-ui%400.1.15)
<sub>2026-12-10 · 5d ago</sub>

> **Patch Changes**
> - [#11260](https://github.com/assistant-ui/assistant-ui/pull/11260) [`62e807b`](https://github.com/assistant-ui/assistant-ui/commit/62e807bb3206a613bf884cb6cb1015b8135fed71) - fix(react-ag-ui): tool calls keep their encrypted values. A `REASONING_ENCRYPTED_VALUE` for a tool call (`subtype: "tool-call"`) or for its tool result (`subtype: "message"` on the result's message id), and the `encryptedValue` of an imported `ToolCall` or tool message, are stored on the tool call part as `providerMetadata.agui.encryptedValue` and `resultEncryptedValue`, and `toAgUiMessages` sends them back on the tool call and its tool message. Pydantic AI uses them to keep a tool's kind and a failed result's outcome across requests. ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [chore(python): assistant-stream targets 0.0.41 (#11347)](https://github.com/assistant-ui/assistant-ui/commit/d33e9936c5454b0e27e0e032df6052b82b357a8b) | Yonom |
| 2026-12-16 | [chore(docs): build examples with appOS 0.0.35 (#11346)](https://github.com/assistant-ui/assistant-ui/commit/aa57bdcb103aca3f9024e43721be4379ab9d382e) | Yonom |
| 2026-12-16 | [fix(docs): keep appOS example builds working (#11345)](https://github.com/assistant-ui/assistant-ui/commit/94c17d52e92b04f855af4d75fa25651f161ca5b7) | Yonom |
| 2026-12-15 | [chore(deps): workspace dependencies match current releases (#11322)](https://github.com/assistant-ui/assistant-ui/commit/5a103d80eb09a8c84c8fc9895d1c78aad1b8faf5) | Yonom |
| 2026-12-15 | [feat(react-pi): idle threads reopen with refreshed resources (#11328)](https://github.com/assistant-ui/assistant-ui/commit/ee001ff3997072e8ddf018163783dabd167e42a6) | tbrandenburg |
| 2026-12-15 | [fix(core): marks aged cloud runs stale after paging (#11333)](https://github.com/assistant-ui/assistant-ui/commit/0dd1d4857af4b101ccb2578d6df50f92604af69d) | embrace897 |
| 2026-12-15 | [feat(mcp-apps): sends app-specific output to widgets (#11326)](https://github.com/assistant-ui/assistant-ui/commit/a4c607e7584a4fa924efa48a8f6e893b30d7cf26) | tbrandenburg |
| 2026-12-15 | [fix(cloud): judge staleness by each run's heartbeat interval (#11316)](https://github.com/assistant-ui/assistant-ui/commit/4c7bd6aa0211580c7dc979aa81fdd7d772587e46) | jimmyallinai |
| 2026-12-15 | [fix(docs): highlight code without WebAssembly (#11334)](https://github.com/assistant-ui/assistant-ui/commit/30cf3be3e473e21474209c740ba20fc552cb553d) | Yonom |
| 2026-12-15 | [chore(deps): tap and assistant-stream use refreshed dev tooling (#11323)](https://github.com/assistant-ui/assistant-ui/commit/38d5abb082fd15097133e4db9beb0d172f18ed2f) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
