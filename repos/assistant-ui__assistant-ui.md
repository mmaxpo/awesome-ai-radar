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
| ⭐ **Stars** | 13.8k |
| 🍴 **Forks** | 1.5k |
| 🐞 **Open issues + PRs** | [30](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/trajectory@0.1.7](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.7) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 293.5 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/trajectory@0.1.7](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.7)
<sub>2026-12-30 · today</sub>

> **Patch Changes**
> - [#12037](https://github.com/assistant-ui/assistant-ui/pull/12037) [`994c5ad`](https://github.com/assistant-ui/assistant-ui/commit/994c5ad768b4f163dd318b829402c29ec90b3cd0) - feat(trajectory): what another Codex agent wrote to this one is a message of its own, from that agent, in readMessages and in a converted document ([@Yonom](https://github.com/Yonom))
> - [#12026](https://github.com/assistant-ui/assistant-ui/pull/12026) [`1e694b0`](https://github.com/assistant-ui/assistant-ui/commit/1e694b0e5c03ba8067e6708e24263f9808cf5cad) - fix: a command's deep indentation, its wrapped rows and its guides stay inside a narrow row, so its text shows on a phone ([@Yonom](https://github.com/Yonom))
> - [#12025](https://github.com/assistant-ui/assistant-ui/pull/12025) [`8373374`](https://github.com/assistant-ui/assistant-ui/commit/8373374e266516a435cab0eb7aafade649df236c) - feat(trajectory): readOutput gives the whole output of a call that a message has only the start of, and a page of readMessages that ends at a message has the result that stands in one line with a person's words under it ([@Yonom](https://github.com/Yonom))
> - [#12031](https://github.com/assistant-ui/assistant-ui/pull/12031) [`72e671b`](https://github.com/assistant-ui/assistant-ui/commit/72e671b49ede669dff14f7fb767747f3e77c36f4) - feat(trajectory): readOutput takes `saved` and gives the whole of an output that Claude Code keeps in a file of its own; such a file is always one of the session's own tool-results folder ([@Yonom](https://github.com/Yonom))
> - [#12036](https://github.com/assistant-ui/assistant-ui/pull/12036) [`155fcba`](https://github.com/assistant-ui/assistant-ui/commit/155fcba67e3f3898ccdb22c61f7e24ae7bd6c8c0) - feat(trajectory): codexStart finds where a Codex sub-agent's own lines begin, and logFormats.codex takes it as `start`, so the copy of the parent's history is no longer shown as the sub-agent's conversation ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/trajectory@0.1.6](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.6)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#12011](https://github.com/assistant-ui/assistant-ui/pull/12011) [`3a6b70f`](https://github.com/assistant-ui/assistant-ui/commit/3a6b70faf0eb52a140904885eb1b097ffe5e1329) - feat(trajectory): the events harness-launcher gives Codex are messages of their own, signed words the person's; what Codex tells only the model is left out of readMessages ([@Yonom](https://github.com/Yonom))
> - [#12020](https://github.com/assistant-ui/assistant-ui/pull/12020) [`302f220`](https://github.com/assistant-ui/assistant-ui/commit/302f220042930c65c91bb82e0fe26705e8540886) - feat: follow the answer Codex is writing from its app-server notifications ([@Yonom](https://github.com/Yonom))
> - [#12010](https://github.com/assistant-ui/assistant-ui/pull/12010) [`6c33a49`](https://github.com/assistant-ui/assistant-ui/commit/6c33a4917333b76e2d984ebd25cec45e17c6ded3) - feat: `TrajectoryMessages` and `TrajectoryMessage` draw single messages in a page's own list ([@Yonom](https://github.com/Yonom))
> - [#12022](https://github.com/assistant-ui/assistant-ui/pull/12022) [`80d07eb`](https://github.com/assistant-ui/assistant-ui/commit/80d07eb0f577380a99a845e9dc0f2de42490e6fd) - fix: a call without a command or children opens, a command that outgrew its statements stays drawn, and a subagent launched in the background says "in the background" (`taskState`'s new `background`) until a notification says how it ended; a command drawn as written lists what each recorded command printed; a subagent's call shows its notification's usage, and a notification that can't be drawn no longer breaks its call's message; text that wasn't read as Markdown keeps its spaces in `<safe-hast>` itself, a copy leaves out the marks that set text's direction, and a cut part, error or summary says its size beside itself ([@Yonom](https://github.com/Yonom))
> - [#12017](https://github.com/assistant-ui/assistant-ui/pull/12017) [`340ce4a`](https://github.com/assistant-ui/assistant-ui/commit/340ce4aede2af45edf469ba4f2c23f81602149db) - feat: `TrajectoryMessages` ties a subagent's call to the notifications in later messages ([@Yonom](https://github.com/Yonom))
> …

### [cmdfold@0.2.4](https://github.com/assistant-ui/assistant-ui/releases/tag/cmdfold%400.2.4)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#12006](https://github.com/assistant-ui/assistant-ui/pull/12006) [`59d119e`](https://github.com/assistant-ui/assistant-ui/commit/59d119e3186e9052d718a58e24e5d2084c3ba8bd) - fix(cmdfold): fold long lines of semicolons, deep groups and deep substitutions without stalling or overflowing the stack ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/vue@0.0.10](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/vue%400.0.10)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#11909](https://github.com/assistant-ui/assistant-ui/pull/11909) [`fd89b2a`](https://github.com/assistant-ui/assistant-ui/commit/fd89b2a44c0bb2633600332b758f8582576bafb3) - fix: preserve indentation in default text renderers with `white-space: pre-wrap` ([@nawazish2](https://github.com/nawazish2))
> - [#11974](https://github.com/assistant-ui/assistant-ui/pull/11974) [`e7785e9`](https://github.com/assistant-ui/assistant-ui/commit/e7785e91e8ed2ded12a23e02969deb3d630c63d4) - fix: let the composer textarea follow the direction of the message by default ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`639dbfa`](https://github.com/assistant-ui/assistant-ui/commit/639dbfa2c205cae8f54193c6e3fd9e55b27a9544), [`88497f2`](https://github.com/assistant-ui/assistant-ui/commit/88497f238909bde97880181c69bced723498d0f4), [`8f47a2e`](https://github.com/assistant-ui/assistant-ui/commit/8f47a2e6c6bfcbda31b56d4d42864ff47be9a664), [`704dc0a`](https://github.com/assistant-ui/assistant-ui/commit/704dc0a7c85c9b373f5f49605e639a5f3d0cc584), [`70cf765`](https://github.com/assistant-ui/assistant-ui/commit/70cf7655e22dc9c4ac96a091a058c1cb02cf93ad), [`1a44e89`](https://github.com/assistant-ui/assistant-ui/commit/1a44e898326d48946d91d1ff5058a39f8807a5dd), [`5d0236c`](https://github.com/assistant-ui/assistant-ui/commit/5d0236ca038dd8c39627402c454fa4840fd52f81), [`528af0b`](https://github.com/assistant-ui/assistant-ui/commit/528af0bb1165269c7347b1b7dd37ebbf9be5d882), [`8660590`](https://github.com/assistant-ui/assistant-ui/commit/86605908e2cae7e2f6552904b3fe3dc7e4508d91), [`f4f2c97`](https://github.com/assistant-ui/assistant-ui/commit/f4f2c971b9ea5eba4a562c48050b9e23fe20dfbe)]:
>   - @assistant-ui/core@0.3.48
>   - @assistant-ui/tap@0.9.30
> …

### [@assistant-ui/variants@0.0.8](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/variants%400.0.8)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#11741](https://github.com/assistant-ui/assistant-ui/pull/11741) [`097a462`](https://github.com/assistant-ui/assistant-ui/commit/097a4626b6fd74545f9eeb6d9e87e24a9441d2db) - keep MDX notes on live variants after links and preserve inline JSX when inserting notes ([@jimmyallinai](https://github.com/jimmyallinai))
> - [#11720](https://github.com/assistant-ui/assistant-ui/pull/11720) [`33af6a8`](https://github.com/assistant-ui/assistant-ui/commit/33af6a8b459650db18c721b9f2036b8733f9d764) - recognize groups after escaped backticks in MDX and keep notes out of inline code examples. ([@jimmyallinai](https://github.com/jimmyallinai))
> - [#11722](https://github.com/assistant-ui/assistant-ui/pull/11722) [`750e4ec`](https://github.com/assistant-ui/assistant-ui/commit/750e4eccc0708b3ed9c10c14ad6f799c101db103) - keep MDX notes out of escaped tag and expression examples. ([@jimmyallinai](https://github.com/jimmyallinai))
> - [#11749](https://github.com/assistant-ui/assistant-ui/pull/11749) [`04b9b16`](https://github.com/assistant-ui/assistant-ui/commit/04b9b16d83c56b94ebd8b2d92f3f838c0a9fbf3a) - keep live MDX groups visible when an import/export block contains tag-like text in a string or comment. ([@jimmyallinai](https://github.com/jimmyallinai))
> - [#11707](https://github.com/assistant-ui/assistant-ui/pull/11707) [`7706e0c`](https://github.com/assistant-ui/assistant-ui/commit/7706e0c465d6c845ac8bce7935fdddf3c0c7e957) - keep sample tags inside MDX code fences out of variant scans and note edits. ([@jimmyallinai](https://github.com/jimmyallinai))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(ui): keeps code punctuation at line ends on RTL pages (#11983)](https://github.com/assistant-ui/assistant-ui/commit/c6c05dc5812fbda4c0acb6af3a122e4fc6f50ac8) | PohTeyToe |
| 2026-12-30 | [fix(docs): stopped todo counts exclude failed tasks (#11985)](https://github.com/assistant-ui/assistant-ui/commit/3a5debd5f2d354b012041fe41c1fbc215e1a8b45) | benjaminguichard75 |
| 2026-12-30 | [fix(ui): media players show hours in long durations (#11984)](https://github.com/assistant-ui/assistant-ui/commit/39dd3bcc5446da901bcd7f3be81a9b32d306a9de) | benjaminguichard75 |
| 2026-12-30 | [fix(variants): keeps emoji whole in shortened target and status text …](https://github.com/assistant-ui/assistant-ui/commit/52bcc23f3eeca9b4c1fa3fbd06317131b33127a1) | sameerkali |
| 2026-12-30 | [fix(react): keeps emoji whole in shortened MCP App host errors (#11989)](https://github.com/assistant-ui/assistant-ui/commit/d0af6e02bdafa98c5e55cda51cf471edb2e67e9a) | sameerkali |
| 2026-12-30 | [fix(setup-agent): keeps emoji whole in refused-step errors (#11991)](https://github.com/assistant-ui/assistant-ui/commit/59f97455da28fe42a7017ba0f3f2b8e39d159306) | sameerkali |
| 2026-12-30 | [fix(trajectory): resets transcript state on run switches (#11987)](https://github.com/assistant-ui/assistant-ui/commit/048dddf76581dc58bd675ca6a69b0f9e08e4e894) | greglum |
| 2026-12-30 | [fix(ui): keep thread row taps clear of hidden actions (#12014)](https://github.com/assistant-ui/assistant-ui/commit/5ff0514bd89d20c302f2b258f8f104876f9c27ea) | nawazish2 |
| 2026-12-30 | [fix(react-a2a): retains context after direct-message replies (#12007)](https://github.com/assistant-ui/assistant-ui/commit/c8fcaf1661a95cd2ee558f2839f2e03d360b4127) | dante01yoon |
| 2026-12-30 | [fix(react-google-adk): keep parallel agent replies separate (#12027)](https://github.com/assistant-ui/assistant-ui/commit/843141860b80cd8ce270675a126d83b6875a715a) | mahmadmanzoor |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
