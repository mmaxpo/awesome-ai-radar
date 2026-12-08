# hindsightai/hindsight

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/hindsightai/hindsight)

> Hindsight: Agent Memory That Learns

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Memory system for AI agents |
| **Added** | 2026-11-14 |

↪️ **Moved** — was `vectorize-io/hindsight` · 🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 66.8k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [208](https://github.com/hindsightai/hindsight/issues) |
| 💻 **Languages** | Python 70% · TypeScript 17% · MDX 9% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `memory` `agents` `ai-memory` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-10-30 |
| 📦 **Latest release** | [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 855.4 MB |
| 🌐 **Website** | https://hindsight.ai/oss |

## 📦 Recent releases

### [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1)
<sub>2026-12-02 · 6d ago</sub>

> **What's Changed**
> * feat(obsidian): skip notes by frontmatter tag; pick a retain strategy per vault or note by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6867
> * fix(release): only bump the top-level version in an integration's package.json by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6868
> * feat(hermes): split recall_max_tokens across recall banks by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6870
> * Blog: Introducing Knowledge Banks (24 Nov launch) by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6677
> * fix(docs): Knowledge Banks post links the released 1.3 docs, not /next by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6872
> …

### [v1.3.0](https://github.com/hindsightai/hindsight/releases/tag/v1.3.0)
<sub>2026-11-24 · 14d ago</sub>

> **What's Changed**
> * docs: changelog for v1.2.3 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6714
> * fix(release): slim image no longer overwrites :latest by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6728
> * feat(mcp): per-bank MCP server instructions in the initialize response by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6712
> * docs: replace retired Claude Code plugin text and dead integration link in blog and guides by @chrislatimer in https://github.com/vectorize-io/hindsight/pull/6716
> * fix(knowledge): bound the work of cutting a video, and drop files that fail for good by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6711
> …

### [v1.2.3](https://github.com/hindsightai/hindsight/releases/tag/v1.2.3)
<sub>2026-11-19 · 18d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.2.2 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6678
> * fix(knowledge): ingest odd, broken and big files without failing, retrying or running out of memory by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6701
> * Fix broken 'What is Hindsight?' demo video in README by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6702
> * Use descriptive filename for the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6706
> * Update the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6708
> …

### [v1.2.2](https://github.com/hindsightai/hindsight/releases/tag/v1.2.2)
<sub>2026-11-19 · 19d ago</sub>

> **What's Changed**
> * test(llm): fix the two-user-turns tests broken by the tool-call retry by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6492
> * docs: changelog and blog post for v1.2.1 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6486
> * feat(knowledge-banks): multimodal document banks, hidden behind a feature flag by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6478
> * fix(api): answer 422, not 500, when the LLM provider refuses the content by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6501
> * fix(consolidation): stop the misses gemma-4 made on 1.2.1, and the judge errors that hid them by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6505
> …

### [v1.2.1](https://github.com/hindsightai/hindsight/releases/tag/v1.2.1)
<sub>2026-11-10 · 28d ago</sub>

> **What's Changed**
> * docs drop 0.9 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6284
> * docs: reading progress bar under the navbar by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6285
> * fix(admin): hindsight-admin cloud is listed in --help by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6286
> * fix(api): one id rule for banks, aliases and mental models; bound page max_tokens by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6282
> * fix(coding-agents): survey starts from every host again; keep terminal-manager env and color codes out by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6287
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(mcp): send each recall context once instead of on every fact (#7336)](https://github.com/hindsightai/hindsight/commit/fd1d0a5c60f5afd766af01761e99d3247589e827) | nicoloboschi |
| 2026-12-08 | [fix(recall): a query with no words finds nothing instead of failing (…](https://github.com/hindsightai/hindsight/commit/e82ed1eeca0d157325850887b687a1534ce09ffa) | nicoloboschi |
| 2026-12-08 | [fix(banks): apply the default bank template whatever write creates th…](https://github.com/hindsightai/hindsight/commit/f0c89ac28469f91f8a86625f8fc0ba2e3f465de2) | nicoloboschi |
| 2026-12-08 | [docs(blog): Qwen4 35B A3B in Hindsight (#7300)](https://github.com/hindsightai/hindsight/commit/1167e5d453710b2321719737e6e8ec466684e08a) | Neeeser |
| 2026-12-08 | [fix(reflect): a search that matched only already-shown items no longe…](https://github.com/hindsightai/hindsight/commit/aa615783d4473a37bac24888396456190fff9057) | Neeeser |
| 2026-12-08 | [fix(llm): send images to Ollama's native API in its own shape (#6353)…](https://github.com/hindsightai/hindsight/commit/f8d9915d1ecc9cc9430a7bdce696a7815eea067a) | nicoloboschi |
| 2026-12-08 | [fix(reflect): stop the closing prompt contradicting the call it is in…](https://github.com/hindsightai/hindsight/commit/2a8c23f06e3b86947bfc032558ed7245a7b1e047) | nicoloboschi |
| 2026-12-08 | [feat(mcp): search_mental_models tool (#7323)](https://github.com/hindsightai/hindsight/commit/9d94be4801c55c91f26315060b48f12e6e8f5cb4) | nicoloboschi |
| 2026-12-08 | [fix(reflect): cap done's cited-id maxItems at 256 for grammar-compili…](https://github.com/hindsightai/hindsight/commit/cedce9774805d473ba4a49f39acfd5a62565165f) | nicoloboschi |
| 2026-12-08 | [fix(knowledge): repair-knowledge-bank moves stored passages onto the …](https://github.com/hindsightai/hindsight/commit/d9e87067e5032112c26fb26eb4cf2bedbfae483d) | nicoloboschi |

[See all commits ↗](https://github.com/hindsightai/hindsight/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hindsightai/hindsight.git
```
