# vectorize-io/hindsight

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vectorize-io/hindsight)

> Hindsight: Agent Memory That Learns

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Memory system for AI agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 64.1k |
| 🍴 **Forks** | 7.4k |
| 🐞 **Open issues + PRs** | [171](https://github.com/vectorize-io/hindsight/issues) |
| 💻 **Languages** | Python 68% · TypeScript 17% · MDX 11% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `memory` `agents` `ai-memory` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2025-10-30 |
| 📦 **Latest release** | [v1.3.0](https://github.com/vectorize-io/hindsight/releases/tag/v1.3.0) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 846.0 MB |
| 🌐 **Website** | https://hindsight.vectorize.io/ |

## 📦 Recent releases

### [v1.3.0](https://github.com/vectorize-io/hindsight/releases/tag/v1.3.0)
<sub>2026-11-24 · 4d ago</sub>

> **What's Changed**
> * docs: changelog for v1.2.3 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6714
> * fix(release): slim image no longer overwrites :latest by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6728
> * feat(mcp): per-bank MCP server instructions in the initialize response by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6712
> * docs: replace retired Claude Code plugin text and dead integration link in blog and guides by @chrislatimer in https://github.com/vectorize-io/hindsight/pull/6716
> * fix(knowledge): bound the work of cutting a video, and drop files that fail for good by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6711
> …

### [v1.2.3](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.3)
<sub>2026-11-19 · 9d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.2.2 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6678
> * fix(knowledge): ingest odd, broken and big files without failing, retrying or running out of memory by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6701
> * Fix broken 'What is Hindsight?' demo video in README by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6702
> * Use descriptive filename for the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6706
> * Update the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6708
> …

### [v1.2.2](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.2)
<sub>2026-11-19 · 9d ago</sub>

> **What's Changed**
> * test(llm): fix the two-user-turns tests broken by the tool-call retry by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6492
> * docs: changelog and blog post for v1.2.1 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6486
> * feat(knowledge-banks): multimodal document banks, hidden behind a feature flag by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6478
> * fix(api): answer 422, not 500, when the LLM provider refuses the content by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6501
> * fix(consolidation): stop the misses gemma-4 made on 1.2.1, and the judge errors that hid them by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6505
> …

### [v1.2.1](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.1)
<sub>2026-11-10 · 18d ago</sub>

> **What's Changed**
> * docs drop 0.9 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6284
> * docs: reading progress bar under the navbar by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6285
> * fix(admin): hindsight-admin cloud is listed in --help by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6286
> * fix(api): one id rule for banks, aliases and mental models; bound page max_tokens by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6282
> * fix(coding-agents): survey starts from every host again; keep terminal-manager env and color codes out by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6287
> …

### [v1.2.0](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.0)
<sub>2026-11-03 · 26d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.1.0 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/5935
> * docs(blog): ChatGPT sign-in recording in the v1.1.0 post by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/5939
> * fix(parsers): strip UTF-8 byte-order mark in markitdown text files by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/5949
> * fix(embeddings): don't fail the call when the provider omits prompt_tokens by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/5951
> * fix(reflect): treat a non-list id field on done as empty instead of failing the reflect by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/5952
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-27 | [fix(deps): raise av floor to 18.1.1, PyPI yanked 18.1.0 (double free …](https://github.com/vectorize-io/hindsight/commit/c828c7e41527d0c4916cac0ba2b56334fed4a79d) | nicoloboschi |
| 2026-11-27 | [feat(control-plane): Wrapped shares straight to X and LinkedIn, with …](https://github.com/vectorize-io/hindsight/commit/7c8b7bea2a7031a3fb2c770728bbc94a7e529900) | nicoloboschi |
| 2026-11-27 | [release(coding-agents): v0.9.0](https://github.com/vectorize-io/hindsight/commit/bd3ecdde448909a1b8af02a69c81618991a4c3f3) | nicoloboschi |
| 2026-11-27 | [feat(system-evals): coding-agents evals — a real Claude Code, the plu…](https://github.com/vectorize-io/hindsight/commit/f0015db02ac069802095cd7bf20539680bffb4fb) | nicoloboschi |
| 2026-11-27 | [docs(blog): name hs-decide-1-flash-mm for images, fit the cover to th…](https://github.com/vectorize-io/hindsight/commit/05f42e8fc3bf001a8b8a404ec4aad0e79537a21c) | Neeeser |
| 2026-11-27 | [fix(coding-agents): an initiative page shows the current plan, not th…](https://github.com/vectorize-io/hindsight/commit/c7642598a5d0e5a0ac897464dbd84480ba1bbe85) | nicoloboschi |
| 2026-11-27 | [docs(blog): hs-decide-1-flash goes multimodal, with longer context an…](https://github.com/vectorize-io/hindsight/commit/fb4738c62857d47cd3cac1309680f4a604d6a06c) | Neeeser |
| 2026-11-27 | [fix(rust-client): query-parameter enums with the same title keep thei…](https://github.com/vectorize-io/hindsight/commit/169e92df5f64c45dfb76922f60f7603933a2f431) | nicoloboschi |
| 2026-11-27 | [fix(coding-agents): a capture without a page id updates the same-titl…](https://github.com/vectorize-io/hindsight/commit/18ee7d2c83d74933bef0574faa574c071c924841) | nicoloboschi |
| 2026-11-27 | [fix(coding-agents): list pages without the server's staleness scan (#…](https://github.com/vectorize-io/hindsight/commit/8fcedf86eaad658dcff177899c501a719887619f) | nicoloboschi |

[See all commits ↗](https://github.com/vectorize-io/hindsight/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vectorize-io/hindsight.git
```
