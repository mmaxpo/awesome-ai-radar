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
| ⭐ **Stars** | 13.5k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [85](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 10% · JavaScript 3% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [setup-agent@0.2.3](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.3) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 262.1 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [setup-agent@0.2.3](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.3)
<sub>2026-11-24 · 4d ago</sub>

> **Patch Changes**
> - [#10801](https://github.com/assistant-ui/assistant-ui/pull/10801) [`4a0d2a5`](https://github.com/assistant-ui/assistant-ui/commit/4a0d2a5b9f04c8fb7ff9cd224827a958096b52dc) - A setup whose coding agent's stream has been gone for an hour while its setup page stayed awake (the agent stopped it, or its machine or sandbox went away) now ends as cancelled, with a note to run setup again, instead of staying half-finished. A sleep that silences both the page and the agent does not end it. ([@Yonom](https://github.com/Yonom))
> - [#10798](https://github.com/assistant-ui/assistant-ui/pull/10798) [`f91eb36`](https://github.com/assistant-ui/assistant-ui/commit/f91eb36ee688059c9eed90cc85b223f7bb035c11) - The guide a setup reads now has a `stream.unattended` text, and `loadGuide` sends `unattended=1` when its caller passes `unattended: true`. ([@Yonom](https://github.com/Yonom))
> - [#10797](https://github.com/assistant-ui/assistant-ui/pull/10797) [`a926a19`](https://github.com/assistant-ui/assistant-ui/commit/a926a19a80d1220925b36628f1a62614a7c767f9) - `setup` run by a coding agent now opens with what it is, which way to go (give the user the setup page link, or rerun with `--unattended` when nobody will answer), and how to stop it (`setup <url> cancel`). `--unattended` has the agent decide each choice and finish on its own. Over SSH without a forwarded display, in CI, or on a Linux or BSD machine with no display, setup opens no browser unless `BROWSER` or `SETUP_AGENT_BROWSER` names one. ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/react-opencode@0.2.37](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-opencode%400.2.37)
<sub>2026-11-24 · 4d ago</sub>

> **Patch Changes**
> - [#10781](https://github.com/assistant-ui/assistant-ui/pull/10781) [`361e21c`](https://github.com/assistant-ui/assistant-ui/commit/361e21c652878437291df8d0665620a8aeeb36f7) - An assistant message the user stops now ends as cancelled instead of failing with an "Aborted" error, so stopping a run no longer shows an error message. ([@micheal0034](https://github.com/micheal0034))

### [@assistant-ui/react-ink-markdown@0.0.57](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ink-markdown%400.0.57)
<sub>2026-11-24 · 4d ago</sub>

> **Patch Changes**
> - [#10609](https://github.com/assistant-ui/assistant-ui/pull/10609) [`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5) - fix: an unterminated OSC, DCS, SOS, PM or APC sequence now ends at its line, so the text on the following lines still shows. ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5)]:
>   - @assistant-ui/react-ink@0.0.56

### [@assistant-ui/react-ink@0.0.56](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-ink%400.0.56)
<sub>2026-11-24 · 4d ago</sub>

> **Patch Changes**
> - [#10609](https://github.com/assistant-ui/assistant-ui/pull/10609) [`7a89603`](https://github.com/assistant-ui/assistant-ui/commit/7a89603ccf7ab5e36c0a91fac49bb1818ca5b8d5) - fix: an unterminated OSC, DCS, SOS, PM or APC sequence now ends at its line, so the text on the following lines still shows. ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/react-generative-ui@0.1.12](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-generative-ui%400.1.12)
<sub>2026-11-24 · 4d ago</sub>

> **Patch Changes**
> - Updated dependencies []:
>   - @assistant-ui/generative-ui@0.0.13

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [feat(docs): browse assistant-ui items in one library (#11001)](https://github.com/assistant-ui/assistant-ui/commit/38e653bf2c42793e04467171156b2610c11efc0e) | aiellie |
| 2026-11-29 | [ci(templates): verify vendored archives against provenance (#10816)](https://github.com/assistant-ui/assistant-ui/commit/5a5354c7fb8eaa986a0e7c615e153053b555a6d5) | Yonom |
| 2026-11-29 | [chore(evals): agent-docs fences file reads and counts refusals (#10993)](https://github.com/assistant-ui/assistant-ui/commit/44781229de50a08b05da6bca8f2eb3af5a92015c) | Yonom |
| 2026-11-29 | [fix(cli): setup agents use full setup commands (#10992)](https://github.com/assistant-ui/assistant-ui/commit/f4a873e131008e4b8919d3a2148022c2528fb7fe) | Yonom |
| 2026-11-29 | [fix(deps): update hono to 4.13.23 (#10990)](https://github.com/assistant-ui/assistant-ui/commit/2f4a8f678d96ec64c936197eb9b6e99cf2eaaff9) | rupic-app[bot] |
| 2026-11-28 | [docs(home): restores the short homepage setup prompt (#10991)](https://github.com/assistant-ui/assistant-ui/commit/43713e99207ac074225c83e242d5e74545edb91e) | Yonom |
| 2026-11-27 | [fix(docs): preserve paths and variants on markdown misses (#10955)](https://github.com/assistant-ui/assistant-ui/commit/98c2aa0873e5c03a2ea6936f71a882785f0f9b07) | okisdev |
| 2026-11-27 | [fix(core): keeps prepended history from settling in-transit sends (#1…](https://github.com/assistant-ui/assistant-ui/commit/b691d368a01c7874ff869a3e5e6d58557f3e88b6) | pratik340 |
| 2026-11-27 | [fix(core): external-store messages appear before paint (#10881)](https://github.com/assistant-ui/assistant-ui/commit/289119ed2019a0f83f698be867280c9ffd69d3ff) | Yonom |
| 2026-11-27 | [fix(docs): serves homepage and missing pages as markdown (#10870)](https://github.com/assistant-ui/assistant-ui/commit/6e3c1f12527816bfbf946ac8af8e3dcfa4f2f309) | Kinfe123 |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
