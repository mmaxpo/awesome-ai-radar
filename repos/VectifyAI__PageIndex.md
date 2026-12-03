# VectifyAI/PageIndex

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/VectifyAI/PageIndex)

> 📑 PageIndex: Document Index for Vectorless, Reasoning-based RAG

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Vectorless, reasoning-based RAG over long documents |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 40.9k |
| 🍴 **Forks** | 3.5k |
| 🐞 **Open issues + PRs** | [190](https://github.com/VectifyAI/PageIndex/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `agents` `ai` `ai-agents` `context-engineering` `llm` `rag` `reasoning` `retrieval` `retrieval-augmented-generation` `vector-database` `information-retrieval` |
| 🕒 **Last activity** | 2026-12-01 (yesterday) |
| 📅 **Created** | 2025-04-01 |
| 📦 **Latest release** | [v0.8.3](https://github.com/VectifyAI/PageIndex/releases/tag/v0.8.3) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 32.9 MB |
| 🌐 **Website** | https://pageindex.ai |

## 📦 Recent releases

### [v0.8.3](https://github.com/VectifyAI/PageIndex/releases/tag/v0.8.3) — PageIndex 0.8.3 — Lower Cost, Higher Accuracy than Vector RAG
<sub>2026-11-30 · 2d ago</sub>

> - **Cheaper** than vector RAG: for both index and query.
> - **Faster**: trees are created from layout stats.
> - **Unified** SDK: vectorless RAG. **Local** or **cloud**, for index and chat.
> - Runs on your **Claude subscription**.
> Index, to chat, to agent integration, one client.
> Local mode needs no server, no vector DB, no PageIndex API key.
> …

### [v0.8.2](https://github.com/VectifyAI/PageIndex/releases/tag/v0.8.2) — PageIndex 0.8.2 — Lower Cost, Higher Accuracy than Vector RAG
<sub>2026-11-29 · 3d ago</sub>

> - **Cheaper** than vector RAG: for both index and query.
> - **Faster**: trees are created from layout stats.
> - **Unified** SDK: vectorless RAG. **Local** or **cloud**, for index and chat.
> - Runs on your **Claude subscription**.
> Index, to chat, to agent integration, one client.
> Local mode needs no server, no vector DB, no PageIndex API key.
> …

### [v0.8.1](https://github.com/VectifyAI/PageIndex/releases/tag/v0.8.1) — PageIndex 0.8.1 — Lower Cost, Higher Accuracy than Vector RAG
<sub>2026-11-28 · 4d ago</sub>

> - **Cheaper** than vector RAG: for both index and query.
> - **Faster**: trees are created from layout stats.
> - **Unified** SDK: vectorless RAG. **Local** or **cloud**, for index and chat.
> - Runs on your **Claude subscription**.
> Index, to chat, to agent integration, one client.
> Local mode needs no server, no vector DB, no PageIndex API key.
> …

### [v0.8.0](https://github.com/VectifyAI/PageIndex/releases/tag/v0.8.0)
<sub>2026-11-28 · 4d ago</sub>

> **What's Changed**
> * docs(extract): PageExtractClient.extract() names the tiers it takes, max ($0.10 a page) included by @rejojer in https://github.com/VectifyAI/PageIndex/pull/698
> * feat(client): outline(doc_id, structure) returns a cloud document's flat or hierarchical outline, building it when missing by @BukeLy in https://github.com/VectifyAI/PageIndex/pull/702
> * revert(client): outline(doc_id, structure) leaves main until its open questions are settled (#702) by @rejojer in https://github.com/VectifyAI/PageIndex/pull/705
> * build: pyproject.toml carries the released version, and publish checks the tag matches it instead of writing it in by @rejojer in https://github.com/VectifyAI/PageIndex/pull/706
> * feat: PageClassifyClient.classify() names the type of a PDF, or of each of its pages, among the classes given; a PDF given by its path is kept in the "Page Classify" collection by @rejojer in https://github.com/VectifyAI/PageIndex/pull/704
> …

### [v0.7.5](https://github.com/VectifyAI/PageIndex/releases/tag/v0.7.5) — PageIndex 0.7.5 — Lower Cost, Higher Accuracy than Vector RAG
<sub>2026-11-24 · 8d ago</sub>

> - **Cheaper** than vector RAG: for both index and query.
> - **Faster**: trees are created from layout stats.
> - **Unified** SDK: vectorless RAG. **Local** or **cloud**, for index and chat.
> - Runs on your **Claude subscription**.
> Index, to chat, to agent integration, one client.
> Local mode needs no server, no vector DB, no PageIndex API key.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(cloud): a file upload waits at most 600 s for its answer once sen…](https://github.com/VectifyAI/PageIndex/commit/01e1ef370cc7441ae6a4ee7fdc22b672a0005dd6) | rejojer |
| 2026-11-30 | [build: version 0.8.3, with PageSplitClient (#729)](https://github.com/VectifyAI/PageIndex/commit/40aaee0190d759b67a4d59e5456b5cff41716d0c) | rejojer |
| 2026-11-30 | [feat: PageSplitClient.split() cuts a PDF that bundles several documen…](https://github.com/VectifyAI/PageIndex/commit/41869f46caffb0463a344e81620076d5315d23ea) | rejojer |
| 2026-11-29 | [build: version 0.8.2, with classify(document, types) and its 'type' i…](https://github.com/VectifyAI/PageIndex/commit/909e8e4560abe211e45a59aa9f1c1c0517c36cd6) | rejojer |
| 2026-11-29 | [feat(classify)!: classify() takes the types to choose among as `types…](https://github.com/VectifyAI/PageIndex/commit/46bc7fb83e7ccf51e8acc7fb500edfc6b17bc7e5) | rejojer |
| 2026-11-28 | [build: version 0.8.1, with build_outline(), get_outline() and outline…](https://github.com/VectifyAI/PageIndex/commit/0f0d5f77932e01f3704e696225ac6dbe5c338ac0) | rejojer |
| 2026-11-28 | [feat(client): build_outline(doc_id, outline_structure) builds a cloud…](https://github.com/VectifyAI/PageIndex/commit/75c7fa26432e6b1eba176936d1cdd7d3dc9048c1) | rejojer |
| 2026-11-28 | [build: version 0.8.0, with PageClassifyClient (#707)](https://github.com/VectifyAI/PageIndex/commit/ec2efffea52f04a3a4121ddf72912d355cb65e2e) | rejojer |
| 2026-11-28 | [feat: PageClassifyClient names the class of a PDF, or of each of its …](https://github.com/VectifyAI/PageIndex/commit/35c98acdaedf7cebe763b6e010c4b84df4f9be67) | rejojer |
| 2026-11-27 | [build: pyproject.toml carries the released version, and publish check…](https://github.com/VectifyAI/PageIndex/commit/aef597ae03ba958906e0de05eb80a735c8112d93) | rejojer |

[See all commits ↗](https://github.com/VectifyAI/PageIndex/commits)

## ⬇️ Get it

```bash
git clone https://github.com/VectifyAI/PageIndex.git
```
