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
| ⭐ **Stars** | 157.3k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/langflow-ai/langflow/issues) |
| 💻 **Languages** | Python 72% · TypeScript 21% · JavaScript 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `react-flow` `chatgpt` `large-language-models` `generative-ai` `agents` `multiagent` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-02-08 |
| 📦 **Latest release** | [v1.14.1](https://github.com/langflow-ai/langflow/releases/tag/v1.14.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1781.7 MB |
| 🌐 **Website** | http://www.langflow.org |

## 📦 Recent releases

### [v1.14.1](https://github.com/langflow-ai/langflow/releases/tag/v1.14.1) — 1.14.1
<sub>2026-12-15 · yesterday</sub>

> **Component compatibility changes**
> No acknowledged component contract breaks were found.
> **What's Changed**
> **✨ New Features**
> * feat(triggers): full-page events, simpler UI, scheduler fixes by @Cristhianzl in https://github.com/langflow-ai/langflow/pull/17069
> **🐛 Bug Fixes**
> …

### [v1.14.0](https://github.com/langflow-ai/langflow/releases/tag/v1.14.0) — 1.14.0
<sub>2026-12-08 · 8d ago</sub>

> **Component compatibility changes**
> **ALTK Agent retirement in langflow**
> Saved component `ext:altk:ALTKAgentComponent@official` is retired in the target contract. The compatibility identity remains available for inspection, while execution requires manual replacement.
> Replace the saved ALTK node manually with the [Agent component](https://docs.langflow.org/components-agents). Reconfigure its model and tools from the retained settings, reconnect its edges, and test the flow. Review the former tool-validation and post-tool reflection requirements before enabling it. The Agent component does not automatically reproduce those ALTK behaviors.
> Release comparison `langflow` 1.13.5 to 1.14.0.
> - Break identity `9892bb6df3c4ef762a3e4a9a96e224d3fefeda2d144a29879aff4153fb70d736`
> …

### [v1.13.5](https://github.com/langflow-ai/langflow/releases/tag/v1.13.5) — 1.13.5
<sub>2026-12-01 · 15d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix(git): validate clone URL authorities consistently by @erichare in https://github.com/langflow-ai/langflow/pull/16586
> * fix(processing): keep flow expansion isolated from the component index by @erichare in https://github.com/langflow-ai/langflow/pull/16587
> * fix(sdk): constrain project export filenames by @erichare in https://github.com/langflow-ai/langflow/pull/16585
> * fix: restrict generated component access to internal services by @erichare in https://github.com/langflow-ai/langflow/pull/16588
> …

### [v1.13.4](https://github.com/langflow-ai/langflow/releases/tag/v1.13.4) — 1.13.4
<sub>2026-11-24 · 22d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix: enforce component logging policy by @erichare in https://github.com/langflow-ai/langflow/pull/16476
> * fix(mcp): require credentials for project file resources by @erichare in https://github.com/langflow-ai/langflow/pull/16477
> * fix(mcp): require an active project owner by @erichare in https://github.com/langflow-ai/langflow/pull/16478
> * fix(mcp): scope tool caches to Langflow sessions by @erichare in https://github.com/langflow-ai/langflow/pull/16500
> …

### [v1.13.3](https://github.com/langflow-ai/langflow/releases/tag/v1.13.3) — 1.13.3
<sub>2026-11-17 · 29d ago</sub>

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
| 2026-12-15 | [chore: merge release-1.14.1 into main](https://github.com/langflow-ai/langflow/commit/b9ba7fa3c00f41809ed0ba8e012e84b2f302e741) | erichare |
| 2026-12-15 | [feat(triggers): full-page events, simpler UI, scheduler fixes (#17069)](https://github.com/langflow-ai/langflow/commit/0557add260c75c95c4b89b17ae367b56eb24bbf2) | Cristhianzl |
| 2026-12-15 | [fix(assistant): restrict source loaders in generated components (#17066)](https://github.com/langflow-ai/langflow/commit/d6f66c7cc49c31822e8552d8c885f2101049b3da) | erichare |
| 2026-12-15 | [fix(lfx): skip warnings for sampled-out spans and log absent services…](https://github.com/langflow-ai/langflow/commit/2c4dd19d412a7eaaa5f2f50382fbccf1bc3b7334) | erichare |
| 2026-12-15 | [fix(chat): render LaTeX math in chat messages (KaTeX, $$ / \( \) / \[…](https://github.com/langflow-ai/langflow/commit/9b97acaf70b65cc832215a5cae4d8d5e6fa7d31a) | olayinkaadelakun |
| 2026-12-15 | [fix(flows): give every flow a version token (#16977)](https://github.com/langflow-ai/langflow/commit/57855f4114f8c43507216147b1673ae8e1c1ede2) | ogabrielluiz |
| 2026-12-15 | [fix(lfx): keep reserved dirs out of glob and grep results (#17058)](https://github.com/langflow-ai/langflow/commit/f9872dcb59043f6b691cb95d958636e76f32bd2c) | Cristhianzl |
| 2026-12-15 | [fix(mcp): follow nextCursor when listing MCP server tools (#17059)](https://github.com/langflow-ai/langflow/commit/cc9eb9f96eef0f0130b21a9de431caddeefa4c71) | Cristhianzl |
| 2026-12-15 | [fix(assistant): tell an account out of credit to check billing, not t…](https://github.com/langflow-ai/langflow/commit/deee8dd840ba093741efc82397c43673dd4969e7) | ogabrielluiz |
| 2026-12-15 | [fix(frontend): keep the token of the client's own save when a rename …](https://github.com/langflow-ai/langflow/commit/6381a55b998c47199cf52bf96dad401706495f6a) | ogabrielluiz |

[See all commits ↗](https://github.com/langflow-ai/langflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langflow-ai/langflow.git
```
