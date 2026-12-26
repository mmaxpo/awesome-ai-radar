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
| 🕒 **Last activity** | 2026-12-25 (yesterday) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 186.9 MB |
| 🌐 **Website** | https://dspy.ai |

## 📦 Recent releases

### [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1)
<sub>2026-12-18 · 7d ago</sub>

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
| 2026-12-25 | [refactor(dspy): Skip unused MIPROv2 trial bookkeeping (#11274)](https://github.com/stanfordnlp/dspy/commit/79269142cddf9759a44318f68a89c0717daddf3e) | isaacbmiller |
| 2026-12-25 | [fix(dspy): Avoid deprecated prefix arguments in MultiChainComparison …](https://github.com/stanfordnlp/dspy/commit/b0ef40ea3b2d587935b02e2205d2f596f02c41eb) | isaacbmiller |
| 2026-12-25 | [fix(dspy): Decode custom LM engines once after class dispatch (#11272)](https://github.com/stanfordnlp/dspy/commit/1995a15af23ee5b5babb71d964375bf9da91b866) | isaacbmiller |
| 2026-12-25 | [fix(dspy): call wrapped async tools through acall in Flex sandboxes (…](https://github.com/stanfordnlp/dspy/commit/30a9023ee48ada75ba22f9f4c72ad6534a1c48dc) | isaacbmiller |
| 2026-12-25 | [fix(dspy): preserve Flex LM-call budget after rejected reservations (…](https://github.com/stanfordnlp/dspy/commit/af872e9d761f7bc0ebdcbd1db8dbe2d03787df2c) | isaacbmiller |
| 2026-12-25 | [refactor(dspy): share adapter contract tests and exercise native Chat…](https://github.com/stanfordnlp/dspy/commit/0efa7caff8f4150ef170ff7b97637cfabfbfed4b) | isaacbmiller |
| 2026-12-25 | [refactor(dspy): build sandbox signatures once on the host (#11263)](https://github.com/stanfordnlp/dspy/commit/6e481e5bda23b9b2cfab830a18534b9aa75590ab) | isaacbmiller |
| 2026-12-25 | [fix(dspy): Match chat compatibility overrides against the routed mode…](https://github.com/stanfordnlp/dspy/commit/1b61c8b6312b20ac0a5761ba00564a02be53b776) | isaacbmiller |
| 2026-12-25 | [refactor(dspy): let adapters define streaming field boundaries (#11261)](https://github.com/stanfordnlp/dspy/commit/4d574bff3d84cabe23dfb2abc10adac9f371e018) | isaacbmiller |
| 2026-12-25 | [fix(dspy): share JSON export for nested examples in Predict and Evalu…](https://github.com/stanfordnlp/dspy/commit/2197a19345bce2f46a6c855321912f61821b6d04) | isaacbmiller |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
