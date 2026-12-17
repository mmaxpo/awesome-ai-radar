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
| 🐞 **Open issues + PRs** | [17](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [pypi/assistant-stream@0.0.41](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.41) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 280.4 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [pypi/assistant-stream@0.0.41](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.41)
<sub>2026-12-16 · yesterday</sub>

> **What's Changed**
> * chore: update versions by @github-actions[bot] in https://github.com/assistant-ui/assistant-ui/pull/11265
> * fix(core): stop cloud thread polling when disabled or hidden by @egg119 in https://github.com/assistant-ui/assistant-ui/pull/11262
> * ci(release): the release PR runs the required checks before merge by @Kinfe123 in https://github.com/assistant-ui/assistant-ui/pull/11275
> * ci(coverage): runs coverage on three shards by @Kinfe123 in https://github.com/assistant-ui/assistant-ui/pull/11278
> * revert: coverage back to two shards (#11278) by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11283
> …

### [@assistant-ui/eve@0.0.30](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/eve%400.0.30)
<sub>2026-12-12 · 4d ago</sub>

> **Patch Changes**
> - [#11295](https://github.com/assistant-ui/assistant-ui/pull/11295) [`dd92c7e`](https://github.com/assistant-ui/assistant-ui/commit/dd92c7ed5f098a77cd813136717e0dbfead6b03d) - Memoize unchanged Eve messages with `ThreadMessageConverter` during streaming updates and preserve `parentCallId` as `parentId` on nested tool-call parts. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2), [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc), [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99), [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf)]:
>   - @assistant-ui/core@0.3.41
>   - assistant-cloud@0.3.2

### [@assistant-ui/core@0.3.41](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/core%400.3.41)
<sub>2026-12-12 · 4d ago</sub>

> **Patch Changes**
> - [#11288](https://github.com/assistant-ui/assistant-ui/pull/11288) [`4a09df0`](https://github.com/assistant-ui/assistant-ui/commit/4a09df0aad8cdd06857f049edfcee65a48b50ec2) - With `unstable_serverRuns`, the off-page reads of the cloud running-threads store are bounded: one tick reads a slice of the running threads that fell off the first page instead of reading all of them on every 3 s tick, a read that failed waits 15 s before it is tried again, and a thread whose read keeps failing stops reading as running instead of spinning forever. ([@egg119](https://github.com/egg119))
> - [#11262](https://github.com/assistant-ui/assistant-ui/pull/11262) [`a326651`](https://github.com/assistant-ui/assistant-ui/commit/a3266512587b6cfcb199856060c43591436688dc) - The cloud running-threads store stops reading where nothing shows its state: a store switched off with `unstable_serverRuns` drops the threads it held instead of reporting them as running forever, and a hidden page holds no timer, so the tab no longer wakes every interval to skip the request — the visible edge reads again at once. ([@egg119](https://github.com/egg119))
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))
> - [#11263](https://github.com/assistant-ui/assistant-ui/pull/11263) [`7008f68`](https://github.com/assistant-ui/assistant-ui/commit/7008f6899575a3bc15c1f3b39035ecde78b3a6bf) - With `unstable_serverRuns`, the Cloud history no longer reports a run for a reply it stores itself: the durable server reports every run it holds, so each run is reported once. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99)]:
> …

### [assistant-cloud@0.3.2](https://github.com/assistant-ui/assistant-ui/releases/tag/assistant-cloud%400.3.2)
<sub>2026-12-12 · 4d ago</sub>

> **Patch Changes**
> - [#11175](https://github.com/assistant-ui/assistant-ui/pull/11175) [`183e0e7`](https://github.com/assistant-ui/assistant-ui/commit/183e0e7d89ba0466367e9bc91226f79c74996a99) - When a newer run takes over an Assistant Cloud thread, the older run's reply is kept as a branch beside the newer one instead of being dropped. The older run stops its heartbeats, still stores its reply with its lease, and never ends or opens a run. While a run is in progress, a cloud thread now opens on that run's reply, or on the message it answers until the reply is stored, so the newer run stays current. Keeping the reply needs Assistant Cloud v0.2.14 or newer; an older server still refuses the write, and the reply is dropped as before. ([@Yonom](https://github.com/Yonom))

### [setup-agent@0.2.5](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.5)
<sub>2026-12-10 · 6d ago</sub>

> **Patch Changes**
> - [#11257](https://github.com/assistant-ui/assistant-ui/pull/11257) [`b4e8305`](https://github.com/assistant-ui/assistant-ui/commit/b4e830542e6ea66e4bb2d93583899ac89ed00265) - Preserve quoted multiline values when updating dotenv assignments. ([@rupic-app](https://github.com/apps/rupic-app))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [perf(assistant-stream): keeps accumulated messages in fast object sha…](https://github.com/assistant-ui/assistant-ui/commit/9488a5b4127725fb89e969e2a5bbbc174e40f4b5) | bnb |
| 2026-12-17 | [perf(generative-ui): normalizes streamed trees faster (#11365)](https://github.com/assistant-ui/assistant-ui/commit/60176c28bbc79606549f1ab75676f9df449eaef2) | bnb |
| 2026-12-17 | [perf(react-ag-ui): reduce allocations in streamed event handling (#11…](https://github.com/assistant-ui/assistant-ui/commit/4d6256039713ab2f55b3bc3506d92316f1c06a4a) | bnb |
| 2026-12-17 | [perf(x-performance): measures store selector wakeups (#11371)](https://github.com/assistant-ui/assistant-ui/commit/7ecb0e7e51159b4499a5ec2c55ef24b667f596fb) | bnb |
| 2026-12-17 | [perf(core): reuses unchanged message state and scans tool calls once …](https://github.com/assistant-ui/assistant-ui/commit/383039543b1130cc2c0d16c07c39d8166c8b66ea) | bnb |
| 2026-12-17 | [perf(react-langgraph): stop rescanning the thread on every streamed t…](https://github.com/assistant-ui/assistant-ui/commit/e74bdaf4a88ab0e82773c8603ea77942fc23d9ba) | bnb |
| 2026-12-17 | [feat(atif-ui): renders agent runs as chat transcripts (#11359)](https://github.com/assistant-ui/assistant-ui/commit/83b30f0b365030345d3ee76db54ada8d7415d606) | Yonom |
| 2026-12-17 | [perf(react): avoids deoptimization in Gemini Live capture loops (#11368)](https://github.com/assistant-ui/assistant-ui/commit/a523ae57f3f12304862dde47a12c1e223b089bb5) | bnb |
| 2026-12-17 | [perf(react-markdown): speeds up streamed-text preprocessing (#11364)](https://github.com/assistant-ui/assistant-ui/commit/e0962a04f909781b8327dd6313acb72dd9fdf92b) | bnb |
| 2026-12-17 | [perf(ai-sdk): find streaming messages from the thread end (#11362)](https://github.com/assistant-ui/assistant-ui/commit/27fb4e5518403bdd74eb77041f67860dcd589be1) | bnb |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
