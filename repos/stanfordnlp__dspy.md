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
| 🐞 **Open issues + PRs** | [917](https://github.com/stanfordnlp/dspy/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (yesterday) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.0](https://github.com/stanfordnlp/dspy/releases/tag/3.5.0) — 2026-11-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 184.5 MB |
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
<sub>2026-10-12 · 1mo ago</sub>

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
<sub>2026-09-11 · 2mo ago</sub>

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
| 2026-12-09 | [chore(dspy): refresh model metadata to LiteLLM 1.113.0 (#11049)](https://github.com/stanfordnlp/dspy/commit/4b5fe7c313e503739e4375b325ffbf0d2d55ea67) | isaacbmiller |
| 2026-12-08 | [fix(dspy): keep sandbox alive when exception args are not JSON-serial…](https://github.com/stanfordnlp/dspy/commit/57e3de32f2b2dd935cd17de46c7a0a721c681368) | isaacbmiller |
| 2026-12-08 | [chore(dspy): refresh metadata provenance to LiteLLM 1.112.3 (#11045)](https://github.com/stanfordnlp/dspy/commit/88f110743225e571b00b2be6d36ea3960af04c42) | isaacbmiller |
| 2026-12-06 | [chore(dspy): refresh metadata provenance to LiteLLM 1.112.2 (#11035)](https://github.com/stanfordnlp/dspy/commit/a2adec574ed812c7b4308ce21383c4f1557f1897) | isaacbmiller |
| 2026-12-03 | [chore(dspy): refresh metadata provenance to LiteLLM 1.112.1 (#11017)](https://github.com/stanfordnlp/dspy/commit/e014d6766b38919b7c1c8717d8d6e7dd0b2c0840) | isaacbmiller |
| 2026-12-02 | [docs(dspy): ask for AI contribution disclosures in issue and PR templ…](https://github.com/stanfordnlp/dspy/commit/58a83e3a2d74e7083b42ea2fcd304b5a4014dc01) | isaacbmiller |
| 2026-12-02 | [Refresh model metadata from LiteLLM 1.112.0 (#11011)](https://github.com/stanfordnlp/dspy/commit/ec1ec7923ffd621183582d53b88debb039829744) | isaacbmiller |
| 2026-12-01 | [fix(evaluate): expose timeout/straggler_limit and harden straggler re…](https://github.com/stanfordnlp/dspy/commit/8faf1c2934138f37a8ffc041b78213e3e7b3655d) | santino18727-debug |
| 2026-11-29 | [Refresh model metadata provenance to LiteLLM 1.111.1 (#10983)](https://github.com/stanfordnlp/dspy/commit/bba944560b58d71684ee8a7e953ef4478c55c869) | isaacbmiller |
| 2026-11-25 | [Refresh model metadata from LiteLLM 1.111.0 (#10962)](https://github.com/stanfordnlp/dspy/commit/644e1a93d52805fe19b796750e63e6590e2ae905) | isaacbmiller |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
