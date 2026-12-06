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
| 🐞 **Open issues + PRs** | [22](https://github.com/The-Vibe-Company/quivr/issues) |
| 💻 **Languages** | Go 59% · Python 26% · TypeScript 6% · JavaScript 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `api` `chatbot` `chatgpt` `database` `docker` `frontend` `openai` `postgresql` `privacy` `security` `typescript` `html` `javascript` `react` `rag` `vector` `groq` `framework` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v2.22.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.22.0) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 259.3 MB |
| 🌐 **Website** | https://www.thevibecompany.co/en/portfolio/quivr |

## 📦 Recent releases

### [v2.22.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.22.0)
<sub>2026-12-06 · today</sub>

> **[2.22.0](https://github.com/The-Vibe-Company/quivr/compare/v2.21.2...v2.22.0) (2026-12-06)**
> **Features**
> * **search:** include optional display metadata on search hits ([#4335](https://github.com/The-Vibe-Company/quivr/issues/4335)) ([b15c1f8](https://github.com/The-Vibe-Company/quivr/commit/b15c1f85fc846b21fdb56216b9469d7253877cb7))
> **Bug Fixes**
> * **explorer:** guard non-JSON facet errors and accelerate BFF search ([#4329](https://github.com/The-Vibe-Company/quivr/issues/4329)) ([7add17b](https://github.com/The-Vibe-Company/quivr/commit/7add17b2d0ad81d66c534934ed50e926590cc3b7))
> **Performance Improvements**
> …

### [v2.21.2](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.21.2)
<sub>2026-12-06 · today</sub>

> **[2.21.2](https://github.com/The-Vibe-Company/quivr/compare/v2.21.1...v2.21.2) (2026-12-06)**
> **Bug Fixes**
> * **weaviate:** stop overload retry storms and isolate read/write gRPC pools ([#4318](https://github.com/The-Vibe-Company/quivr/issues/4318)) ([10b986d](https://github.com/The-Vibe-Company/quivr/commit/10b986d1a70d1a6e2b40549fd2a681221aa13873))
> **Performance Improvements**
> * **postgres:** consolidate facet snapshot counts with routing-scoped modality masks ([#4322](https://github.com/The-Vibe-Company/quivr/issues/4322)) ([8b4b834](https://github.com/The-Vibe-Company/quivr/commit/8b4b8347a48ceb1c650d15db50b20dc50bad5f8a))
> * **postgres:** move metadata uploads outside compaction transactions ([#4316](https://github.com/The-Vibe-Company/quivr/issues/4316)) ([cb4678c](https://github.com/The-Vibe-Company/quivr/commit/cb4678cda8d37fcd87d4424bbb789e87b4944ce7))
> …

### [v2.21.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.21.1)
<sub>2026-12-05 · today</sub>

> **[2.21.1](https://github.com/The-Vibe-Company/quivr/compare/v2.21.0...v2.21.1) (2026-12-05)**
> **Performance Improvements**
> * **catalog:** browse filtered records with Weaviate keysets ([#4312](https://github.com/The-Vibe-Company/quivr/issues/4312)) ([e1cda45](https://github.com/The-Vibe-Company/quivr/commit/e1cda459d63e002d6a65839a80ccd86cc181c736))
> * **postgres:** compact facet postings and serve modality snapshots ([#4313](https://github.com/The-Vibe-Company/quivr/issues/4313)) ([e90b878](https://github.com/The-Vibe-Company/quivr/commit/e90b878e7b70b8b0ed82522f3bcc9b1e34ca6379))
> * **postgres:** eliminate redundant PG round trips in count, facets, and catalog control paths ([#4309](https://github.com/The-Vibe-Company/quivr/issues/4309)) ([81c2c2f](https://github.com/The-Vibe-Company/quivr/commit/81c2c2fae18cd3281bee2a05445027e0048546f2))
> * **postgres:** offload large version metadata ([#4314](https://github.com/The-Vibe-Company/quivr/issues/4314)) ([7f8f09c](https://github.com/The-Vibe-Company/quivr/commit/7f8f09c90e4ea1ec4a9083cc4c70ff3590fd8038))
> …

### [v2.21.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.21.0)
<sub>2026-12-05 · yesterday</sub>

> **[2.21.0](https://github.com/The-Vibe-Company/quivr/compare/v2.20.1...v2.21.0) (2026-12-05)**
> **Features**
> * **modal:** support single-GPU SKU allowlist (H100, L40S, A100-40GB, L4) for cost-perf trials ([#4302](https://github.com/The-Vibe-Company/quivr/issues/4302)) ([7f6e554](https://github.com/The-Vibe-Company/quivr/commit/7f6e554ea7257aeaf977291dfbc7803099c84f33))
> * **web:** add fast/deep search profile toggle in Explorer ([#4301](https://github.com/The-Vibe-Company/quivr/issues/4301)) ([61ba29c](https://github.com/The-Vibe-Company/quivr/commit/61ba29cdcd8487d1a92a7858d990b0437b8cd8e9))
> **Bug Fixes**
> * **modal:** support regional input-plane deployments without spawn ([#4299](https://github.com/The-Vibe-Company/quivr/issues/4299)) ([8ab8843](https://github.com/The-Vibe-Company/quivr/commit/8ab8843b80f38a274a646822454847210aed1b61))
> …

### [v2.20.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.20.1)
<sub>2026-12-04 · yesterday</sub>

> **[2.20.1](https://github.com/The-Vibe-Company/quivr/compare/v2.20.0...v2.20.1) (2026-12-04)**
> **Bug Fixes**
> * make corpus stats, coverage, connector errors and demo corpora converge ([#4292](https://github.com/The-Vibe-Company/quivr/issues/4292)) ([5ee3861](https://github.com/The-Vibe-Company/quivr/commit/5ee3861ddc43b8b2babe0f6f540eff3636bb0e17))
> * **workqueue:** back off only on real congestion ([#4291](https://github.com/The-Vibe-Company/quivr/issues/4291)) ([34ad3b1](https://github.com/The-Vibe-Company/quivr/commit/34ad3b1d86b80b0ec8fa1a77ac738a55961fd694))
> **Performance Improvements**
> * **modal:** keep search ahead of ingestion on the shared GPU ([#4296](https://github.com/The-Vibe-Company/quivr/issues/4296)) ([3357e40](https://github.com/The-Vibe-Company/quivr/commit/3357e4038777d31ed6c89f0df85e1d8b6ac28ed3))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [feat(explorer): search modalities in parallel with image strip in Tou…](https://github.com/The-Vibe-Company/quivr/commit/ba0eb0c0559a2303ce3bde99a5e5e73441cd1021) | StanGirard |
| 2026-12-06 | [chore(main): release 2.22.0 (#4331)](https://github.com/The-Vibe-Company/quivr/commit/eb7068ee6dac27441653caab68deb5019624310a) | StanGirard |
| 2026-12-06 | [perf(ingestion): batch publication commits and accelerate Weaviate se…](https://github.com/The-Vibe-Company/quivr/commit/929e084bc2b9cbb706ee54ba4258e080156aee8c) | StanGirard |
| 2026-12-06 | [feat(search): include optional display metadata on search hits (#4335)](https://github.com/The-Vibe-Company/quivr/commit/b15c1f85fc846b21fdb56216b9469d7253877cb7) | StanGirard |
| 2026-12-06 | [perf(weaviate): compact display payload v2 and collapse sparse item R…](https://github.com/The-Vibe-Company/quivr/commit/8e92c1f2c8baf29232094c873069f1c09fb5df4b) | StanGirard |
| 2026-12-06 | [docs(agents): add performance optimization guide and dead-ends refere…](https://github.com/The-Vibe-Company/quivr/commit/abe871bb33480af8d598aea4775aa141aed12191) | StanGirard |
| 2026-12-06 | [fix(explorer): guard non-JSON facet errors and accelerate BFF search …](https://github.com/The-Vibe-Company/quivr/commit/7add17b2d0ad81d66c534934ed50e926590cc3b7) | StanGirard |
| 2026-12-06 | [perf(postgres): eliminate facet trigger lock contention and skip no-o…](https://github.com/The-Vibe-Company/quivr/commit/d68c7bcf8f8a8c582cd8bbb3e21495d64a9830b2) | StanGirard |
| 2026-12-06 | [perf(rerank): compact inner retrieval payloads with opt-in score cach…](https://github.com/The-Vibe-Company/quivr/commit/2d49b8e2169ffa5ee861aa1eadb9f4faa36933d9) | StanGirard |
| 2026-12-06 | [perf(explorer): reduce startup requests and render work (#4326)](https://github.com/The-Vibe-Company/quivr/commit/7c049dd5154410350ebae235f0cdde39832cfcd1) | StanGirard |

[See all commits ↗](https://github.com/The-Vibe-Company/quivr/commits)

## ⬇️ Get it

```bash
git clone https://github.com/The-Vibe-Company/quivr.git
```
