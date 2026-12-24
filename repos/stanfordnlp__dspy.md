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
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [978](https://github.com/stanfordnlp/dspy/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-01-09 |
| 📦 **Latest release** | [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 186.3 MB |
| 🌐 **Website** | https://dspy.ai |

## 📦 Recent releases

### [3.5.1](https://github.com/stanfordnlp/dspy/releases/tag/3.5.1)
<sub>2026-12-18 · 5d ago</sub>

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
| 2026-12-23 | [feat(dspy): add a timeout option to dspy.GEPA (#11197)](https://github.com/stanfordnlp/dspy/commit/31b00ee54dd5037782593679c0dbd26ac8fe1d79) | michaelisaac-dev |
| 2026-12-23 | [perf(dspy): reuse adapter templates and streamline tool validation (#…](https://github.com/stanfordnlp/dspy/commit/8dd43e89d18635949493b1fe3adb2c9f0e7137e2) | isaacbmiller |
| 2026-12-23 | [perf(dspy): track evaluation progress incrementally and bound pending…](https://github.com/stanfordnlp/dspy/commit/ff496bfbc2a91f52ce2a51ddb479c2358d5bb5d0) | isaacbmiller |
| 2026-12-23 | [fix(adapters): avoid competing response formats with tool calls (#11190)](https://github.com/stanfordnlp/dspy/commit/60e07fa96321c012aa50e5a128cf243d3cd64884) | isaacbmiller |
| 2026-12-23 | [Refresh model metadata from LiteLLM 1.115.0 (#11188)](https://github.com/stanfordnlp/dspy/commit/ccdafe186e9aa958eeb2207636c6992515276200) | isaacbmiller |
| 2026-12-22 | [fix(adapters): read ChatAdapter headers written without a space or af…](https://github.com/stanfordnlp/dspy/commit/2c90703aae625a5513fa5b9ca78b4c6fe75c7d58) | isaacbmiller |
| 2026-12-21 | [ci: propose LiteLLM metadata refreshes from isolated jobs (#11153)](https://github.com/stanfordnlp/dspy/commit/58e19f92fea581b5d8c4d10f105a3366cf1c090f) | isaacbmiller |
| 2026-12-19 | [Refresh metadata provenance to LiteLLM 1.114.2 (#11147)](https://github.com/stanfordnlp/dspy/commit/7137cc4306e2414fcb9def5d9979810c9a6f9c9c) | isaacbmiller |
| 2026-12-18 | [Update versions for 3.5.1 (#11144)](https://github.com/stanfordnlp/dspy/commit/d5da103452364e34a68d0a87a6fc2caa86355901) | github-actions[bot] |
| 2026-12-18 | [docs(dspy): record 3.5.1 on main (#11143)](https://github.com/stanfordnlp/dspy/commit/b4d496955518e70cedb022b67d7d509ad47f949f) | isaacbmiller |

[See all commits ↗](https://github.com/stanfordnlp/dspy/commits)

## ⬇️ Get it

```bash
git clone https://github.com/stanfordnlp/dspy.git
```
