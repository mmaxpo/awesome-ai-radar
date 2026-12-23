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
| 🐞 **Open issues + PRs** | [19](https://github.com/assistant-ui/assistant-ui/issues) |
| 💻 **Languages** | TypeScript 85% · MDX 10% · JavaScript 3% · Python 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `conversational-ai` `radix-ui` `shadcn` `ui-components` `copilot` `chatbot` `vercel-ai-sdk` `ai-chatbot` `react-chatbot` `base-ui` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-11-22 |
| 📦 **Latest release** | [@assistant-ui/trajectory@0.1.3](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.3) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 287.2 MB |
| 🌐 **Website** | https://www.assistant-ui.com |

## 📦 Recent releases

### [@assistant-ui/trajectory@0.1.3](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/trajectory%400.1.3)
<sub>2026-12-22 · yesterday</sub>

> **Patch Changes**
> - [#11505](https://github.com/assistant-ui/assistant-ui/pull/11505) [`76aca16`](https://github.com/assistant-ui/assistant-ui/commit/76aca16348b3baf7e1e0869636002754ba0140cb) - feat: `TrajectoryTreeTranscript` from `@assistant-ui/trajectory/react/tree` draws a tree without ever referencing the converter or Shiki, so a bundle that only draws trees leaves both out ([@Yonom](https://github.com/Yonom))
> - Updated dependencies [[`3b5ac16`](https://github.com/assistant-ui/assistant-ui/commit/3b5ac16240951c389ca68910dff7b8293ab7c56f)]:
>   - cmdfold@0.2.2

### [setup-agent@0.2.7](https://github.com/assistant-ui/assistant-ui/releases/tag/setup-agent%400.2.7)
<sub>2026-12-22 · yesterday</sub>

> **Patch Changes**
> - [#11542](https://github.com/assistant-ui/assistant-ui/pull/11542) [`6a2cc76`](https://github.com/assistant-ui/assistant-ui/commit/6a2cc766a29f4bda32a074a3d7812c50c714790b) - Name a current model in the example for a malformed model answer. ([@Yonom](https://github.com/Yonom))

### [@assistant-ui/react-pi@0.0.39](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-pi%400.0.39)
<sub>2026-12-22 · yesterday</sub>

> **Patch Changes**
> - [#11521](https://github.com/assistant-ui/assistant-ui/pull/11521) [`b3bd364`](https://github.com/assistant-ui/assistant-ui/commit/b3bd3640f0bdabf5a2df6240090d2d1627587037) - fix(react-pi): emit `session_shutdown` before disposing live sessions in `deleteThread()` and `PiThreadSupervisor.dispose()` ([@embrace897](https://github.com/embrace897))
> - [#11513](https://github.com/assistant-ui/assistant-ui/pull/11513) [`f450a48`](https://github.com/assistant-ui/assistant-ui/commit/f450a48b1b862276e6088acdd3ae79302e65f280) - Emit `session_shutdown` before disposing an evicted Pi thread and wait for shutdown to finish before reopening, deleting, reading, or disposing the supervisor. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`fd31040`](https://github.com/assistant-ui/assistant-ui/commit/fd31040d7ffe7940ee329713ed87068a8a8047ea), [`ce5662e`](https://github.com/assistant-ui/assistant-ui/commit/ce5662e45be531874a5127661f52219e10ccf1e5), [`051af34`](https://github.com/assistant-ui/assistant-ui/commit/051af3400680fbbdf0aa84365359320d0f903ac3), [`86d94a1`](https://github.com/assistant-ui/assistant-ui/commit/86d94a1281386959939421642243f1e18247cec3)]:
>   - @assistant-ui/core@0.3.44
>   - assistant-stream@0.3.64

### [@assistant-ui/react-lexical@0.2.26](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-lexical%400.2.26)
<sub>2026-12-22 · yesterday</sub>

> **Patch Changes**
> - [#11381](https://github.com/assistant-ui/assistant-ui/pull/11381) [`80bc3a9`](https://github.com/assistant-ui/assistant-ui/commit/80bc3a9dd84804bb635b9ec9c2769b5bbfab0dfc) - `LexicalComposerInput` accepts an `extensions` prop (`readonly AnyLexicalExtensionArgument[]`) that registers extra Lexical extensions — custom nodes, themes, and extension plugins such as `AutoLinkExtension` — with the composer editor. Extensions are captured on mount only, so inline arrays never recreate the editor; remount with a React `key` to apply different extensions. Runtime cursor offsets now recurse into inline elements registered this way, so a caret inside a link or other inline element keeps its runtime offset across syncs. ([@jimmyallinai](https://github.com/jimmyallinai))

### [@assistant-ui/react-langgraph@0.14.46](https://github.com/assistant-ui/assistant-ui/releases/tag/%40assistant-ui/react-langgraph%400.14.46)
<sub>2026-12-22 · yesterday</sub>

> **Patch Changes**
> - [#11522](https://github.com/assistant-ui/assistant-ui/pull/11522) [`051af34`](https://github.com/assistant-ui/assistant-ui/commit/051af3400680fbbdf0aa84365359320d0f903ac3) - keep Allow and Deny on the reviewed tool calls when a stream adds or replaces messages. discard earlier decisions if the tool or its arguments change. ([@okisdev](https://github.com/okisdev))
> - Updated dependencies [[`fd31040`](https://github.com/assistant-ui/assistant-ui/commit/fd31040d7ffe7940ee329713ed87068a8a8047ea), [`ce5662e`](https://github.com/assistant-ui/assistant-ui/commit/ce5662e45be531874a5127661f52219e10ccf1e5), [`051af34`](https://github.com/assistant-ui/assistant-ui/commit/051af3400680fbbdf0aa84365359320d0f903ac3), [`86d94a1`](https://github.com/assistant-ui/assistant-ui/commit/86d94a1281386959939421642243f1e18247cec3)]:
>   - @assistant-ui/core@0.3.44
>   - @assistant-ui/react-langchain@0.1.2
>   - assistant-stream@0.3.64

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(markdown): share sessions and refresh inherited overrides (#11606)](https://github.com/assistant-ui/assistant-ui/commit/b9a46b7ff0b431a632a4049630aef1db60a30b1f) | okisdev |
| 2026-12-23 | [fix(scripts): keep docs skill references on the CLI pin (#11605)](https://github.com/assistant-ui/assistant-ui/commit/aee5f2cde57f851a6724c704b26b83a9670fbe7c) | okisdev |
| 2026-12-23 | [perf(react-opencode): reuses settled messages while replies stream (#…](https://github.com/assistant-ui/assistant-ui/commit/09758bd2d5e25ec5c70b043c296133b38ccc4d26) | m3-akh01 |
| 2026-12-23 | [feat(trajectory): import OpenCode session exports (#11601)](https://github.com/assistant-ui/assistant-ui/commit/50899e8b6ab6a594b655f6b8102337d8a324dee7) | okisdev |
| 2026-12-23 | [fix(heat-graph): keeps autoLevels levels integral (#11598)](https://github.com/assistant-ui/assistant-ui/commit/8ec73dd4332c4edf462a15093d88c5431977605a) | jimmyallinai |
| 2026-12-23 | [fix(react-langchain): skips invalid UI state entries (#11597)](https://github.com/assistant-ui/assistant-ui/commit/1c801a4fb3fae45a525b862ec241a99ff0046fa9) | jimmyallinai |
| 2026-12-23 | [fix(react-langgraph): keeps streamed text with malformed tool fields …](https://github.com/assistant-ui/assistant-ui/commit/9791a8735d99974b4f8a5e62506dcfd0d1378ec1) | jimmyallinai |
| 2026-12-23 | [fix(react-google-adk): converts snake_case ADK events safely (#11587)](https://github.com/assistant-ui/assistant-ui/commit/e1d21511edd4c1772f2dfe1c5433b4169c0088df) | nawazish2 |
| 2026-12-23 | [fix(react-langgraph): ignores invalid UI state entries (#11591)](https://github.com/assistant-ui/assistant-ui/commit/bddf00059432c3d20ccce9ed83f7aa46bc0bcb30) | sameerkali |
| 2026-12-23 | [fix(react-data-stream): skips malformed messages during serialization…](https://github.com/assistant-ui/assistant-ui/commit/8dd5e9239fffc7201039c5534fee26d0f33aef5f) | nawazish2 |

[See all commits ↗](https://github.com/assistant-ui/assistant-ui/commits)

## ⬇️ Get it

```bash
git clone https://github.com/assistant-ui/assistant-ui.git
```
