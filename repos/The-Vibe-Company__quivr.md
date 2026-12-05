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
| 🐞 **Open issues + PRs** | [21](https://github.com/The-Vibe-Company/quivr/issues) |
| 💻 **Languages** | Go 59% · Python 26% · TypeScript 6% · JavaScript 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `api` `chatbot` `chatgpt` `database` `docker` `frontend` `openai` `postgresql` `privacy` `security` `typescript` `html` `javascript` `react` `rag` `vector` `groq` `framework` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v2.21.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.21.0) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 257.6 MB |
| 🌐 **Website** | https://www.thevibecompany.co/en/portfolio/quivr |

## 📦 Recent releases

### [v2.21.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.21.0)
<sub>2026-12-05 · today</sub>

> **[2.21.0](https://github.com/The-Vibe-Company/quivr/compare/v2.20.1...v2.21.0) (2026-12-05)**
> **Features**
> * **modal:** support single-GPU SKU allowlist (H100, L40S, A100-40GB, L4) for cost-perf trials ([#4302](https://github.com/The-Vibe-Company/quivr/issues/4302)) ([7f6e554](https://github.com/The-Vibe-Company/quivr/commit/7f6e554ea7257aeaf977291dfbc7803099c84f33))
> * **web:** add fast/deep search profile toggle in Explorer ([#4301](https://github.com/The-Vibe-Company/quivr/issues/4301)) ([61ba29c](https://github.com/The-Vibe-Company/quivr/commit/61ba29cdcd8487d1a92a7858d990b0437b8cd8e9))
> **Bug Fixes**
> * **modal:** support regional input-plane deployments without spawn ([#4299](https://github.com/The-Vibe-Company/quivr/issues/4299)) ([8ab8843](https://github.com/The-Vibe-Company/quivr/commit/8ab8843b80f38a274a646822454847210aed1b61))
> …

### [v2.20.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.20.1)
<sub>2026-12-04 · today</sub>

> **[2.20.1](https://github.com/The-Vibe-Company/quivr/compare/v2.20.0...v2.20.1) (2026-12-04)**
> **Bug Fixes**
> * make corpus stats, coverage, connector errors and demo corpora converge ([#4292](https://github.com/The-Vibe-Company/quivr/issues/4292)) ([5ee3861](https://github.com/The-Vibe-Company/quivr/commit/5ee3861ddc43b8b2babe0f6f540eff3636bb0e17))
> * **workqueue:** back off only on real congestion ([#4291](https://github.com/The-Vibe-Company/quivr/issues/4291)) ([34ad3b1](https://github.com/The-Vibe-Company/quivr/commit/34ad3b1d86b80b0ec8fa1a77ac738a55961fd694))
> **Performance Improvements**
> * **modal:** keep search ahead of ingestion on the shared GPU ([#4296](https://github.com/The-Vibe-Company/quivr/issues/4296)) ([3357e40](https://github.com/The-Vibe-Company/quivr/commit/3357e4038777d31ed6c89f0df85e1d8b6ac28ed3))
> …

### [v2.20.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.20.0)
<sub>2026-12-04 · yesterday</sub>

> **[2.20.0](https://github.com/The-Vibe-Company/quivr/compare/v2.19.3...v2.20.0) (2026-12-04)**
> **Features**
> * **ingestion:** explain slow derive attempts ([#4286](https://github.com/The-Vibe-Company/quivr/issues/4286)) ([139562a](https://github.com/The-Vibe-Company/quivr/commit/139562a5932b894a47e0788763dbb31f01321bb0))
> **Bug Fixes**
> * **connectors:** resume large tar.gz archives within the connector call cap ([#4288](https://github.com/The-Vibe-Company/quivr/issues/4288)) ([648136c](https://github.com/The-Vibe-Company/quivr/commit/648136c60159412da893fd98ec5526f8bb622894))

### [v2.19.3](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.19.3)
<sub>2026-12-03 · yesterday</sub>

> **[2.19.3](https://github.com/The-Vibe-Company/quivr/compare/v2.19.2...v2.19.3) (2026-12-03)**
> **Bug Fixes**
> * **plugins:** isolate role execution settings and recover stale sidecars ([#4280](https://github.com/The-Vibe-Company/quivr/issues/4280)) ([7bbeda4](https://github.com/The-Vibe-Company/quivr/commit/7bbeda4e13e32c4df9a119b08b6ac6b7691fb84c))
> **Performance Improvements**
> * **newsml-g2:** normalize items with less CPU ([#4278](https://github.com/The-Vibe-Company/quivr/issues/4278)) ([0b6395f](https://github.com/The-Vibe-Company/quivr/commit/0b6395f95b5dee04c60406712988eb50b80fb647))
> * **storage:** streamline Azure Blob upload verification ([#4279](https://github.com/The-Vibe-Company/quivr/issues/4279)) ([8b5dcad](https://github.com/The-Vibe-Company/quivr/commit/8b5dcad8cfd7df7fe5d0b2660078ff4d78044488))

### [v2.19.2](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.19.2)
<sub>2026-12-03 · yesterday</sub>

> **[2.19.2](https://github.com/The-Vibe-Company/quivr/compare/v2.19.1...v2.19.2) (2026-12-03)**
> **Performance Improvements**
> * **connectors:** accept acquired items in batches ([#4282](https://github.com/The-Vibe-Company/quivr/issues/4282)) ([22e06da](https://github.com/The-Vibe-Company/quivr/commit/22e06da0e6f6f7ec624344364a9df57801c1dfad))
> * **connectors:** run archive acquisition concurrently ([#4283](https://github.com/The-Vibe-Company/quivr/issues/4283)) ([40594f6](https://github.com/The-Vibe-Company/quivr/commit/40594f6feb7aa3d0c3e5c93dfd7ddaad1355089c))
> * **ingestion:** publish final vectors and fill bulk batches ([#4281](https://github.com/The-Vibe-Company/quivr/issues/4281)) ([8d16d9d](https://github.com/The-Vibe-Company/quivr/commit/8d16d9d7371adb6372971f8b11504b5b2062bd69))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [perf(postgres): eliminate redundant PG round trips in count, facets, …](https://github.com/The-Vibe-Company/quivr/commit/81c2c2fae18cd3281bee2a05445027e0048546f2) | StanGirard |
| 2026-12-05 | [docs(adr): record ADR 0014 lean Postgres hot-fence and Weaviate proje…](https://github.com/The-Vibe-Company/quivr/commit/710c96bd86ae95698fd6a8f96df1fd14612eb90c) | StanGirard |
| 2026-12-05 | [perf(postgres): replace segments_lead index with segmentations.lead_s…](https://github.com/The-Vibe-Company/quivr/commit/acafa457eb4615d9809125d9d706d97d00190a74) | StanGirard |
| 2026-12-05 | [perf(retrieval): deduplicate delegated visibility checks, coverage ca…](https://github.com/The-Vibe-Company/quivr/commit/1abcc01d4e2cc52c0091e68628c15cb85c9cbcea) | StanGirard |
| 2026-12-05 | [perf(weaviate): use native GroupBy on dense search, disable wasted fu…](https://github.com/The-Vibe-Company/quivr/commit/2ff44b9a8c26209e005357874d2efef0c68ffdf7) | StanGirard |
| 2026-12-05 | [chore(main): release 2.21.0 (#4300)](https://github.com/The-Vibe-Company/quivr/commit/a5710dd8ccd3652a050d0182e34cdea18dd32c34) | StanGirard |
| 2026-12-05 | [feat(modal): support single-GPU SKU allowlist (H100, L40S, A100-40GB,…](https://github.com/The-Vibe-Company/quivr/commit/7f6e554ea7257aeaf977291dfbc7803099c84f33) | StanGirard |
| 2026-12-05 | [perf(retrieval): instrument and optimize fast-search hydration tail a…](https://github.com/The-Vibe-Company/quivr/commit/3de99eddeb0b3bb1389562a51d3f4a53e9762aba) | StanGirard |
| 2026-12-05 | [feat(web): add fast/deep search profile toggle in Explorer (#4301)](https://github.com/The-Vibe-Company/quivr/commit/61ba29cdcd8487d1a92a7858d990b0437b8cd8e9) | StanGirard |
| 2026-12-04 | [fix(modal): support regional input-plane deployments without spawn (#…](https://github.com/The-Vibe-Company/quivr/commit/8ab8843b80f38a274a646822454847210aed1b61) | StanGirard |

[See all commits ↗](https://github.com/The-Vibe-Company/quivr/commits)

## ⬇️ Get it

```bash
git clone https://github.com/The-Vibe-Company/quivr.git
```
