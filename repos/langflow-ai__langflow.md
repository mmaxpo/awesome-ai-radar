# langflow-ai/langflow

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/langflow-ai/langflow)

> Langflow is a powerful tool for building and deploying AI-powered agents and workflows.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Visual drag-and-drop builder for agents and RAG |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 157.5k |
| 🍴 **Forks** | 10.6k |
| 🐞 **Open issues + PRs** | [1.6k](https://github.com/langflow-ai/langflow/issues) |
| 💻 **Languages** | Python 72% · TypeScript 21% · JavaScript 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `react-flow` `chatgpt` `large-language-models` `generative-ai` `agents` `multiagent` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-02-08 |
| 📦 **Latest release** | [v1.14.1](https://github.com/langflow-ai/langflow/releases/tag/v1.14.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1816.1 MB |
| 🌐 **Website** | http://www.langflow.org |

## 📦 Recent releases

### [v1.14.1](https://github.com/langflow-ai/langflow/releases/tag/v1.14.1) — 1.14.1
<sub>2026-12-15 · 11d ago</sub>

> **Component compatibility changes**
> No acknowledged component contract breaks were found.
> **What's Changed**
> **✨ New Features**
> * feat(triggers): full-page events, simpler UI, scheduler fixes by @Cristhianzl in https://github.com/langflow-ai/langflow/pull/17069
> **🐛 Bug Fixes**
> …

### [v1.14.0](https://github.com/langflow-ai/langflow/releases/tag/v1.14.0) — 1.14.0
<sub>2026-12-08 · 18d ago</sub>

> **Component compatibility changes**
> **ALTK Agent retirement in langflow**
> Saved component `ext:altk:ALTKAgentComponent@official` is retired in the target contract. The compatibility identity remains available for inspection, while execution requires manual replacement.
> Replace the saved ALTK node manually with the [Agent component](https://docs.langflow.org/components-agents). Reconfigure its model and tools from the retained settings, reconnect its edges, and test the flow. Review the former tool-validation and post-tool reflection requirements before enabling it. The Agent component does not automatically reproduce those ALTK behaviors.
> Release comparison `langflow` 1.13.5 to 1.14.0.
> - Break identity `9892bb6df3c4ef762a3e4a9a96e224d3fefeda2d144a29879aff4153fb70d736`
> …

### [v1.13.5](https://github.com/langflow-ai/langflow/releases/tag/v1.13.5) — 1.13.5
<sub>2026-12-01 · 25d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix(git): validate clone URL authorities consistently by @erichare in https://github.com/langflow-ai/langflow/pull/16586
> * fix(processing): keep flow expansion isolated from the component index by @erichare in https://github.com/langflow-ai/langflow/pull/16587
> * fix(sdk): constrain project export filenames by @erichare in https://github.com/langflow-ai/langflow/pull/16585
> * fix: restrict generated component access to internal services by @erichare in https://github.com/langflow-ai/langflow/pull/16588
> …

### [v1.13.4](https://github.com/langflow-ai/langflow/releases/tag/v1.13.4) — 1.13.4
<sub>2026-11-24 · 1mo ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix: enforce component logging policy by @erichare in https://github.com/langflow-ai/langflow/pull/16476
> * fix(mcp): require credentials for project file resources by @erichare in https://github.com/langflow-ai/langflow/pull/16477
> * fix(mcp): require an active project owner by @erichare in https://github.com/langflow-ai/langflow/pull/16478
> * fix(mcp): scope tool caches to Langflow sessions by @erichare in https://github.com/langflow-ai/langflow/pull/16500
> …

### [v1.13.3](https://github.com/langflow-ai/langflow/releases/tag/v1.13.3) — 1.13.3
<sub>2026-11-17 · 1mo ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix(nextplaid): restore 1.13 component template loading by @erichare in https://github.com/langflow-ai/langflow/pull/16339
> * fix: enforce custom component policy in background workflows by @erichare in https://github.com/langflow-ai/langflow/pull/16383
> * fix(auth): invalidate native sessions after password changes by @erichare in https://github.com/langflow-ai/langflow/pull/16446
> * fix(deps): easy dependency upgrades for 1.13.3 by @Adam-Aghili in https://github.com/langflow-ai/langflow/pull/16382
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(ci): fall back from unzip when extracting Windows Playwright blob…](https://github.com/langflow-ai/langflow/commit/25c7159367cea9af589d15b446d375792d9b4de5) | erichare |
| 2026-12-23 | [fix(ci): retry PyPI lookups before nightly bundle publishing (#17272)](https://github.com/langflow-ai/langflow/commit/b5ba8b0c219808e92c3d3478fd21886f049a8e8e) | erichare |
| 2026-12-22 | [ci: temporarily skip the Slack notification in nightly builds (#17258)](https://github.com/langflow-ai/langflow/commit/e4cbb6861ef2faa30c4abd5bc488e8d78a613bb9) | erichare |
| 2026-12-18 | [fix(ci): split Python 3.15 experimental jobs into dedicated reusable …](https://github.com/langflow-ai/langflow/commit/28adacade959d86f06041b86154a5cdefc86b3f1) | erichare |
| 2026-12-18 | [fix(ci): run the Python 3.15 preview in nightly builds from main](https://github.com/langflow-ai/langflow/commit/4319299ed8f3b80c9f3615c68d20ad67289d1b2e) | erichare |
| 2026-12-15 | [chore: merge release-1.14.1 into main](https://github.com/langflow-ai/langflow/commit/b9ba7fa3c00f41809ed0ba8e012e84b2f302e741) | erichare |
| 2026-12-15 | [feat(triggers): full-page events, simpler UI, scheduler fixes (#17069)](https://github.com/langflow-ai/langflow/commit/0557add260c75c95c4b89b17ae367b56eb24bbf2) | Cristhianzl |
| 2026-12-15 | [fix(assistant): restrict source loaders in generated components (#17066)](https://github.com/langflow-ai/langflow/commit/d6f66c7cc49c31822e8552d8c885f2101049b3da) | erichare |
| 2026-12-15 | [fix(lfx): skip warnings for sampled-out spans and log absent services…](https://github.com/langflow-ai/langflow/commit/2c4dd19d412a7eaaa5f2f50382fbccf1bc3b7334) | erichare |
| 2026-12-15 | [fix(chat): render LaTeX math in chat messages (KaTeX, $$ / \( \) / \[…](https://github.com/langflow-ai/langflow/commit/9b97acaf70b65cc832215a5cae4d8d5e6fa7d31a) | olayinkaadelakun |

[See all commits ↗](https://github.com/langflow-ai/langflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langflow-ai/langflow.git
```
