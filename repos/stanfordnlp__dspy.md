# stanfordnlp/dspy

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/stanfordnlp/dspy)

> DSPy: The framework for programming—not prompting—language models

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | ✍️ Prompting & LLM programming |
| **Project** | — |
| **Why it's worth a look** | Program and auto-optimize prompts instead of hand-writing them |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 39.6k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [942](https://github.com/stanfordnlp/dspy/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.0](https://github.com/stanfordnlp/dspy/releases/tag/3.5.0) — 2026-11-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 185.9 MB |
| 🌐 **Website** | https://dspy.ai |

## 📦 Recent releases

### [3.5.0](https://github.com/stanfordnlp/dspy/releases/tag/3.5.0)
<sub>2026-11-10 · 1mo ago</sub>

> **DSPy 3.5: A Lighter, Faster Foundation**
> DSPy 3.5 brings a lighter LM layer, graduated core modules, and new History and image capabilities for RLM.
> **Upgrading from 3.4.1**
> **This release changes prompts, defaults and APIs.** Read the [upgrade guide](https://dspy.ai/current/community/upgrading-to-3-5/) for breaking changes, migration steps and compatibility limits, and re-evaluate optimized programs.
> **Highlights**
> **RLM, Flex and GEPA graduate**
> …

### [3.4.1](https://github.com/stanfordnlp/dspy/releases/tag/3.4.1)
<sub>2026-10-12 · 2mo ago</sub>

> **DSPy 3.4.1**
> DSPy 3.4.1 makes GEPA's structured `InstructionProposer` the default instruction proposer and lets `dspy.RLM` build DSPy sub-agents from inside its REPL. It also adds Python 3.15 support, fixes a 3.4.0 import crash, and includes streaming, adapter, and interpreter fixes.
> ```bash
> pip install --upgrade "dspy==3.4.1"
> ```
> **Upgrade notices.** GEPA's default reflection request changes shape, so optimization results can differ from 3.4.0 even with the same seed. The reflection LM must now be a `dspy.LM` that can return JSON. Every RLM prompt now includes a sub-agent section, and `max_llm_calls` now also counts sub-agent LM calls. `dspy.ReActV2` signatures can no longer declare inputs named `history` or `tools`. Programs saved on 3.4.0 with a null `Score` level no longer load. See [API and Compatibility Changes](#api-and-compatibility-changes).
> …

### [3.4.0](https://github.com/stanfordnlp/dspy/releases/tag/3.4.0)
<sub>2026-09-25 · 2mo ago</sub>

> **DSPy 3.4.0**
> DSPy 3.4 introduces **Jev integration through TypeSafe**, with three experimental decision types—`Noul`, `Choice`, and `Score`—that bring probability evidence into ordinary DSPy signatures. ReAnchor calibrates those decisions against your program's metric. This release also introduces native LM engines, a local CPython interpreter for trusted code, async ReActV2, and versioned documentation.
> ```bash
> pip install --upgrade "dspy==3.4.0"
> **Include the optional TypeSafe client for Jev:**
> pip install --upgrade "dspy[typesafe]==3.4.0"
> …

### [3.4.0b1](https://github.com/stanfordnlp/dspy/releases/tag/3.4.0b1) _(pre-release)_
<sub>2026-09-11 · 3mo ago</sub>

> **DSPy 3.4.0 Beta 1**
> DSPy 3.4.0b1 is the first beta of 3.4. It moves language-model execution to a shared engine interface, adds a local CPython interpreter for trusted code, and brings async execution to ReActV2. It also adds custom Flex code proposals in GEPA and fixes evaluation, streaming, and demonstration-sampling bugs.
> **This is a prerelease, not the stable 3.4.0 release.** APIs and behavior may change before stable. We especially welcome feedback on native versus LiteLLM compatibility, tool calling and streaming, custom LM migration, saved programs, and multi-answer latency and costs. Please include your engine selection and a minimal reproduction when reporting issues.
> Install this beta explicitly:
> ```bash
> pip install --upgrade "dspy==3.4.0b1"
> …

### [3.3.1](https://github.com/stanfordnlp/dspy/releases/tag/3.3.1)
<sub>2026-08-21 · 3mo ago</sub>

> **DSPy 3.3.1**
> DSPy 3.3.1 contains many interpreter fixes and improvements. It makes `PythonInterpreter`
> easier to install, substantially strengthens sandbox isolation and request
> handling, and adds end-to-end visibility into interpreter execution. The release
> also improves optimizer throughput, adapter correctness, and MCP compatibility.
> **Highlights**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [chore(dspy): require Deno 2.9.9 for the V8 JSON.parse fix (#11138)](https://github.com/stanfordnlp/dspy/commit/eeb5b99431dcec272bd95d7dc5ac1a13d440e123) | isaacbmiller |
| 2026-12-17 | [perf(dspy): partition signature fields once and build one model (#11111)](https://github.com/stanfordnlp/dspy/commit/23293ee26ceac6feb46e03ed993de4c735ad1359) | isaacbmiller |
| 2026-12-17 | [perf(dspy): load public exports on first use (#11115)](https://github.com/stanfordnlp/dspy/commit/4a49488a674eb7a9763a81bc97a263fbc31a59c5) | isaacbmiller |
| 2026-12-17 | [perf(dspy): validate Predict inputs in one pass (#11114)](https://github.com/stanfordnlp/dspy/commit/9402d22d5ea3ad06aa97eea36416ec9e6d8cb5c7) | isaacbmiller |
| 2026-12-17 | [perf(dspy): reuse offline LM routes and native capability hints (#11113)](https://github.com/stanfordnlp/dspy/commit/74a9f63612d98d5445d9653d289c8b289e7eeed0) | isaacbmiller |
| 2026-12-17 | [perf(dspy): build simple sampling requests directly (#11112)](https://github.com/stanfordnlp/dspy/commit/46b328e5adac87bf109e186ee7f06c6a0ba0a6ac) | isaacbmiller |
| 2026-12-17 | [perf(dspy): parse complete scalar XML responses without building a tr…](https://github.com/stanfordnlp/dspy/commit/19d44a6ab6b962dd8df41472a3d872a7945de4c7) | isaacbmiller |
| 2026-12-17 | [perf(dspy): reuse prompt instructions and fallback plan signatures (#…](https://github.com/stanfordnlp/dspy/commit/df55250f654b4990b5596014e72570acafc80baa) | isaacbmiller |
| 2026-12-17 | [ci(dspy): add benchmarks and a check that compares them with the base…](https://github.com/stanfordnlp/dspy/commit/d9b50ab24e57fab566039cdd587e88671c60ac16) | isaacbmiller |
| 2026-12-17 | [docs(dspy): add CHANGELOG.md and wire it into PR and release workflow…](https://github.com/stanfordnlp/dspy/commit/d4429d0ec256260396b8d21b3ff3608a12455a01) | isaacbmiller |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
