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
| ⭐ **Stars** | 65.3k |
| 🍴 **Forks** | 7.5k |
| 🐞 **Open issues + PRs** | [212](https://github.com/hindsightai/hindsight/issues) |
| 💻 **Languages** | Python 70% · TypeScript 17% · MDX 9% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `memory` `agents` `ai-memory` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-10-30 |
| 📦 **Latest release** | [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 852.1 MB |
| 🌐 **Website** | https://hindsight.ai/oss |

## 📦 Recent releases

### [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1)
<sub>2026-12-02 · 5d ago</sub>

> **What's Changed**
> * feat(obsidian): skip notes by frontmatter tag; pick a retain strategy per vault or note by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6867
> * fix(release): only bump the top-level version in an integration's package.json by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6868
> * feat(hermes): split recall_max_tokens across recall banks by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6870
> * Blog: Introducing Knowledge Banks (24 Nov launch) by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6677
> * fix(docs): Knowledge Banks post links the released 1.3 docs, not /next by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6872
> …

### [v1.3.0](https://github.com/hindsightai/hindsight/releases/tag/v1.3.0)
<sub>2026-11-24 · 13d ago</sub>

> **What's Changed**
> * docs: changelog for v1.2.3 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6714
> * fix(release): slim image no longer overwrites :latest by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6728
> * feat(mcp): per-bank MCP server instructions in the initialize response by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6712
> * docs: replace retired Claude Code plugin text and dead integration link in blog and guides by @chrislatimer in https://github.com/vectorize-io/hindsight/pull/6716
> * fix(knowledge): bound the work of cutting a video, and drop files that fail for good by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6711
> …

### [v1.2.3](https://github.com/hindsightai/hindsight/releases/tag/v1.2.3)
<sub>2026-11-19 · 17d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.2.2 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6678
> * fix(knowledge): ingest odd, broken and big files without failing, retrying or running out of memory by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6701
> * Fix broken 'What is Hindsight?' demo video in README by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6702
> * Use descriptive filename for the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6706
> * Update the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6708
> …

### [v1.2.2](https://github.com/hindsightai/hindsight/releases/tag/v1.2.2)
<sub>2026-11-19 · 18d ago</sub>

> **What's Changed**
> * test(llm): fix the two-user-turns tests broken by the tool-call retry by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6492
> * docs: changelog and blog post for v1.2.1 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6486
> * feat(knowledge-banks): multimodal document banks, hidden behind a feature flag by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6478
> * fix(api): answer 422, not 500, when the LLM provider refuses the content by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6501
> * fix(consolidation): stop the misses gemma-4 made on 1.2.1, and the judge errors that hid them by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6505
> …

### [v1.2.1](https://github.com/hindsightai/hindsight/releases/tag/v1.2.1)
<sub>2026-11-10 · 27d ago</sub>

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
| 2026-12-07 | [perf(transfer): write a store-owned restore one document batch at a t…](https://github.com/hindsightai/hindsight/commit/9f3ab14b8b00155e848682b25dd7a0893cac8c6d) | cdbartholomew |
| 2026-12-07 | [docs(blog): the bitter lesson of the bitter lesson for agent memory (…](https://github.com/hindsightai/hindsight/commit/5e10fda1f3597c702c16104547032bfa14f97ec1) | nicoloboschi |
| 2026-12-06 | [chore(deps): move coding-agents off glob 10 via scoped rimraf overrid…](https://github.com/hindsightai/hindsight/commit/75a7b99b197596afaad617a876341f6ea1114f5c) | cdbartholomew |
| 2026-12-06 | [chore(deps): bump filelock to 4.3.3 in smolagents integration lockfil…](https://github.com/hindsightai/hindsight/commit/705c463220d5f28acf9d8626ec9e809c726e8722) | cdbartholomew |
| 2026-12-06 | [chore(deps): bump filelock to 4.3.3 in litellm integration lockfile (…](https://github.com/hindsightai/hindsight/commit/96efee2e96e7a0e624eef8d97c6021a99e71e7e0) | cdbartholomew |
| 2026-12-06 | [chore(deps): bump filelock to 4.3.3 in crewai integration lockfile (#…](https://github.com/hindsightai/hindsight/commit/46349977fc65ef56702f2b4201bce328bb054b2b) | cdbartholomew |
| 2026-12-06 | [chore(deps): bump dompurify to 3.5.1 in root lockfile (#7281)](https://github.com/hindsightai/hindsight/commit/161033fb9c3e33c636a97b56ad38250ea0acb169) | cdbartholomew |
| 2026-12-04 | [docs(blog): How Hindsight understands dates in 16 languages: meet hs-…](https://github.com/hindsightai/hindsight/commit/42f863cd55fad35c5cc4dbeeaad2cdf2197a3a24) | nicoloboschi |
| 2026-12-04 | [fix(reflect): leave recall out of the prompt when the call does not o…](https://github.com/hindsightai/hindsight/commit/4b8dfb644c7ec568645fa58878c8b78424276189) | Neeeser |
| 2026-12-03 | [fix(retain): an append keeps the stored chunks and re-cuts only the l…](https://github.com/hindsightai/hindsight/commit/d8d03e044ce172437dfa99079791947adc7781b4) | nicoloboschi |

[See all commits ↗](https://github.com/hindsightai/hindsight/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hindsightai/hindsight.git
```
