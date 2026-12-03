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
| 💻 **Languages** | Go 59% · Python 27% · TypeScript 6% · JavaScript 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `api` `chatbot` `chatgpt` `database` `docker` `frontend` `openai` `postgresql` `privacy` `security` `typescript` `html` `javascript` `react` `rag` `vector` `groq` `framework` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2023-05-12 |
| 📦 **Latest release** | [v2.19.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.19.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 257.1 MB |
| 🌐 **Website** | https://www.thevibecompany.co/en/portfolio/quivr |

## 📦 Recent releases

### [v2.19.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.19.1)
<sub>2026-12-02 · today</sub>

> **[2.19.1](https://github.com/The-Vibe-Company/quivr/compare/v2.19.0...v2.19.1) (2026-12-02)**
> **Performance Improvements**
> * **modal:** schedule search calls before ingestion batches on the shared GPU ([#4276](https://github.com/The-Vibe-Company/quivr/issues/4276)) ([12d6d51](https://github.com/The-Vibe-Company/quivr/commit/12d6d514b13c8b1f1ff0163d7cf165a44c4eb2df))
> ---
> This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).

### [v2.19.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.19.0)
<sub>2026-12-02 · today</sub>

> **[2.19.0](https://github.com/The-Vibe-Company/quivr/compare/v2.18.0...v2.19.0) (2026-12-02)**
> **Features**
> * **storage:** add a native Azure Blob Storage backend ([#4272](https://github.com/The-Vibe-Company/quivr/issues/4272)) ([1c7492b](https://github.com/The-Vibe-Company/quivr/commit/1c7492bc0b07d6db95f15cc4dd87ef216dc12a7a))
> ---
> This PR was generated with [Release Please](https://github.com/googleapis/release-please). See [documentation](https://github.com/googleapis/release-please#release-please).

### [v2.18.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.18.0)
<sub>2026-12-02 · today</sub>

> **[2.18.0](https://github.com/The-Vibe-Company/quivr/compare/v2.17.1...v2.18.0) (2026-12-02)**
> **Features**
> * **modal:** opt in to regional inference placement ([#4271](https://github.com/The-Vibe-Company/quivr/issues/4271)) ([6c9bb1a](https://github.com/The-Vibe-Company/quivr/commit/6c9bb1aa8736168e3eac7b331ba5e0d46dc6dd67))
> **Bug Fixes**
> * **search:** make the Explorer settle on large deep searches ([#4269](https://github.com/The-Vibe-Company/quivr/issues/4269)) ([4c6449d](https://github.com/The-Vibe-Company/quivr/commit/4c6449df5af231bb49c5e695edc0668fcde33ef6))
> * **web:** upgrade cross-spawn to clear GHSA-ghv9-86vm-4v8m ([#4273](https://github.com/The-Vibe-Company/quivr/issues/4273)) ([2400f47](https://github.com/The-Vibe-Company/quivr/commit/2400f47cdfa297e3e682d63204fecdd93dff6e05))

### [v2.17.1](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.17.1)
<sub>2026-12-02 · today</sub>

> **[2.17.1](https://github.com/The-Vibe-Company/quivr/compare/v2.17.0...v2.17.1) (2026-12-02)**
> **Performance Improvements**
> * **ingestion:** reuse photo derivatives across segmentation and embedding ([#4264](https://github.com/The-Vibe-Company/quivr/issues/4264)) ([1152e94](https://github.com/The-Vibe-Company/quivr/commit/1152e945f8e55d9b5b68fe002edb70bb42540141))
> * **newsroom-retrieve:** skip text-reranker batches fully replaced by the photo reranker (opt-in) ([#4265](https://github.com/The-Vibe-Company/quivr/issues/4265)) ([79b5700](https://github.com/The-Vibe-Company/quivr/commit/79b5700fb090a9ff2d2b30a34a07671392f22376))
> * **retrieval:** cut fast-mode hydration latency on large corpora ([#4266](https://github.com/The-Vibe-Company/quivr/issues/4266)) ([c042073](https://github.com/The-Vibe-Company/quivr/commit/c042073ca1c2ec06fefd9631f873b798e54cce58))

### [v2.17.0](https://github.com/The-Vibe-Company/quivr/releases/tag/v2.17.0)
<sub>2026-12-02 · yesterday</sub>

> **[2.17.0](https://github.com/The-Vibe-Company/quivr/compare/v2.16.0...v2.17.0) (2026-12-02)**
> **Features**
> * **embeddings:** opt in to shared vision for paired vectors ([#4261](https://github.com/The-Vibe-Company/quivr/issues/4261)) ([23af215](https://github.com/The-Vibe-Company/quivr/commit/23af215bb1a492bab0f82c0d754a27e6befadde5))
> * **newsroom-retrieve:** add opt-in fast photo full-frame fusion ([#4263](https://github.com/The-Vibe-Company/quivr/issues/4263)) ([16de9c8](https://github.com/The-Vibe-Company/quivr/commit/16de9c8fa40b34bb56c8fb880ea417d4459eb0ec))
> * **retrieval:** return closest photos flagged low-confidence when deep search abstains (opt-in) ([#4255](https://github.com/The-Vibe-Company/quivr/issues/4255)) ([2097f0f](https://github.com/The-Vibe-Company/quivr/commit/2097f0f973edb821cea9ffe8e5a5a54ea9a56cac))
> **Bug Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [chore(main): release 2.19.1 (#4277)](https://github.com/The-Vibe-Company/quivr/commit/9784aabdfcba32c76d83fea5d1c8353e3923e229) | StanGirard |
| 2026-12-02 | [perf(modal): schedule search calls before ingestion batches on the sh…](https://github.com/The-Vibe-Company/quivr/commit/12d6d514b13c8b1f1ff0163d7cf165a44c4eb2df) | StanGirard |
| 2026-12-02 | [chore(main): release 2.19.0 (#4274)](https://github.com/The-Vibe-Company/quivr/commit/e5030b01e06db5863b9d0c246189e1e69a2982e7) | StanGirard |
| 2026-12-02 | [feat(storage): add a native Azure Blob Storage backend (#4272)](https://github.com/The-Vibe-Company/quivr/commit/1c7492bc0b07d6db95f15cc4dd87ef216dc12a7a) | StanGirard |
| 2026-12-02 | [chore(main): release 2.18.0 (#4270)](https://github.com/The-Vibe-Company/quivr/commit/0a1df31f64d95640ddcd31e05c1aa5d023b49453) | StanGirard |
| 2026-12-02 | [feat(modal): opt in to regional inference placement (#4271)](https://github.com/The-Vibe-Company/quivr/commit/6c9bb1aa8736168e3eac7b331ba5e0d46dc6dd67) | StanGirard |
| 2026-12-02 | [fix(web): upgrade cross-spawn to clear GHSA-ghv9-86vm-4v8m (#4273)](https://github.com/The-Vibe-Company/quivr/commit/2400f47cdfa297e3e682d63204fecdd93dff6e05) | StanGirard |
| 2026-12-02 | [fix(search): make the Explorer settle on large deep searches (#4269)](https://github.com/The-Vibe-Company/quivr/commit/4c6449df5af231bb49c5e695edc0668fcde33ef6) | StanGirard |
| 2026-12-02 | [docs(ingestion): explain archive embedding priority (#4262)](https://github.com/The-Vibe-Company/quivr/commit/3bdfad8f8d8d68cf1a05a849592c43c61bc73f9e) | StanGirard |
| 2026-12-02 | [docs(site): put the whole navigation in the left sidebar (#4267)](https://github.com/The-Vibe-Company/quivr/commit/a8c350d04ad6e293ce0b86dc1e32c954ca0eeabc) | StanGirard |

[See all commits ↗](https://github.com/The-Vibe-Company/quivr/commits)

## ⬇️ Get it

```bash
git clone https://github.com/The-Vibe-Company/quivr.git
```
