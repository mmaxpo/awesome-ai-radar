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
| 🐞 **Open issues + PRs** | [24](https://github.com/The-Vibe-Company/quivr/issues) |
| 💻 **Languages** | Go 58% · Python 25% · TypeScript 6% · MDX 5% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `api` `chatbot` `chatgpt` `database` `docker` `frontend` `openai` `postgresql` `privacy` `security` `typescript` `html` `javascript` `react` `rag` `vector` `groq` `framework` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v2.3.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.3.0) — 2026-11-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 174.4 MB |
| 🌐 **Website** | https://www.thevibecompany.co/en/portfolio/quivr |

## 📦 Recent releases

### [v2.3.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.3.0)
<sub>2026-11-28 · today</sub>

> **[2.3.0](https://github.com/The-Vibe-Company/quivr/compare/v2.2.0...v2.3.0) (2026-11-28)**
> **Features**
> * **core:** harden search reliability, observability, and bulk ingestion ([#4046](https://github.com/The-Vibe-Company/quivr/issues/4046)) ([545ecca](https://github.com/The-Vibe-Company/quivr/commit/545ecca34a5ce30cb4d1a18a95f10da60412c6d7))
> * **deploy:** bundle newsroom-retrieve and add generic Modal reranker app ([#4051](https://github.com/The-Vibe-Company/quivr/issues/4051)) ([9ff47d0](https://github.com/The-Vibe-Company/quivr/commit/9ff47d04fc64238efee74d1210fa69070df08601))
> * **enrichment:** add opt-in async Phase-2 lexical enrichment ([#4052](https://github.com/The-Vibe-Company/quivr/issues/4052)) ([9ddc9e9](https://github.com/The-Vibe-Company/quivr/commit/9ddc9e9408e582acf171cfb328c9a6ac076b243d))
> * **plugins:** add newsroom-retrieve, rename hosted-embed to text-embed with newsroom packing, and add guide ([#4043](https://github.com/The-Vibe-Company/quivr/issues/4043)) ([774957d](https://github.com/The-Vibe-Company/quivr/commit/774957d7cfb97282d21b2ff9778c02bb1582ee65))
> …

### [v2.2.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.2.0)
<sub>2026-11-27 · today</sub>

> **[2.2.0](https://github.com/The-Vibe-Company/quivr/compare/v2.1.1...v2.2.0) (2026-11-27)**
> **Features**
> * **eval:** add TREC scoring and judgment diagnostics ([#4036](https://github.com/The-Vibe-Company/quivr/issues/4036)) ([0acaf49](https://github.com/The-Vibe-Company/quivr/commit/0acaf492c1fe1dcffd69f01b8498e3101d7bce06))
> * **eval:** support corpus reuse, corpus config, and multi-plugin retrieval evaluation ([#4040](https://github.com/The-Vibe-Company/quivr/issues/4040)) ([066e78d](https://github.com/The-Vibe-Company/quivr/commit/066e78df719f25b195ccd069c2d232e71c1e0659))
> * **plugins:** add generic HTTP cross-encoder reranking retrieval plugin ([#4037](https://github.com/The-Vibe-Company/quivr/issues/4037)) ([85a2f02](https://github.com/The-Vibe-Company/quivr/commit/85a2f028a62357377c5c8d47c0488787bc8209c9))
> * **plugins:** add retrieval plugin scaffold template ([#4038](https://github.com/The-Vibe-Company/quivr/issues/4038)) ([0371d46](https://github.com/The-Vibe-Company/quivr/commit/0371d46dbbbc99911ab78c7a672c2df55cb03635))

### [v2.1.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.1.1)
<sub>2026-11-27 · yesterday</sub>

> **[2.1.1](https://github.com/The-Vibe-Company/quivr/compare/v2.1.0...v2.1.1) (2026-11-27)**
> **Performance Improvements**
> * **postgres:** shard large hydration batches across pool connections ([#4034](https://github.com/The-Vibe-Company/quivr/issues/4034)) ([e9cbe98](https://github.com/The-Vibe-Company/quivr/commit/e9cbe98f36052a77679524819eefbac1c884b690))
> * **retrieval:** coalesce legacy multi-part hydration and back off failed coverage refreshes ([#4032](https://github.com/The-Vibe-Company/quivr/issues/4032)) ([1e5d28c](https://github.com/The-Vibe-Company/quivr/commit/1e5d28c054e615a787aa7d84c294c0622ed71064))

### [v2.1.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.1.0)
<sub>2026-11-26 · yesterday</sub>

> **[2.1.0](https://github.com/The-Vibe-Company/quivr/compare/v2.0.3...v2.1.0) (2026-11-26)**
> **Features**
> * **api:** separate /v0/admin/* onto a dedicated internal admin listener ([#4011](https://github.com/The-Vibe-Company/quivr/issues/4011)) ([805021c](https://github.com/The-Vibe-Company/quivr/commit/805021cebeead309f5507d2d4c1d9c270f15cb63))
> * **audit:** record access refusals and filter by actor ([#4006](https://github.com/The-Vibe-Company/quivr/issues/4006)) ([290ba33](https://github.com/The-Vibe-Company/quivr/commit/290ba3314df1740cb084f186bdf3db9ec7873c19))
> * **bench:** add reproducible cold/warm search and ingestion perf harness ([#4012](https://github.com/The-Vibe-Company/quivr/issues/4012)) ([4af59a4](https://github.com/The-Vibe-Company/quivr/commit/4af59a46b6fa9e25a00f0523f26ddf9aa5d6a914))
> * **config:** inject secrets outside runtime JSON ([#4007](https://github.com/The-Vibe-Company/quivr/issues/4007)) ([14518f3](https://github.com/The-Vibe-Company/quivr/commit/14518f3b41ba41ed99953c3d3adccd7c88ac28d0))
> …

### [v2.0.3](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.0.3)
<sub>2026-11-16 · 11d ago</sub>

> **Quivr 2.0.3**
> 2.0.3 is a security and fix release. It changes no API, no configuration and no stored data. Upgrade any 2.0.x installation to it.
> **Security fixes**
> - **Go 1.27.4** builds every Quivr binary and image (GO-2026-6859, in `net/http`).
> - **PostgreSQL 17.12** replaces 17.11 in the database image. It ships zlib 1.4 (CVE-2026-4738). This is a PostgreSQL minor release: the data on disk stays as it is.
> - **SeaweedFS**, which stores original files, gets zlib 1.4 (CVE-2026-4738) and brotli v1.2.7 (GO-2026-6888).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [perf(content): cache blob rune offsets, add cold-read singleflight, a…](https://github.com/The-Vibe-Company/quivr/commit/d6f048de348e594f13802a0aedb2bfd81abe00fc) | StanGirard |
| 2026-11-28 | [fix(core): clean up dead ingest mapper, MaxBytesError precedence, rac…](https://github.com/The-Vibe-Company/quivr/commit/ebcb3d5eac7b5b2579f06af5f3ad24c4ec1aeaed) | StanGirard |
| 2026-11-28 | [perf(pluginhttp): cache incremental search transcripts, presize devho…](https://github.com/The-Vibe-Company/quivr/commit/c6ada4a68cdd1a32e55c297c7e3b12b9fc76ae61) | StanGirard |
| 2026-11-28 | [perf(postgres): batch segment and compact-embedding writes with sorte…](https://github.com/The-Vibe-Company/quivr/commit/086339b8fe209644df51d08716032138db9442a3) | StanGirard |
| 2026-11-28 | [perf(content): make segmentation validation linear and eliminate redu…](https://github.com/The-Vibe-Company/quivr/commit/70c5a8cc526d1bd7d9210552b31bae92d6898665) | StanGirard |
| 2026-11-28 | [perf(weaviate): optimize HTTP decode, filter rendering, parallel visi…](https://github.com/The-Vibe-Company/quivr/commit/65bce5d723ea51ed310740ec57214adcab5c9ed8) | StanGirard |
| 2026-11-28 | [perf(httpapi): eliminate double search decode, add 503 panic guard, a…](https://github.com/The-Vibe-Company/quivr/commit/a9960b532be98e669b7b94e1108389f544b37253) | StanGirard |
| 2026-11-28 | [perf(retrieval): scale QueryVectorCache hit path and harden panic/out…](https://github.com/The-Vibe-Company/quivr/commit/008c5728479bdfb46a0aeae814aeb777df4d60f5) | StanGirard |
| 2026-11-28 | [perf(weaviate): add gRPC connection pool, error classification, and c…](https://github.com/The-Vibe-Company/quivr/commit/4b442f00e0d38f9441bfed17d77fa319245971c3) | StanGirard |
| 2026-11-28 | [perf(postgres): cut accept replay round trips and harden deadlock ret…](https://github.com/The-Vibe-Company/quivr/commit/165b7fb615050295ec2f93ae3fd501c7e7fe89f6) | StanGirard |

[See all commits ↗](https://github.com/The-Vibe-Company/quivr/commits)

## ⬇️ Get it

```bash
git clone https://github.com/The-Vibe-Company/quivr.git
```
