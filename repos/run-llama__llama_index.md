# run-llama/llama_index

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/run-llama/llama_index)

> LlamaIndex is the document processing platform for AI

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Document processing + RAG framework |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 53.2k |
| 🍴 **Forks** | 8.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/run-llama/llama_index/issues) |
| 💻 **Languages** | Python 73% · Jupyter Notebook 25% · Makefile 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `application` `data` `fine-tuning` `framework` `llamaindex` `llm` `rag` `vector-database` `multi-agents` |
| 🕒 **Last activity** | 2026-12-08 (yesterday) |
| 📅 **Created** | 2022-11-02 |
| 📦 **Latest release** | [v0.14.26](https://github.com/run-llama/llama_index/releases/tag/v0.14.26) — 2026-11-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 551.2 MB |
| 🌐 **Website** | https://developers.llamaindex.ai |

## 📦 Recent releases

### [v0.14.26](https://github.com/run-llama/llama_index/releases/tag/v0.14.26)
<sub>2026-11-13 · 26d ago</sub>

> **Release Notes**
> **[2026-11-13]**
> **llama-index-agent-agentmesh [0.3.0]**
> - Python security relock: all integration uv.lock files (lock files only, no Python floor changes) ([#24039](https://github.com/run-llama/llama_index/pull/24039))
> - BREAKING: raise requires-python for security fixes across integrations (stacked on #24039) ([#24040](https://github.com/run-llama/llama_index/pull/24040))
> **llama-index-callbacks-argilla [0.6.0]**
> …

### [v0.14.25](https://github.com/run-llama/llama_index/releases/tag/v0.14.25)
<sub>2026-09-21 · 2mo ago</sub>

> **Release Notes**
> **[2026-09-21]**
> **llama-index-agent-agentmesh [0.3.0]**
> - fix: resolve a ton of security alerts ([#22855](https://github.com/run-llama/llama_index/pull/22855))
> **llama-index-agent-azure [0.4.0]**
> - fix: resolve a ton of security alerts ([#22855](https://github.com/run-llama/llama_index/pull/22855))
> …

### [v0.14.24](https://github.com/run-llama/llama_index/releases/tag/v0.14.24)
<sub>2026-08-19 · 3mo ago</sub>

> **Release Notes**
> **[2026-08-19]**
> **llama-index-core [0.14.24]**
> - fix: close HotpotQA evaluator file handles ([#22113](https://github.com/run-llama/llama_index/pull/22113))
> - fix(core): preserve oversized leaf nodes in CodeSplitter ([#22119](https://github.com/run-llama/llama_index/pull/22119))
> - fix: preserve multiblock chat history writes ([#22124](https://github.com/run-llama/llama_index/pull/22124))
> …

### [v0.14.23](https://github.com/run-llama/llama_index/releases/tag/v0.14.23)
<sub>2026-06-24 · 5mo ago</sub>

> **Release Notes**
> **[2026-06-24]**
> **llama-index-callbacks-argilla [0.5.0]**
> - chore(deps): bump the uv group across 32 directories with 3 updates ([#21664](https://github.com/run-llama/llama_index/pull/21664))
> - chore(deps): bump the uv group across 29 directories with 3 updates ([#21665](https://github.com/run-llama/llama_index/pull/21665))
> - chore(deps): bump the uv group across 31 directories with 3 updates ([#21668](https://github.com/run-llama/llama_index/pull/21668))
> …

### [v0.14.22](https://github.com/run-llama/llama_index/releases/tag/v0.14.22)
<sub>2026-05-14 · 7mo ago</sub>

> **Release Notes**
> **[2026-05-14]**
> **llama-index-agent-agentmesh [0.2.0]**
> - mass uv lock --upgrade ([#21638](https://github.com/run-llama/llama_index/pull/21638))
> **llama-index-callbacks-agentops [0.5.0]**
> - chore(deps): bump the pip group across 55 directories with 3 updates ([#21435](https://github.com/run-llama/llama_index/pull/21435))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [chore(deps): drop the Python 3.10 Pillow 12 fork from 50 storage/vect…](https://github.com/run-llama/llama_index/commit/abf5e30743f8c2c46fce69c9a935091e10423fb9) | meyerkev |
| 2026-12-02 | [test(couchbase): import SDK types from public modules (#24657)](https://github.com/run-llama/llama_index/commit/11a1889d9b8ea16edc3e951bbbabbc78612ea2b1) | meyerkev |
| 2026-12-02 | [fix(weaviate): request an HNSW vector index in the default schema (#2…](https://github.com/run-llama/llama_index/commit/7f001324414d12b3baaed82e5e6cfaa729088b7e) | meyerkev |
| 2026-12-02 | [fix(lancedb): quote ids as SQL string literals in delete/get_nodes (#…](https://github.com/run-llama/llama_index/commit/fcdd9772aef73ece12dac9d1e73d76122407d961) | meyerkev |
| 2026-12-02 | [fix(tools-playwright): make test_extract_text robust to live-site dri…](https://github.com/run-llama/llama_index/commit/85c90481999e95530b41622c021ba19d4d099ef7) | meyerkev |
| 2026-12-02 | [test(llms-openai): build APITimeoutError with a request object (#24653)](https://github.com/run-llama/llama_index/commit/3a755667cd4d7dced48caf256ccfbb2cefb7ab45) | meyerkev |
| 2026-12-02 | [fix(llms-friendli): move to the maintained friendli SDK (clears criti…](https://github.com/run-llama/llama_index/commit/16d18e1b5b9961462cf20a9687b7a420ccee19f7) | meyerkev |
| 2026-12-02 | [chore(deps): lock file maintenance (#24672)](https://github.com/run-llama/llama_index/commit/f0b01f0de8775ac7360dba5ad4e60fdfede6c434) | llama-renovate[bot] |
| 2026-12-02 | [chore(deps): lock file maintenance (#24670)](https://github.com/run-llama/llama_index/commit/525e09134e0542ba72aa1f846dda946e28eeb56c) | llama-renovate[bot] |
| 2026-12-02 | [chore: retire llama-index-llms-gaudi and llama-index-embeddings-gaudi…](https://github.com/run-llama/llama_index/commit/83b6df80be5d63e671278bdfdf51a4fb4a9cd937) | meyerkev |

[See all commits ↗](https://github.com/run-llama/llama_index/commits)

## ⬇️ Get it

```bash
git clone https://github.com/run-llama/llama_index.git
```
