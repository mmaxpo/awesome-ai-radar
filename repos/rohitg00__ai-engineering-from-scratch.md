# rohitg00/ai-engineering-from-scratch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/rohitg00/ai-engineering-from-scratch)

> Learn AI Engineering! Learn it. Build it. Ship it for others.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📚 Awesome lists & learning |
| **Project** | — |
| **Why it's worth a look** | AI engineering course from scratch |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 82.0k |
| 🍴 **Forks** | 14.8k |
| 🐞 **Open issues + PRs** | [73](https://github.com/rohitg00/ai-engineering-from-scratch/issues) |
| 💻 **Languages** | Python 37% · JavaScript 29% · TypeScript 16% · HTML 9% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `ai-engineering` `computer-vision` `course` `deep-learning` `from-scratch` `generative-ai` `llm` `machine-learning` `mcp` `python` `reinforcement-learning` `rust` `transformers` `tutorial` `typescript` `rea` `dsh` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2026.12.1](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.12.1) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 200.5 MB |
| 🌐 **Website** | https://aiengineeringfromscratch.com |

## 📦 Recent releases

### [v2026.12.1](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.12.1) — Edition 2026.12.1: SGLang 1.0, Trace Replay and Agent-Ready Pages
<sub>2026-12-06 · today</sub>

