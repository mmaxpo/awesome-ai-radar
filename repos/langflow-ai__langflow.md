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
| ⭐ **Stars** | 157.2k |
| 🍴 **Forks** | 10.5k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/langflow-ai/langflow/issues) |
| 💻 **Languages** | Python 72% · TypeScript 21% · JavaScript 6% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `react-flow` `chatgpt` `large-language-models` `generative-ai` `agents` `multiagent` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-02-08 |
| 📦 **Latest release** | [v1.14.0](https://github.com/langflow-ai/langflow/releases/tag/v1.14.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1760.3 MB |
| 🌐 **Website** | http://www.langflow.org |

## 📦 Recent releases

### [v1.14.0](https://github.com/langflow-ai/langflow/releases/tag/v1.14.0) — 1.14.0
<sub>2026-12-08 · yesterday</sub>

> **Component compatibility changes**
> **ALTK Agent retirement in langflow**
> Saved component `ext:altk:ALTKAgentComponent@official` is retired in the target contract. The compatibility identity remains available for inspection, while execution requires manual replacement.
> Replace the saved ALTK node manually with the [Agent component](https://docs.langflow.org/components-agents). Reconfigure its model and tools from the retained settings, reconnect its edges, and test the flow. Review the former tool-validation and post-tool reflection requirements before enabling it. The Agent component does not automatically reproduce those ALTK behaviors.
> Release comparison `langflow` 1.13.5 to 1.14.0.
> - Break identity `9892bb6df3c4ef762a3e4a9a96e224d3fefeda2d144a29879aff4153fb70d736`
> …

### [v1.13.5](https://github.com/langflow-ai/langflow/releases/tag/v1.13.5) — 1.13.5
<sub>2026-12-01 · 9d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix(git): validate clone URL authorities consistently by @erichare in https://github.com/langflow-ai/langflow/pull/16586
> * fix(processing): keep flow expansion isolated from the component index by @erichare in https://github.com/langflow-ai/langflow/pull/16587
> * fix(sdk): constrain project export filenames by @erichare in https://github.com/langflow-ai/langflow/pull/16585
> * fix: restrict generated component access to internal services by @erichare in https://github.com/langflow-ai/langflow/pull/16588
> …

### [v1.13.4](https://github.com/langflow-ai/langflow/releases/tag/v1.13.4) — 1.13.4
<sub>2026-11-24 · 16d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix: enforce component logging policy by @erichare in https://github.com/langflow-ai/langflow/pull/16476
> * fix(mcp): require credentials for project file resources by @erichare in https://github.com/langflow-ai/langflow/pull/16477
> * fix(mcp): require an active project owner by @erichare in https://github.com/langflow-ai/langflow/pull/16478
> * fix(mcp): scope tool caches to Langflow sessions by @erichare in https://github.com/langflow-ai/langflow/pull/16500
> …

### [v1.13.3](https://github.com/langflow-ai/langflow/releases/tag/v1.13.3) — 1.13.3
<sub>2026-11-17 · 22d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix(nextplaid): restore 1.13 component template loading by @erichare in https://github.com/langflow-ai/langflow/pull/16339
> * fix: enforce custom component policy in background workflows by @erichare in https://github.com/langflow-ai/langflow/pull/16383
> * fix(auth): invalidate native sessions after password changes by @erichare in https://github.com/langflow-ai/langflow/pull/16446
> * fix(deps): easy dependency upgrades for 1.13.3 by @Adam-Aghili in https://github.com/langflow-ai/langflow/pull/16382
> …

### [v1.13.2](https://github.com/langflow-ai/langflow/releases/tag/v1.13.2) — 1.13.2
<sub>2026-11-10 · 29d ago</sub>

> **What's Changed**
> **🐛 Bug Fixes**
> * fix: backport 1.13.1 fixes and image security updates to 1.12.9 by @erichare in https://github.com/langflow-ai/langflow/pull/16119
> * fix: absorb lxml and Mako image workarounds for 1.12.9 by @erichare in https://github.com/langflow-ai/langflow/pull/16123
> * fix: authenticate starter project MCP clients in auto-login mode by @erichare in https://github.com/langflow-ai/langflow/pull/16151
> * fix: preserve document identities during knowledge base ingestion by @erichare in https://github.com/langflow-ai/langflow/pull/16134
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [chore: merge release-1.14.0 into main](https://github.com/langflow-ai/langflow/commit/153b63a948ef2a44ce0c65fc36eaa77772533974) | erichare |
| 2026-12-08 | [docs: clarify Python support for Langflow 1.14 (#16908)](https://github.com/langflow-ai/langflow/commit/ed91fed1fd40bbed6a159afd46671778b0db2d6c) | erichare |
| 2026-12-08 | [fix(auth): make RSA key loading survive key rotation and read-only mo…](https://github.com/langflow-ai/langflow/commit/42bc90bdb95de347fb885153c1a1d32abdd25b59) | ogabrielluiz |
| 2026-12-08 | [docs: bump version to 1.14 (#16903)](https://github.com/langflow-ai/langflow/commit/bfbb32fc48a88da417b5d5f9f2cbcb790a1592d9) | mendonk |
| 2026-12-08 | [fix(kb): check the folder allow-list before touching the filesystem (…](https://github.com/langflow-ai/langflow/commit/fcb9a2ab7302ef08fccc38276c0738bba9322d86) | erichare |
| 2026-12-08 | [fix(plivo): stop reading server credentials into component defaults (…](https://github.com/langflow-ai/langflow/commit/32e9bad6eae648383f5bd4d9fc2844e567b43a48) | erichare |
| 2026-12-08 | [fix(deps): update release-1.14.0 frontend dependencies (#16818)](https://github.com/langflow-ai/langflow/commit/40147c9f31f6ba0cb42b3963333bd0d07046fe08) | Adam-Aghili |
| 2026-12-08 | [fix(mcp): pass deployment-bound variables to embedded MCP servers (#1…](https://github.com/langflow-ai/langflow/commit/0365dc2a45732e54e7f1c72f4e1288d9491e3cff) | Jkavia |
| 2026-12-08 | [fix(graph): refuse cycles that no Loop or If-Else controls (#16883)](https://github.com/langflow-ai/langflow/commit/189285428687ea1247688d7b2f4c558f8dff7914) | Cristhianzl |
| 2026-12-08 | [fix(playground): refuse a visitor attachment name too long to store (…](https://github.com/langflow-ai/langflow/commit/c3151768202ab43067c1fd4f2165285915aac4de) | erichare |

[See all commits ↗](https://github.com/langflow-ai/langflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langflow-ai/langflow.git
```
