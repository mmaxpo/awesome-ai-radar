# volcengine/OpenViking

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/volcengine/OpenViking)

> Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Context database for agents: memory + RAG + skills |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 43.6k |
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 53% · TypeScript 26% · Rust 9% · JavaScript 4% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.5.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.5.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 461.6 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [openviking-superagent-windows@0.5.8-final-preview.1-windows-preview-04469169e758](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.5.8-final-preview.1-windows-preview-04469169e758) — OpenViking SuperAgent Windows preview 0.5.8-final-preview.1-windows-preview-0446… _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.5.8-final-preview.1` from 04469169e75833aecf203b3d2ff1fc930f965c91.
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.5.8-final-preview.1` release.
> …

### [openviking-superagent@0.5.8-final-preview.1](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.8-final-preview.1) — OpenViking SuperAgent 0.5.8-final-preview.1 _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.8-final-preview.1/install.sh | sh -s -- --version 0.5.8-final-preview.1
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent-windows@0.5.8-final-preview-windows-preview-61ecd584edf6](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent-windows%400.5.8-final-preview-windows-preview-61ecd584edf6) — OpenViking SuperAgent Windows preview 0.5.8-final-preview-windows-preview-61ecd5… _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> Windows x64 preview of OpenViking SuperAgent, built for `openviking-superagent@0.5.8-final-preview` from 61ecd584edf67f632f0220a6bf30a2c8636f44fb (the tag plus #9185).
> Install the current Windows preview:
> ```powershell
> irm https://ovrelease.tos-cn-beijing.volces.com/superagent/install.ps1 | iex
> ```
> To install this ZIP by hand, see README.md below. macOS / Linux packages are in the `openviking-superagent@0.5.8-final-preview` release.
> …

### [react@0.5.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.5.0) — @openviking/react 0.5.0
<sub>2026-12-09 · 2d ago</sub>

> **en-US**
> **Minor Changes**
> - Bundle built-in Agentic UI components for FilePreview and VikingBot and remove the optional `@ark-design/ui` peer dependency. Replace Arco Design Notification usage with the shared stacked notification component, defer VikingBot citation popover portals until the trigger mounts for SSR safety, keep session ID copying available in read-only session history, and scope command suggestion Escape handling to the console trigger and panel.
> - Include PDFium and Noto font licenses in the npm package and restore missing viewer assets during incremental builds. Host errors now appear in the default task stack, and updating the request error callback preserves the SDK client.
> - Use single braces for translation variables, such as `{name}`, including in translations supplied through `initI18n` or `addResourceBundle`. The collapsed notification now shows the actual count.
> **Patch Changes**
> …

### [openviking-superagent@0.5.8-final-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.8-final-preview) — OpenViking SuperAgent 0.5.8-final-preview _(pre-release)_
<sub>2026-12-09 · 2d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.8-final-preview/install.sh | sh -s -- --version 0.5.8-final-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(localfs): preserve directory read errors and parallelize listings…](https://github.com/volcengine/OpenViking/commit/435740bffe4c27b4a76979998ab3002d1047f475) | baojun-zhang |
| 2026-12-11 | [refactor(tasks): remove legacy in-memory delivery guards (#9275)](https://github.com/volcengine/OpenViking/commit/f94b4d56a11a29d6df4124f0256882a6b3a5d545) | runyunzhou |
| 2026-12-11 | [feat(grep): 在搜索匹配结果中返回完整文件大小 (#9269)](https://github.com/volcengine/OpenViking/commit/9716dc3769ec0e08daba52e669cf7bc292b0ee05) | hezhang-1216 |
| 2026-12-11 | [feat(ovpack): support account backup domains in CLI and SDKs (#9168)](https://github.com/volcengine/OpenViking/commit/92241fbee9db247ce3ae7032c84b7d4749bda136) | zhanglistar |
| 2026-12-11 | [perf(localfs): remove redundant metadata check from file reads (#9271)](https://github.com/volcengine/OpenViking/commit/52dc8cee48e04e7ad2911066533e849a77224430) | baojun-zhang |
| 2026-12-11 | [feat(ovpack): expose account domains and cover HTTP restore contracts…](https://github.com/volcengine/OpenViking/commit/bd95f247151b827de20af60ef739e6d3c0b7a7d8) | zhanglistar |
| 2026-12-11 | [feat(models): 离线模型队列与 AIMD 限流恢复 (#9098)](https://github.com/volcengine/OpenViking/commit/03b859fcbd4ae57766234984aec60b2c58c13683) | zhoujh01 |
| 2026-12-11 | [fix(helm): add startupProbe to survive slow container starts (#8921)](https://github.com/volcengine/OpenViking/commit/bef1b4704e80a0c7205c157c16b114d835b5a953) | murong00 |
| 2026-12-11 | [fix(compile): tolerate empty L0 and bound target tag retries (#9266)](https://github.com/volcengine/OpenViking/commit/5573452c17d9adea861680f67a2a186cda65113d) | fujiajie666 |
| 2026-12-11 | [fix(rerank): honor configured timeout for cohere and litellm provider…](https://github.com/volcengine/OpenViking/commit/cfed9571cd863da613519b14148d3bd7e48fdd64) | murong00 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
