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
| ⭐ **Stars** | 74.7k |
| 🍴 **Forks** | 9.2k |
| 🐞 **Open issues + PRs** | [174](https://github.com/hindsightai/hindsight/issues) |
| 💻 **Languages** | Python 69% · TypeScript 17% · MDX 9% · Rust 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agentic-ai` `memory` `agents` `ai-memory` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-10-30 |
| 📦 **Latest release** | [v1.3.2](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 865.4 MB |
| 🌐 **Website** | https://hindsight.ai/oss |

## 📦 Recent releases

### [v1.3.2](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2)
<sub>2026-12-10 · 7d ago</sub>

> **What's Changed**
> * feat(pydantic-ai): HindsightMemory capability and Pydantic AI 2.x support by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/7202
> * chore(deps): update cross-spawn, glob and tar in coding-agents lockfile by @cdbartholomew in https://github.com/hindsightai/hindsight/pull/7204
> * chore(deps): update cross-spawn and glob in zapier lockfile by @cdbartholomew in https://github.com/hindsightai/hindsight/pull/7205
> * chore(deps): update glob in eliza lockfile by @cdbartholomew in https://github.com/hindsightai/hindsight/pull/7206
> * chore(deps): update cross-spawn, websocket-driver, ws, webpack-dev-middleware, http-proxy-middleware and terser in root lockfile by @cdbartholomew in https://github.com/hindsightai/hindsight/pull/7203
> …

### [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1)
<sub>2026-12-02 · 15d ago</sub>

> **What's Changed**
> * feat(obsidian): skip notes by frontmatter tag; pick a retain strategy per vault or note by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6867
> * fix(release): only bump the top-level version in an integration's package.json by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6868
> * feat(hermes): split recall_max_tokens across recall banks by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6870
> * Blog: Introducing Knowledge Banks (24 Nov launch) by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6677
> * fix(docs): Knowledge Banks post links the released 1.3 docs, not /next by @nicoloboschi in https://github.com/hindsightai/hindsight/pull/6872
> …

### [v1.3.0](https://github.com/hindsightai/hindsight/releases/tag/v1.3.0)
<sub>2026-11-24 · 23d ago</sub>

> **What's Changed**
> * docs: changelog for v1.2.3 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6714
> * fix(release): slim image no longer overwrites :latest by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6728
> * feat(mcp): per-bank MCP server instructions in the initialize response by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6712
> * docs: replace retired Claude Code plugin text and dead integration link in blog and guides by @chrislatimer in https://github.com/vectorize-io/hindsight/pull/6716
> * fix(knowledge): bound the work of cutting a video, and drop files that fail for good by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6711
> …

### [v1.2.3](https://github.com/hindsightai/hindsight/releases/tag/v1.2.3)
<sub>2026-11-19 · 28d ago</sub>

> **What's Changed**
> * docs: changelog and blog post for v1.2.2 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6678
> * fix(knowledge): ingest odd, broken and big files without failing, retrying or running out of memory by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6701
> * Fix broken 'What is Hindsight?' demo video in README by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6702
> * Use descriptive filename for the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6706
> * Update the What is Hindsight demo video by @benfrank241 in https://github.com/vectorize-io/hindsight/pull/6708
> …

### [v1.2.2](https://github.com/hindsightai/hindsight/releases/tag/v1.2.2)
<sub>2026-11-19 · 28d ago</sub>

> **What's Changed**
> * test(llm): fix the two-user-turns tests broken by the tool-call retry by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6492
> * docs: changelog and blog post for v1.2.1 by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6486
> * feat(knowledge-banks): multimodal document banks, hidden behind a feature flag by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6478
> * fix(api): answer 422, not 500, when the LLM provider refuses the content by @cdbartholomew in https://github.com/vectorize-io/hindsight/pull/6501
> * fix(consolidation): stop the misses gemma-4 made on 1.2.1, and the judge errors that hid them by @nicoloboschi in https://github.com/vectorize-io/hindsight/pull/6505
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(clients/python): recall no longer sends prefer_observations: null…](https://github.com/hindsightai/hindsight/commit/8b3d04b4b772fc0a0fa83551b8ee4bf1240d97d6) | benfrank241 |
| 2026-12-18 | [feat(api): sign in to Azure OpenAI / Foundry with Microsoft Entra ID …](https://github.com/hindsightai/hindsight/commit/fa38f77f7c2ce3c7c0c7cd2d76b3ac5032f01315) | nicoloboschi |
| 2026-12-18 | [feat(docs): schedule blog posts by their date (#7717)](https://github.com/hindsightai/hindsight/commit/f7be85c1b40965b7c46663ef6525ecc53e72ecec) | nicoloboschi |
| 2026-12-18 | [feat(memories): bulk invalidate endpoint for many memories in one cal…](https://github.com/hindsightai/hindsight/commit/6038a52c4f0f66208427af801c65f490c78d771f) | nicoloboschi |
| 2026-12-18 | [fix(retain): a reprocess resumed after a worker restart skips the sub…](https://github.com/hindsightai/hindsight/commit/7ff344e46ea47f559984803cd9c0506c84486455) | nicoloboschi |
| 2026-12-18 | [test: fix the open flaky-test issues (#7615, #7645) (#7710)](https://github.com/hindsightai/hindsight/commit/939cb51cc7e4ca4b691163baa6c913b0acb1aee8) | nicoloboschi |
| 2026-12-18 | [fix(coding-agents): stream the session sync read so a >512MB turn can…](https://github.com/hindsightai/hindsight/commit/b549da2e526064c4eaad2e8f3f24975208a8f907) | nicoloboschi |
| 2026-12-18 | [fix(hermes): one cleanup for every way a turn is saved; Hermes notice…](https://github.com/hindsightai/hindsight/commit/c059205af0420f004ee65319ea263aa41e859368) | nicoloboschi |
| 2026-12-18 | [fix(hermes): require hindsight-client/embed 1.3.2 so old installs lea…](https://github.com/hindsightai/hindsight/commit/f7b90153f04f2fdfc31eb1de53e6df6246547f04) | nicoloboschi |
| 2026-12-18 | [fix(coding-agents): e2e accepts a session's turns as retained when it…](https://github.com/hindsightai/hindsight/commit/52151f11ddfa271774c651959f95cdb040a65c92) | nicoloboschi |

[See all commits ↗](https://github.com/hindsightai/hindsight/commits)

## ⬇️ Get it

```bash
git clone https://github.com/hindsightai/hindsight.git
```
