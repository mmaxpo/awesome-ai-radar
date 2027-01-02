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
| ⭐ **Stars** | 66.5k |
| 🍴 **Forks** | 14.6k |
| 🐞 **Open issues + PRs** | [6.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4040.0 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 1.108.36 (LTS)
<sub>2026-12-30 · 3d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) _(pre-release)_
<sub>2026-12-30 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.117.0-rc.1
> …

### [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0)
<sub>2026-12-29 · 3d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0
> …

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 8d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 8d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [test(proxy): freeze the loop clock in two auto-router baseline cache …](https://github.com/BerriAI/litellm/commit/4f527c94530630c301148a5cbb38d1668572bde0) | tin-berri |
| 2027-01-02 | [fix(cost-map): rolling model metadata audit (2027-01-01) (#63026)](https://github.com/BerriAI/litellm/commit/7b6f0cff32b67f23665f0afb536bed5df593f505) | devin-ai-integration[bot] |
| 2027-01-01 | [fix(router): run content policy fallbacks for streams filtered before…](https://github.com/BerriAI/litellm/commit/bf7a83d271e30e63e1fbd8881910ab2f4e8956c6) | kenneth-berri |
| 2027-01-01 | [refactor(ui): remove five unused dashboard exports and re-exports (#6…](https://github.com/BerriAI/litellm/commit/627d3b2bbc7f55ddb1066c9055a3395399d7dd42) | yuneng-berri |
| 2027-01-01 | [refactor(ui): remove unused dashboard component, utility, and types (…](https://github.com/BerriAI/litellm/commit/f7aa16aceb809d31798e3cf9b2b08b85d09b20fa) | yuneng-berri |
| 2027-01-01 | [feat(ui): apply Phase 2 form behavior to Projects and Access Groups m…](https://github.com/BerriAI/litellm/commit/c6bf37da8a44cf9a738f4d2a26563f86a567be1c) | yuneng-berri |
| 2027-01-01 | [fix(watsonx): check per-model budgets on the pass-through deployment …](https://github.com/BerriAI/litellm/commit/1ec444e71fcbb5aecb920dc7f2836f2c6044e58f) | mateo-berri |
| 2027-01-01 | [test(integration): expect the post promo Gemini 3.8 Flash prices in t…](https://github.com/BerriAI/litellm/commit/a3c154b964614651874acb144348f32527f8fec1) | devin-ai-integration[bot] |
| 2027-01-01 | [test(integration): expect both model calls in the restreamed web sear…](https://github.com/BerriAI/litellm/commit/facc6896bf4934b424ff02b27ae0f08e931a41b9) | devin-ai-integration[bot] |
| 2027-01-01 | [test(e2e): wait out Azure Foundry's own quota 429 on the count_tokens…](https://github.com/BerriAI/litellm/commit/367ddfc35919c4ebf363371772bf5e8a00b507bc) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
