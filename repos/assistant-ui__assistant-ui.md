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
| 🐞 **Open issues + PRs** | [36](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 9% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [unist-util-statepatch@0.1.0](https://github.com/assistant-ui/assistant-ui/releases/tag/unist-util-statepatch%400.1.0) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 286.2 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [unist-util-statepatch@0.1.0](https://github.com/assistant-ui/assistant-ui/releases/tag/unist-util-statepatch%400.1.0)
<sub>2026-12-19 · today</sub>

> **Minor Changes**
> - [#11484](https://github.com/assistant-ui/assistant-ui/pull/11484) [`5453462`](https://github.com/assistant-ui/assistant-ui/commit/545346208450cf7359a1cf15c9906f5b5fe10dac) - <!-- caret-break: intended --> ([@Yonom](https://github.com/Yonom))
>   First release: `applyStatepatch` applies statepatch operations to a unist tree with structural sharing, and `diffTrees` diffs two trees into them, sending growing text and lists as appends; `appendText`, `insertChild` and `setField` write operations by hand.

### [@assistant-ui/trajectory@0.1.0](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.0)
<sub>2026-12-19 · today</sub>

> **Minor Changes**
> - [#11484](https://github.com/assistant-ui/assistant-ui/pull/11484) [`5453462`](https://github.com/assistant-ui/assistant-ui/commit/545346208450cf7359a1cf15c9906f5b5fe10dac) - <!-- caret-break: intended --> ([@Yonom](https://github.com/Yonom))
>   First release: the trajectory format with its parser (`parseTrajectory`, `readAtif`), converters from coding agents' logs (`/convert`), the transcript tree with hast content (`/tree`), its React renderer (`/react`), and streaming a growing run as statepatch (`/stream`).
> **Patch Changes**
> - Updated dependencies [[`8e37217`](https://github.com/assistant-ui/assistant-ui/commit/8e372170b0b1dd8cbab9c824139bfd5305eb2daf), [`52b6644`](https://github.com/assistant-ui/assistant-ui/commit/52b66443136c519212b117d79b663d4eea43e4e6), [`5811642`](https://github.com/assistant-ui/assistant-ui/commit/58116427cfb3c45daf43c98d3e0f88784da70df3), [`23a09af`](https://github.com/assistant-ui/assistant-ui/commit/23a09afa77833fc64113c1a6e01efedb98755b89), [`22b10cf`](https://github.com/assistant-ui/assistant-ui/commit/22b10cfbd34b137bf026eb56f781ce57d5644a44), [`5453462`](https://github.com/assistant-ui/assistant-ui/commit/545346208450cf7359a1cf15c9906f5b5fe10dac)]:
>   - cmdfold@0.2.0
> …

### [create-assistant-ui@0.0.104](https://github.com/assistant-ui/assistant-ui/releases/tag/create-assistant-ui%400.0.104)
<sub>2026-12-19 · today</sub>

> **Patch Changes**
> - Updated dependencies [[`16ba368`](https://github.com/assistant-ui/assistant-ui/commit/16ba368bbf6f23869da0d5747552a94209491407)]:
>   - assistant-ui@0.0.141

### [@assistant-ui/x-buildutils@0.0.36](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/x-buildutils%400.0.36)
<sub>2026-12-19 · today</sub>

> **Patch Changes**
> - [#11455](https://github.com/assistant-ui/assistant-ui/pull/11455) [`219ef0f`](https://github.com/assistant-ui/assistant-ui/commit/219ef0f0d2c09e1ce48c5d69a3fcfc15f7423b6f) - chore: `aui-build` leaves out tsdown's per-file size report on Vercel and rolldown's `MODULE_LEVEL_DIRECTIVE` warning for unbundled builds, which keep each file's `"use client"` as written. Together they were about two thirds of every Vercel build's log lines. ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/react@0.15.43](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react%400.15.43)
<sub>2026-12-19 · today</sub>

> **Patch Changes**
> - [#11458](https://github.com/assistant-ui/assistant-ui/pull/11458) [`feb5d35`](https://github.com/assistant-ui/assistant-ui/commit/feb5d35593e2e5ffe56bfe0ea5ea25bb839546d5) - docs: the package's type declarations and README tell coding agents to install the prestyled registry components (`npx assistant-ui@latest setup`, which runs `init` and `add thread`) for a standard chat UI and to build from the primitives only for a fully custom UI ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(cmdfold): classifies shell words and skips option values (#11490)](https://github.com/assistant-ui/assistant-ui/commit/4d93430197e23774607467338fd778818fc8e085) | Yonom |
| 2026-12-19 | [fix(cmdfold): detects branch edits and keeps unseen values neutral (#…](https://github.com/assistant-ui/assistant-ui/commit/2f820e83ad52f6d0740dd72bbb24d5a76c77e252) | Yonom |
| 2026-12-19 | [fix(cmdfold): classifies read-only Git, jj, and gh commands (#11486)](https://github.com/assistant-ui/assistant-ui/commit/c6f2554c7af880c307ba3bb963287980f07f1e1a) | Yonom |
| 2026-12-19 | [fix(assistant-stream): message-level chunks preserve write order (#11…](https://github.com/assistant-ui/assistant-ui/commit/e31f9e548d997c16db2b77e219c9670a9cbf2268) | Yonom |
| 2026-12-19 | [chore: update versions (#11450)](https://github.com/assistant-ui/assistant-ui/commit/bd2aab52f6fb94052dc5b13fe475c3d710fceee3) | assistant-ui-bot[bot] |
| 2026-12-19 | [chore(packages): make trajectory and statepatch publishable (#11484)](https://github.com/assistant-ui/assistant-ui/commit/545346208450cf7359a1cf15c9906f5b5fe10dac) | Yonom |
| 2026-12-19 | [fix(cmdfold): classifies read-only system and CLI commands (#11483)](https://github.com/assistant-ui/assistant-ui/commit/22b10cfbd34b137bf026eb56f781ce57d5644a44) | Yonom |
| 2026-12-19 | [chore(docs): embedded examples run on Alto (#11449)](https://github.com/assistant-ui/assistant-ui/commit/b3485277a7a21241b68c06cd5ff4948d6d341ebc) | Yonom |
| 2026-12-19 | [feat(trajectory): streams growing runs as statepatch (#11479)](https://github.com/assistant-ui/assistant-ui/commit/70ba14f2b82f3f7a597bb2f7e80cc4a88e9caf40) | Yonom |
| 2026-12-19 | [feat(trajectory): renders transcript trees in React (#11482)](https://github.com/assistant-ui/assistant-ui/commit/fbd1b07de36001a89cc5db17a81109af4f5d85b0) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
