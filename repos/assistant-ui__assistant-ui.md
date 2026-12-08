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
| 🐞 **Open issues + PRs** | [37](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 84% · MDX 10% · JavaScript 3% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [cmdfold@0.1.0](https://github.com/assistant-ui/assistant-ui/releases/tag/cmdfold%400.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 277.4 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [cmdfold@0.1.0](https://github.com/assistant-ui/assistant-ui/releases/tag/cmdfold%400.1.0)
<sub>2026-12-07 · yesterday</sub>

> **Minor Changes**
> - [#11167](https://github.com/assistant-ui/assistant-ui/pull/11167) - First release: `fold(command)` lays out a long shell one-liner one command per line for review, without changing what it runs, and the `cmdfold` CLI does the same from stdin or its arguments.
> - [#11168](https://github.com/assistant-ui/assistant-ui/pull/11168) - Blanks are scanned without regular expressions, so folding stays linear in the length of the command however many spaces and tabs it holds.

### [setup-agent@0.2.3](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.3)
<sub>2026-11-24 · 14d ago</sub>

> **Patch Changes**
> - [#10801](https://github.com/assistant-ui/assistant-ui/pull/10801) [`4a0d2a5`](https://github.com/assistant-ui/assistant-ui/commit/4a0d2a5b9f04c8fb7ff9cd224827a958096b52dc) - A setup whose coding agent's stream has been gone for an hour while its setup page stayed awake (the agent stopped it, or its machine or sandbox went away) now ends as cancelled, with a note to run setup again, instead of staying half-finished. A sleep that silences both the page and the agent does not end it. ([@Yonom](https://github.com/Yonom))
> - [#10798](https://github.com/assistant-ui/assistant-ui/pull/10798) [`f91eb36`](https://github.com/assistant-ui/assistant-ui/commit/f91eb36ee688059c9eed90cc85b223f7bb035c11) - The guide a setup reads now has a `stream.unattended` text, and `loadGuide` sends `unattended=1` when its caller passes `unattended: true`. ([@Yonom](https://github.com/Yonom))
> - [#10797](https://github.com/assistant-ui/assistant-ui/pull/10797) [`a926a19`](https://github.com/assistant-ui/assistant-ui/commit/a926a19a80d1220925b36628f1a62614a7c767f9) - `setup` run by a coding agent now opens with what it is, which way to go (give the user the setup page link, or rerun with `--unattended` when nobody will answer), and how to stop it (`setup <url> cancel`). `--unattended` has the agent decide each choice and finish on its own. Over SSH without a forwarded display, in CI, or on a Linux or BSD machine with no display, setup opens no browser unless `BROWSER` or `SETUP_AGENT_BROWSER` names one. ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/react-opencode@0.2.37](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-opencode%400.2.37)
<sub>2026-11-24 · 14d ago</sub>

> **Patch Changes**
> - [#10781](https://github.com/assistant-ui/assistant-ui/pull/10781) [`361e21c`](https://github.com/assistant-ui/assistant-ui/commit/361e21c652878437291df8d0665620a8aeeb36f7) - An assistant message the user stops now ends as cancelled instead of failing with an "Aborted" error, so stopping a run no longer shows an error message. ([@micheal0034](https://github.com/micheal0034))

### [@assistant-ui/react-ink-markdown@0.0.57](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ink-markdown%400.0.57)
<sub>2026-11-24 · 14d ago</sub>

> **Patch Changes**
> - [#10609](https://github.com/assistant-ui/assistant-ui/pull/10609) [`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5) - fix: an unterminated OSC, DCS, SOS, PM or APC sequence now ends at its line, so the text on the following lines still shows. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5)]:
>   - @assistant-ui/react-ink@0.0.56

### [@assistant-ui/react-ink@0.0.56](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ink%400.0.56)
<sub>2026-11-24 · 14d ago</sub>

> **Patch Changes**
> - [#10609](https://github.com/assistant-ui/assistant-ui/pull/10609) [`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5) - fix: an unterminated OSC, DCS, SOS, PM or APC sequence now ends at its line, so the text on the following lines still shows. ([@Yonom](https://github.com/Yonom))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(docs): build appOS example dependencies only in docs dev (#11229)](https://github.com/assistant-ui/assistant-ui/commit/d74241ac6a5d2aa628864353f42e04803993c808) | Yonom |
| 2026-12-08 | [fix(docs): rebuild appOS bundles after stale dist/ or a build script …](https://github.com/assistant-ui/assistant-ui/commit/2204a86904b6100e6e57baf41c1379843a4236e3) | Yonom |
| 2026-12-08 | [fix(cloud): saves a reply whose run writes reach an older Cloud pod m…](https://github.com/assistant-ui/assistant-ui/commit/7996b782b6e67aecd786416b9fcd0d82ad749751) | Yonom |
| 2026-12-08 | [fix(docs): keep appOS example bundles by their Turbo build hash (#11226)](https://github.com/assistant-ui/assistant-ui/commit/117e82a66e598c0eb8ef9bf24ea4cae2f1c6136d) | Yonom |
| 2026-12-08 | [docs(changeset): explains older Assistant Cloud run behavior (#11225)](https://github.com/assistant-ui/assistant-ui/commit/20ab3b8fa60a070bb708137574f2904c323d0b71) | Yonom |
| 2026-12-08 | [fix(docs): rebuild appOS example bundles in docs dev after packages/u…](https://github.com/assistant-ui/assistant-ui/commit/0d1c509e46bab078dc8c422f3ce0dfd17ba780cf) | Yonom |
| 2026-12-08 | [feat(docs): run the Form-filling copilot example as an appOS app (#11…](https://github.com/assistant-ui/assistant-ui/commit/a7600b29e1aa08ac32a31914dd3502987a25cb1c) | Yonom |
| 2026-12-08 | [fix(core): runtime detach() logs its failure (#11223)](https://github.com/assistant-ui/assistant-ui/commit/97e3493105486ba27a2fcfb433ba29a11d7764de) | Yonom |
| 2026-12-07 | [fix(cli,docs): two tests no longer time out on a busy machine (#11222)](https://github.com/assistant-ui/assistant-ui/commit/c07b1e33dd29b8dc8fe26a9e83682ea212fca73e) | Yonom |
| 2026-12-07 | [fix(core): unmounting the new thread does nothing (#11221)](https://github.com/assistant-ui/assistant-ui/commit/7382af5ae88b3c5e59980f87597c3a1d8f327bba) | Yonom |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
