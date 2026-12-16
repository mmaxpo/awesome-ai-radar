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
| ⭐ **Stars** | 39.5k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [939](https://github.com/stanfordnlp/dspy/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-15 (yesterday) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.0](https://github.com/stanfordnlp/dspy/releases/tag/3.5.0) — 2026-11-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 185.6 MB |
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
| 2026-12-15 | [chore(dspy): replace orjson with the standard library json module (#1…](https://github.com/stanfordnlp/dspy/commit/f1b0fb5ce239916654423297555ea364bb83818e) | isaacbmiller |
| 2026-12-13 | [chore(dspy): refresh metadata provenance to LiteLLM 1.113.4 (#11102)](https://github.com/stanfordnlp/dspy/commit/94117776db07e17c503d94311f396626e08aec73) | isaacbmiller |
| 2026-12-12 | [chore(dspy): refresh model metadata to LiteLLM 1.113.3 (#11096)](https://github.com/stanfordnlp/dspy/commit/c0595cfe8fe1e0f7ee8ea6730f6a2735b36e914a) | isaacbmiller |
| 2026-12-12 | [Warn before retiring Optuna few-shot bootstrap in 4.0 (#11095)](https://github.com/stanfordnlp/dspy/commit/3e030d7e2f8d385a94226b0b34db4ffbf2e1cef6) | isaacbmiller |
| 2026-12-12 | [feat(dspy): add process-wide callback registry and embedding callback…](https://github.com/stanfordnlp/dspy/commit/e9418719c916dd007a50ed64ab2e0dfcabb22f72) | isaacbmiller |
| 2026-12-12 | [Allow keyword dictionaries in Module.batch (#11084)](https://github.com/stanfordnlp/dspy/commit/ca7eeee912a110a60a0589b0e744fbd54fe1707b) | isaacbmiller |
| 2026-12-11 | [chore(dspy): refresh metadata provenance to LiteLLM 1.113.2 (#11082)](https://github.com/stanfordnlp/dspy/commit/ff53f57187d2e1269419685147010b6a42329a6f) | isaacbmiller |
| 2026-12-11 | [fix(optuna): default compile demo limit from constructor (#11080)](https://github.com/stanfordnlp/dspy/commit/a07a98fdbf7716196ee6bb23da0e17e42fbe3f68) | isaacbmiller |
| 2026-12-11 | [fix(cache): treat incompatible array entries as misses (#11079)](https://github.com/stanfordnlp/dspy/commit/7f766735289a72b1607d8e72dd8173f40c084a48) | isaacbmiller |
| 2026-12-11 | [fix(docs): skip Vercel dependency install for prebuilt site (#11077)](https://github.com/stanfordnlp/dspy/commit/b77c1335c924a3a736c410962dfc3c1019d3192c) | isaacbmiller |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
