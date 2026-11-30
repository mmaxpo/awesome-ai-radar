# The-Vibe-Company/quivr

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/The-Vibe-Company/quivr)

> An open-source engine that turns continuous content streams into search and monitoring. Durable ingestion, hybrid search, alerts, and plugins for formats, models and business rules.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Opinionated RAG 'second brain' building block |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 39.7k |
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [20](https://github.com/The-Vibe-Company/quivr/issues) |
| 💻 **Languages** | Go 59% · Python 24% · TypeScript 6% · MDX 4% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `api` `chatbot` `chatgpt` `database` `docker` `frontend` `openai` `postgresql` `privacy` `security` `typescript` `html` `javascript` `react` `rag` `vector` `groq` `framework` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v2.10.4](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.4) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 176.7 MB |
| 🌐 **Website** | https://www.thevibecompany.co/en/portfolio/quivr |

## 📦 Recent releases

### [v2.10.4](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.4)
<sub>2026-11-30 · today</sub>

> **[2.10.4](https://github.com/The-Vibe-Company/quivr/compare/v2.10.3...v2.10.4) (2026-11-30)**
> **Bug Fixes**
> * **api,explorer:** recover panics in record lookup workers and trim Explorer prefetch requests ([#4185](https://github.com/The-Vibe-Company/quivr/issues/4185)) ([c01848b](https://github.com/The-Vibe-Company/quivr/commit/c01848bfa2cd44c4007bf176ad2d046baf287621))
> * **modal:** prevent multi-slice PIL image close while CPU prefetch is active ([#4186](https://github.com/The-Vibe-Company/quivr/issues/4186)) ([5a47772](https://github.com/The-Vibe-Company/quivr/commit/5a477724b8c24bc144eeb613038aa6b4522a7598))
> * **weaviate:** treat confirmed-missing legacy collection as purged ([#4181](https://github.com/The-Vibe-Company/quivr/issues/4181)) ([0d11a1a](https://github.com/The-Vibe-Company/quivr/commit/0d11a1ab9e067fd9652ef34a5e4583646249a82c))
> **Performance Improvements**
> …

### [v2.10.3](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.3)
<sub>2026-11-30 · today</sub>

> **[2.10.3](https://github.com/The-Vibe-Company/quivr/compare/v2.10.2...v2.10.3) (2026-11-30)**
> **Performance Improvements**
> * **explorer:** read search and browse rows with one record lookup ([#4178](https://github.com/The-Vibe-Company/quivr/issues/4178)) ([19168b2](https://github.com/The-Vibe-Company/quivr/commit/19168b211e9ce236662c7828d29ff9316c181c00))
> ---
> This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).

### [v2.10.2](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.2)
<sub>2026-11-30 · today</sub>

> **[2.10.2](https://github.com/The-Vibe-Company/quivr/compare/v2.10.1...v2.10.2) (2026-11-30)**
> **Performance Improvements**
> * **facets:** count snapshot fields in one filter-values pass ([#4176](https://github.com/The-Vibe-Company/quivr/issues/4176)) ([e249504](https://github.com/The-Vibe-Company/quivr/commit/e249504dba31c37d6fe1ae9838d6fc6e71ef2744))
> * **modal:** overlap embed CPU preprocessing with the GPU forward (1-deep prefetch) ([#4171](https://github.com/The-Vibe-Company/quivr/issues/4171)) ([976f392](https://github.com/The-Vibe-Company/quivr/commit/976f392f55eb0b6f8bb32fc43c32cb3ebdb8cbf1))
> * **search:** shard cold hydration under one shared snapshot ([#4177](https://github.com/The-Vibe-Company/quivr/issues/4177)) ([951ceec](https://github.com/The-Vibe-Company/quivr/commit/951ceec8108fad1332caf085ae2dfbb76e06e401))
> * **text-embed:** send 32-image requests and route live uploads on the live lane ([#4170](https://github.com/The-Vibe-Company/quivr/issues/4170)) ([7570882](https://github.com/The-Vibe-Company/quivr/commit/757088205072634468f1a9af7e80051961a515b5))
> …

### [v2.10.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.1)
<sub>2026-11-30 · today</sub>

> **[2.10.1](https://github.com/The-Vibe-Company/quivr/compare/v2.10.0...v2.10.1) (2026-11-30)**
> **Bug Fixes**
> * **modal:** preserve float32 pixel_values on CUDA for &gt;=0.999999 multimodal cosine parity ([#4169](https://github.com/The-Vibe-Company/quivr/issues/4169)) ([d50efb4](https://github.com/The-Vibe-Company/quivr/commit/d50efb479f3329ea7fdd94c854a667a4e6dac516))
> * **postgres:** short-circuit spaceOwnerPresence when generation lacks owner coverage ([#4168](https://github.com/The-Vibe-Company/quivr/issues/4168)) ([f8fbb0c](https://github.com/The-Vibe-Company/quivr/commit/f8fbb0c2bfddacc572390e2a929f8274c18e3063))
> **Performance Improvements**
> * **bulk-ingest:** raise configurable bulk limiter ceiling, widen commit batching, and remove dispatch ticker stalls ([#4164](https://github.com/The-Vibe-Company/quivr/issues/4164)) ([e488912](https://github.com/The-Vibe-Company/quivr/commit/e48891295a0f36259255c977ab53bc16c2cb966f))
> …

### [v2.10.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.10.0)
<sub>2026-11-30 · today</sub>

> **[2.10.0](https://github.com/The-Vibe-Company/quivr/compare/v2.9.0...v2.10.0) (2026-11-30)**
> **Features**
> * **alerts:** apply opt-in FP32 title-NLI to standalone described alerts ([#4158](https://github.com/The-Vibe-Company/quivr/issues/4158)) ([967071c](https://github.com/The-Vibe-Company/quivr/commit/967071cedcfb267e8ee6ac2d2d7356c5b0ad5a37))
> ---
> This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [fix(newsroom-retrieve): visual-aware photo reranking, depth monotonic…](https://github.com/The-Vibe-Company/quivr/commit/728fe0fd87f86f4eb3f6fe60825f1bccbcc3f42f) | StanGirard |
| 2026-11-30 | [perf(search): overlap record lookup reads and keep stale modality rej…](https://github.com/The-Vibe-Company/quivr/commit/46f0c4e8a3c174595ffc77eb0d44107f0f08600a) | StanGirard |
| 2026-11-30 | [chore(skills): add captain skill 0.2.1 via skillpack (#4042)](https://github.com/The-Vibe-Company/quivr/commit/178d19783aee095f91c2f957b8019b691f5b6bd5) | StanGirard |
| 2026-11-30 | [chore(main): release 2.10.4 (#4184)](https://github.com/The-Vibe-Company/quivr/commit/11c309896bc5ec762e298b0743bef50a812e18b5) | StanGirard |
| 2026-11-30 | [perf(search): parallelize cold hydration shards and overlap blob read…](https://github.com/The-Vibe-Company/quivr/commit/a4d3a322e6799efad8cecbfe828c5bc2e3320cdc) | StanGirard |
| 2026-11-30 | [fix(modal): prevent multi-slice PIL image close while CPU prefetch is…](https://github.com/The-Vibe-Company/quivr/commit/5a477724b8c24bc144eeb613038aa6b4522a7598) | StanGirard |
| 2026-11-30 | [fix(api,explorer): recover panics in record lookup workers and trim E…](https://github.com/The-Vibe-Company/quivr/commit/c01848bfa2cd44c4007bf176ad2d046baf287621) | StanGirard |
| 2026-11-30 | [perf(facets): merge snapshots when other corpora have empty buckets (…](https://github.com/The-Vibe-Company/quivr/commit/e05a84cd12f7dfa2ad21ed134e0a54ddf78e4292) | StanGirard |
| 2026-11-30 | [fix(weaviate): treat confirmed-missing legacy collection as purged (#…](https://github.com/The-Vibe-Company/quivr/commit/0d11a1ab9e067fd9652ef34a5e4583646249a82c) | StanGirard |
| 2026-11-30 | [perf(modal): enable torchvision image processor backend for Embedding…](https://github.com/The-Vibe-Company/quivr/commit/239179fbcaa927772433944bc2ef30bf9efc5900) | StanGirard |

[See all commits ↗](https://github.com/The-Vibe-Company/quivr/commits)

## ⬇️ Get it

```bash
git clone https://github.com/The-Vibe-Company/quivr.git
```
