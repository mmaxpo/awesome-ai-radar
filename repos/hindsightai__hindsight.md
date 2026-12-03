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
| ⭐ **Stars** | 64.6k |
| 🍴 **Forks** | 7.4k |
| 🐞 **Open issues + PRs** | [149](https://github.com/hindsightai/hindsight/issues) |
| 💻 **Languages** | Python 70% · TypeScript 17% · MDX 9% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `memory` `agents` `ai-memory` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2025-10-30 |
| 📦 **Latest release** | [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 851.8 MB |
| 🌐 **Website** | https://hindsight.ai/oss |

## 📦 Recent releases

### [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1)
<sub>2026-12-02 · today</sub>

> **What's Changed**
> * feat(obsidian): skip notes by frontmatter tag; pick a retain strategy per vault or note by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6867
> * fix(release): only bump the top-level version in an integration's package.json by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6868
> * feat(hermes): split recall_max_tokens across recall banks by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6870
> * Blog: Introducing Knowledge Banks (24 Nov launch) by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6677
> * fix(docs): Knowledge Banks post links the released 1.3 docs, not /next by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6872
> …

### [v1.3.0](https://github.com/hindsightai/hindsight/releases/tag/v1.3.0)
<sub>2026-11-24 · 8d ago</sub>

> **What's Changed**
> * docs: changelog for v1.2.3 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6714
> * fix(release): slim image no longer overwrites :latest by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6728
> * feat(mcp): per-bank MCP server instructions in the initialize response by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6712
> * docs: replace retired Claude Code plugin text and dead integration link in blog and guides by @chrislatimer in https://github.com/vectorize-io/hindsight/pull/6716
> * fix(knowledge): bound the work of cutting a video, and drop files that fail for good by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6711
> …

### [v1.2.3](https://github.com/hindsightai/hindsight/releases/tag/v1.2.3)
<sub>2026-11-19 · 13d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.2.2 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6678
> * fix(knowledge): ingest odd, broken and big files without failing, retrying or running out of memory by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6701
> * Fix broken 'What is Hindsight?' demo video in README by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6702
> * Use descriptive filename for the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6706
> * Update the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6708
> …

### [v1.2.2](https://github.com/hindsightai/hindsight/releases/tag/v1.2.2)
<sub>2026-11-19 · 13d ago</sub>

> **What's Changed**
> * test(llm): fix the two-user-turns tests broken by the tool-call retry by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6492
> * docs: changelog and blog post for v1.2.1 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6486
> * feat(knowledge-banks): multimodal document banks, hidden behind a feature flag by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6478
> * fix(api): answer 422, not 500, when the LLM provider refuses the content by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6501
> * fix(consolidation): stop the misses gemma-4 made on 1.2.1, and the judge errors that hid them by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6505
> …

### [v1.2.1](https://github.com/hindsightai/hindsight/releases/tag/v1.2.1)
<sub>2026-11-10 · 22d ago</sub>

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
| 2026-12-02 | [perf(memories): page the memory scan by keyset, not offset (#7116) (#…](https://github.com/hindsightai/hindsight/commit/368d402da3ce8bea1d0b7219e22f5719b2aac8d5) | nicoloboschi |
| 2026-12-02 | [docs: v1.3.1 changelog, release post and Hindsight Wrapped 2026 post …](https://github.com/hindsightai/hindsight/commit/e693ea0b9757999df7d45374396b9c878734c477) | nicoloboschi |
| 2026-12-02 | [chore(deps): update cross-spawn, websocket-driver, ws, webpack-dev-mi…](https://github.com/hindsightai/hindsight/commit/c47a9865773d5ed2c2929abb084898dbb60edb6e) | cdbartholomew |
| 2026-12-02 | [chore(deps): update glob in eliza lockfile (#7206)](https://github.com/hindsightai/hindsight/commit/42132dff4853ca75d37b5faadbc0b430d389123f) | cdbartholomew |
| 2026-12-02 | [chore(deps): update cross-spawn and glob in zapier lockfile (#7205)](https://github.com/hindsightai/hindsight/commit/9c8fbf17401d97abfdb38300935302e25b1d38d4) | cdbartholomew |
| 2026-12-02 | [chore(deps): update cross-spawn, glob and tar in coding-agents lockfi…](https://github.com/hindsightai/hindsight/commit/7ac99c91e42f022c438ed3818f3148886829492b) | cdbartholomew |
| 2026-12-02 | [release(pydantic-ai): v0.5.0](https://github.com/hindsightai/hindsight/commit/27866005b773636919357310428dfc0ef72b877a) | nicoloboschi |
| 2026-12-02 | [feat(pydantic-ai): HindsightMemory capability and Pydantic AI 2.x sup…](https://github.com/hindsightai/hindsight/commit/b2034e033d439a76c8429179eed017596a5849cd) | nicoloboschi |
| 2026-12-02 | [Release v1.3.1](https://github.com/hindsightai/hindsight/commit/931ace5ed911be6e988ed388f115823eb25109f6) | nicoloboschi |
| 2026-12-02 | [release(pipecat): v0.1.3](https://github.com/hindsightai/hindsight/commit/a61735bb82af7c6c5b2ff3a8cf0526a932e6c659) | nicoloboschi |

[See all commits ↗](https://github.com/hindsightai/hindsight/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hindsightai/hindsight.git
```
