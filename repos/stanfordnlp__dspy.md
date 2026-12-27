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
| ⭐ **Stars** | 39.7k |
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [1.0k](https://github.com/stanfordnlp/dspy/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 186.9 MB |
| 🌐 **Website** | https://dspy.ai |

## 📦 Recent releases

### [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1)
<sub>2026-12-18 · 8d ago</sub>

> **DSPy 3.5.1**
> DSPy 3.5.1 removes `orjson` as a direct dependency and raises the managed Deno runtime minimum to 2.9.9 for an upstream V8 security fix. It also repairs an upgrade-time disk-cache miss introduced by the JSON switch and includes interpreter, adapter, and optimizer fixes.
> ```bash
> pip install --upgrade "dspy==3.5.1"
> ```
> **Highlights**
> …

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
<sub>2026-09-25 · 3mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(dspy): refuse values the sub-LM can't read in RLM's llm_query (#1…](https://github.com/stanfordnlp/dspy/commit/d6efe94560c759487afc4c7f746f3cd9ad74e128) | michaelisaac-dev |
| 2026-12-26 | [refactor(dspy): build the generative decision signature once (#11293)](https://github.com/stanfordnlp/dspy/commit/f289e13a2f478d77f690b9f02f2d67f8be7fb008) | isaacbmiller |
| 2026-12-26 | [fix(dspy): prevent recursion errors after repeated signature edits (#…](https://github.com/stanfordnlp/dspy/commit/aa25b07241b89ac8bd30b65aa03633df7b3a6e64) | isaacbmiller |
| 2026-12-26 | [refactor(dspy): build each RLM signature once (#11291)](https://github.com/stanfordnlp/dspy/commit/1f958097eb4f9e42731ec79ab4bb303cca13021a) | isaacbmiller |
| 2026-12-26 | [docs: remove stale TwoStepAdapter scheduled removal (#11290)](https://github.com/stanfordnlp/dspy/commit/6dbed9cb6dc4ea8095f4cabe2c3f9723cd8aea82) | isaacbmiller |
| 2026-12-26 | [fix(dspy): keep images, audio and files made in RLM and Flex code typ…](https://github.com/stanfordnlp/dspy/commit/4e96a9a2e73945ed365c25d26f35085f3d228977) | michaelisaac-dev |
| 2026-12-26 | [refactor(dspy): Build GEPA's proposal signature once in prompt order …](https://github.com/stanfordnlp/dspy/commit/5e43dd8765142a5743df38121175fb4d392a5af2) | isaacbmiller |
| 2026-12-26 | [chore(dspy): update the dspy version in uv.lock at each release (#11286)](https://github.com/stanfordnlp/dspy/commit/e4bbc45b26594ea068fe4aafb0a66ad19d9c4b35) | michaelisaac-dev |
| 2026-12-26 | [fix(dspy): count LM calls made in worker threads in dspy.track_usage …](https://github.com/stanfordnlp/dspy/commit/fd3cfbc8ef9464fbc9216d143c2b4b0e8f5914e2) | michaelisaac-dev |
| 2026-12-26 | [feat(dspy): add an execution_timeout option to dspy.PythonInterpreter…](https://github.com/stanfordnlp/dspy/commit/ecbde6d1ff183597a1e36b36b449bc682b868781) | michaelisaac-dev |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
