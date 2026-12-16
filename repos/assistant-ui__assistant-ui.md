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
| 🐞 **Open issues + PRs** | [24](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [pypi/assistant-stream@0.0.41](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.41) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 280.9 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [pypi/assistant-stream@0.0.41](https://github.com/assistant-ui/assistant-ui/releases/tag/pypi/assistant-stream%400.0.41)
<sub>2026-12-16 · today</sub>

> **What's Changed**
> * chore: update versions by @github-actions[bot] in https://github.com/assistant-ui/assistant-ui/pull/11265
> * fix(core): stop cloud thread polling when disabled or hidden by @egg119 in https://github.com/assistant-ui/assistant-ui/pull/11262
> * ci(release): the release PR runs the required checks before merge by @Kinfe123 in https://github.com/assistant-ui/assistant-ui/pull/11275
> * ci(coverage): runs coverage on three shards by @Kinfe123 in https://github.com/assistant-ui/assistant-ui/pull/11278
> * revert: coverage back to two shards (#11278) by @Yonom in https://github.com/assistant-ui/assistant-ui/pull/11283
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [test: check observable behavior without duplicate coverage (#11354)](https://github.com/assistant-ui/assistant-ui/commit/7cd3559dd666731848c327baaa82cae28ad177cd) | okisdev |
| 2026-12-16 | [perf(docs): reuses cached builds and parallelizes checks (#11353)](https://github.com/assistant-ui/assistant-ui/commit/32aeeb6e5a11d27ddb2f724b26cad6262dd385ad) | okisdev |
| 2026-12-16 | [fix(docs): serve favicon and apple-touch icon on Farm.js (#11352)](https://github.com/assistant-ui/assistant-ui/commit/d6a6b510a34bfd4454fe07759120e4f9deb8fb9d) | okisdev |
| 2026-12-16 | [fix(docs-theme): prevents TOC shifts and guards the devtools env chec…](https://github.com/assistant-ui/assistant-ui/commit/32cdfda2948af984e2a568c31f898099e40cb978) | okisdev |
| 2026-12-16 | [build(docs): serves the docs site with Farm.js (#11335)](https://github.com/assistant-ui/assistant-ui/commit/8e3749a08b4c3107f2f4f1c3f3e0557e011780b7) | Kinfe123 |
| 2026-12-16 | [feat(react-langchain): runs on @langchain/react 2.x (#11348)](https://github.com/assistant-ui/assistant-ui/commit/59fa30b3c04d0930f2de8b2da5bb439e870a3c55) | eliornl |
| 2026-12-16 | [chore(deps): keeps workspace dependency pins current (#11349)](https://github.com/assistant-ui/assistant-ui/commit/4ba4eedbe460a4d49a3c9476942e0f6163e5b009) | okisdev |
| 2026-12-16 | [chore(python): assistant-stream targets 0.0.41 (#11347)](https://github.com/assistant-ui/assistant-ui/commit/d33e9936c5454b0e27e0e032df6052b82b357a8b) | Yonom |
| 2026-12-16 | [chore(docs): build examples with appOS 0.0.35 (#11346)](https://github.com/assistant-ui/assistant-ui/commit/aa57bdcb103aca3f9024e43721be4379ab9d382e) | Yonom |
| 2026-12-16 | [fix(docs): keep appOS example builds working (#11345)](https://github.com/assistant-ui/assistant-ui/commit/94c17d52e92b04f855af4d75fa25651f161ca5b7) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
