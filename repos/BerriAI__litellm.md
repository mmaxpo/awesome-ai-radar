# BerriAI/litellm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/BerriAI/litellm)

> The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropic, OpenAI, VertexAI, vLLM, Nvidia NIM]

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | One API / proxy for 100+ LLM providers |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 66.2k |
| 🍴 **Forks** | 14.5k |
| 🐞 **Open issues + PRs** | [6.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3891.9 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · 3d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · 4d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-rc.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(token_counter): stop counting replayed reasoning items the provid…](https://github.com/BerriAI/litellm/commit/af0e5fda2e66a4ff370a6217646ecf7d3aa39e63) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(proxy): save role changes for accounts a custom SSO handler mappe…](https://github.com/BerriAI/litellm/commit/d08f4046fd44cba3e2f2ed6d04e4e5482846f231) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(caching): serve a cached reply over 1 MB from Redis for as long a…](https://github.com/BerriAI/litellm/commit/6f7d5c18df9530e3d3418f85d7e3ee9984905ed2) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(mcp): return an older client's first tool list in 60 s again when…](https://github.com/BerriAI/litellm/commit/994d88db415c21b2d55144030f2368f040ca7bb2) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(langsmith): send traces logged during an upload right after it in…](https://github.com/BerriAI/litellm/commit/6dd16179d2d00f58095505871abbd716118f4c65) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(proxy): keep repeated unfiltered spend reports fast (#61916)](https://github.com/BerriAI/litellm/commit/dc7f9dc1faba35ec4df45c9f183dc203cffadf95) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(vertex_ai): transcribe recordings over 30 minutes in full when ke…](https://github.com/BerriAI/litellm/commit/fc121d440e35da5eeff084459cefa50a6cd9842d) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(spend): keep one team member spend counter across a rolling upgra…](https://github.com/BerriAI/litellm/commit/819232ae407e39a24221efe78a04de401f4ea3e8) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(bedrock): keep count_tokens from freezing the worker while it fet…](https://github.com/BerriAI/litellm/commit/a996fcccd55514090badfdfc21c93c2b2e7290ca) | devin-ai-integration[bot] |
| 2026-12-27 | [fix(mcp): keep the session when one tool refuses a token the upstream…](https://github.com/BerriAI/litellm/commit/f8e3423d0045014ea673b37f5dde6723b4ee7dcb) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
