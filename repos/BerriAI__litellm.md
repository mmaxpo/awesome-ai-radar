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
| ⭐ **Stars** | 65.0k |
| 🍴 **Forks** | 14.0k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3506.6 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4)
<sub>2026-12-13 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.4
> …

### [v1.108.31](https://github.com/BerriAI/litellm/releases/tag/v1.108.31) — 1.108.31 (LTS)
<sub>2026-12-13 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.6](https://github.com/BerriAI/litellm/releases/tag/v1.112.6)
<sub>2026-12-13 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.6
> …

### [v1.115.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-dev.2) _(pre-release)_
<sub>2026-12-13 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-dev.2
> …

### [v1.113.3](https://github.com/BerriAI/litellm/releases/tag/v1.113.3)
<sub>2026-12-12 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.3
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [fix(router): hold deployment slots while Responses and text completio…](https://github.com/BerriAI/litellm/commit/d143aad4a62cc616f050c98d46cc8c22f2dbdbb0) | kenneth-berri |
| 2026-12-13 | [feat(redis): re-read a rotated Redis password for new connections (#5…](https://github.com/BerriAI/litellm/commit/ddb447ce9c97b06a6a92071fdf058f849706805e) | yucheng-berri |
| 2026-12-13 | [feat(redis): add the password_refresh setting to Redis clients (#58139)](https://github.com/BerriAI/litellm/commit/776b0c0e6c7859142d2638c4219dfc640b95d940) | yucheng-berri |
| 2026-12-13 | [fix(router): keep default_fallbacks from leaking into other routers (…](https://github.com/BerriAI/litellm/commit/ed1feeb7c686c7c33e8dce0043bf3065f472e1bc) | kenneth-berri |
| 2026-12-13 | [feat(gateway): serve requests when the config sets coordination_redis…](https://github.com/BerriAI/litellm/commit/5ab51b19c9165af0ae7c148504ffd9186635ca50) | yujonglee-berri |
| 2026-12-13 | [fix(proxy): attach the coordination Redis saved in the database to ev…](https://github.com/BerriAI/litellm/commit/d2bac8ae05172193c35516cd9513bae4b1e02e2f) | yujonglee-berri |
| 2026-12-13 | [fix(gateway): boot the coordination Redis from the block the admin UI…](https://github.com/BerriAI/litellm/commit/5ce4c979211a666d9597977ac875f48970e35ad2) | yujonglee-berri |
| 2026-12-13 | [feat(redis): add a credential provider that re-reads a Redis password…](https://github.com/BerriAI/litellm/commit/c9462d34d8aaed96db5db77c9e32dee3ec77ef7f) | yucheng-berri |
| 2026-12-13 | [feat(logs): load request and response bodies from Azure Blob Storage …](https://github.com/BerriAI/litellm/commit/0a5a14550dc66d28bd95a401e60934459b2b68d2) | yucheng-berri |
| 2026-12-13 | [fix(ci): regenerate dashboard API types for the artifact upload route…](https://github.com/BerriAI/litellm/commit/cda398fe557cf2e9321e8e15e3db2c93efa20d21) | kerry-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