> The SGLang manual moves to SGLang 1.0 with fresh measurements on two L4 GPUs. You can now load your own agent traces and benchmark records into the 3D machine pages. The site answers agents better: Markdown, JSON errors and clearer 404s. Quiz answers no longer give themselves away by length.
> [Start learning](https://aiengineeringfromscratch.com) · [SGLang 101](https://aiengineeringfromscratch.com/manual-sglang-101) · [Learning paths](https://aiengineeringfromscratch.com/learning-paths)
> **SGLang 101 on SGLang 1.0**
> - **Commands that work on 1.0.** Every command, flag, default, environment variable and API shape follows the v1.0.0 source and release notes. Removed flags are replaced with what 1.0 asks for: `--attn-dp-size` instead of `--enable-dp-attention`, and the split CUDA graph flags instead of `--disable-cuda-graph`. Admin routes now need `--admin-api-key`.
> - **The new router.** Section 6.4 covers `sgl-router` 0.1.0: `--model-id`, the routing policies, and `cache_aware` routing with `--kv-events-config`. Section 6.3 gives the 1.0 prefill/decode launch.
> - **Measured again on 1.0.** The L4 numbers come from new runs on two L4 GPUs. Where the GPU clocks match, 1.0 equals 0.5.22 within about 4%, and the memory pools are identical. Some results changed a lot:
> …

### [v2026.11.6](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.11.6) — Edition 2026.11.6: Run Lessons in Your Browser
<sub>2026-11-30 · 7d ago</sub>

> Run lesson code in your browser, and start from where you are. This edition adds a Playground to every lesson, with real Python in the page and nothing to install, and turns the learning paths page into three starting points: new to AI, a developer who wants to build, and someone who already works in AI.
> [Start learning](https://aiengineeringfromscratch.com) · [Learning paths](https://aiengineeringfromscratch.com/learning-paths) · [Catalog](https://aiengineeringfromscratch.com/catalog)
> **Playground in every lesson**
> - **Real Python in the page.** The Playground runs Python 3 with NumPy and matplotlib through Pyodide, in a worker, so the page stays responsive. 452 of the 538 lessons with code run their own program in the browser. The first run downloads Python once; after that it starts from the browser cache.
> - **On every lesson.** A Playground button sits in the "Act on this lesson" row. Lessons whose code needs your own computer open on `scratch.py`, show their files read-only, say why, and give the command to run them. A How to run tab sits beside Output.
> - **Run on code blocks.** Each Python block in the lesson text has a Run button that runs it together with the blocks above it, as the lesson's steps build on each other. Your own `scratch.py` draft is kept, with a Restore my code button.
> …

### [v2026.11.5](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.11.5) — Edition 2026.11.5: The AI Engineering Landscape
<sub>2026-11-25 · 12d ago</sub>

> Find the tool for each job in an AI system, and see where it fits. This edition adds the AI Engineering Landscape, a map of 1,035 tools in 56 categories, open source and closed source, where every tool is one JSON file that anyone can add by pull request.
> [Start learning](https://aiengineeringfromscratch.com) · [Landscape](https://aiengineeringfromscratch.com/landscape) · [Add your tool](https://aiengineeringfromscratch.com/landscape#add)
> **AI Engineering Landscape**
> A map of the tools AI engineers build with, grouped by the job each one does. 429 of the 1,035 tools are open source.
> | Group | Categories | Tools |
> |---|---|---|
> …

### [v2026.11.4](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.11.4) — Edition 2026.11.4: LangChain 101 and a One-Click Lesson Start
<sub>2026-11-18 · 19d ago</sub>

> Build, run, persist, and debug agents with LangChain, and know what each choice costs. This edition adds LangChain 101, a manual where every claim rests on a recorded run, and a home page that gets you into a lesson in one click.
> [Start learning](https://aiengineeringfromscratch.com) · [LangChain 101](https://aiengineeringfromscratch.com/manual-langchain-101.html) · [All manuals](https://aiengineeringfromscratch.com/manuals.html)
> **LangChain 101**
> A manual for LangChain 1.5, LangGraph 1.2, Deep Agents 0.7 and LangSmith, pinned to langchain 1.5.0. It starts with whether you need LangChain at all, goes inside the LangGraph runtime, and ends with a production service that survives crashes and retries.
> | | |
> |---|---|
> …

### [v2026.11.3](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.11.3) — Edition 2026.11.3: Agent Substrate 101 and Clean Lesson URLs
<sub>2026-11-13 · 24d ago</sub>

> Run stateful agents on Kubernetes with numbers you can check. This edition adds Agent Substrate 101, a manual built from 24 recorded experiments, and moves every course lesson to a short, readable URL.
> [Start learning](https://aiengineeringfromscratch.com) · [Agent Substrate 101](https://aiengineeringfromscratch.com/manual-agent-substrate-101.html) · [All manuals](https://aiengineeringfromscratch.com/manuals.html)
> **Agent Substrate 101**
> A manual for Agent Substrate v1.0.0, with kagent 1.0, agentgateway v1.7.0 and Agent Executor. It goes from the first actor to a cluster that you can size, connect, upgrade, and debug.
> | | |
> |---|---|
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [chore(site): rebuild data.js](https://github.com/rohitg00/ai-engineering-from-scratch/commit/ff9028823544dc11dfd16162f65d2052acadcbf9) | github-actions[bot] |
| 2026-12-07 | [feat(site): ARD manifest, MCP icons and WebMCP tools (#862)](https://github.com/rohitg00/ai-engineering-from-scratch/commit/262fa543615c62a486540db044a7cd88724179e5) | rohitg00 |
| 2026-12-06 | [chore(site): rebuild data.js](https://github.com/rohitg00/ai-engineering-from-scratch/commit/31b15de75b93b3f679e68a6c970d9b6f01ea5f86) | github-actions[bot] |
| 2026-12-06 | [feat(site): import real traces into the isometric machines (#859)](https://github.com/rohitg00/ai-engineering-from-scratch/commit/3c179403cf2dd67887047015f828f195d20db387) | rohitg00 |
| 2026-12-06 | [fix(sglang-101): state how the 1.0 release call checks for idle (#860)](https://github.com/rohitg00/ai-engineering-from-scratch/commit/fa810a39631f65fb35e77ac3deebd1e7db3b5265) | rohitg00 |
| 2026-12-06 | [chore(site): rebuild data.js](https://github.com/rohitg00/ai-engineering-from-scratch/commit/6e1eae6ff31214d1a21cd15275e03eb2112c8ddc) | github-actions[bot] |
| 2026-12-06 | [docs(sglang-101): move the SGLang manual to 1.0 (#854)](https://github.com/rohitg00/ai-engineering-from-scratch/commit/c4812526e4e888dd0f05552fbf4e7cc3f1632dc6) | rohitg00 |
| 2026-12-06 | [chore(site): rebuild data.js](https://github.com/rohitg00/ai-engineering-from-scratch/commit/b523e421b00f631d56f28ddf1cb7e5bf32b3538a) | github-actions[bot] |
| 2026-12-06 | [feat(site): agent-ready 404s, JSON errors, and live rate limits (#857)](https://github.com/rohitg00/ai-engineering-from-scratch/commit/bb860bff4a353eaaebe857113e3139bd70638606) | rohitg00 |
| 2026-12-05 | [chore(site): rebuild data.js](https://github.com/rohitg00/ai-engineering-from-scratch/commit/765c686696f161b328a846a91bceab24e84211d6) | github-actions[bot] |

[See all commits ↗](https://github.com/rohitg00/ai-engineering-from-scratch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/rohitg00/ai-engineering-from-scratch.git
```
