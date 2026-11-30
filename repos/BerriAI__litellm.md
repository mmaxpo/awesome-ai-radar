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
| ⭐ **Stars** | 64.2k |
| 🍴 **Forks** | 13.7k |
| 🐞 **Open issues + PRs** | [5.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 81% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3232.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.0-rc.2) _(pre-release)_
<sub>2026-11-29 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.0-rc.2
> …

### [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1)
<sub>2026-11-29 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.111.1
> …

### [v1.108.21](https://github.com/BerriAI/litellm/releases/tag/v1.108.21) — 1.108.21 (LTS)
<sub>2026-11-28 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-dev.2) _(pre-release)_
<sub>2026-11-28 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-dev.2
> …

### [v1.108.20](https://github.com/BerriAI/litellm/releases/tag/v1.108.20) — 1.108.20 (LTS)
<sub>2026-11-27 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [perf(import): raise gc threshold during import litellm when no other …](https://github.com/BerriAI/litellm/commit/30ec106f17994afed1a7690dd8e1ed34fa0f22f0) | narmstrong-berri |
| 2026-11-30 | [feat(cost-map): add Fal Seed Audio 1.5 video translation row (#55206)](https://github.com/BerriAI/litellm/commit/c5a91edb8a0e0fe66bd2a50619258865720ba8ad) | devin-ai-integration[bot] |
| 2026-11-30 | [feat(cost-map): add Fireworks Inkling 2 Mini serverless row (#55170)](https://github.com/BerriAI/litellm/commit/71186b8b04be47ca2e292eeadf1a84b2f6c0ece5) | devin-ai-integration[bot] |
| 2026-11-30 | [feat(gateway): support cost in Messages streaming usage (#55155)](https://github.com/BerriAI/litellm/commit/432555dc9720473d55ad596e1a7cdb299eab230b) | yujonglee-berri |
| 2026-11-30 | [feat(rust): type additional general settings (#55147)](https://github.com/BerriAI/litellm/commit/3c0f3738efdf11b582d12f37c1acca65aadfe2ee) | yujonglee-berri |
| 2026-11-30 | [fix(mcp): retain supported refresh scope during authorization (#55123)](https://github.com/BerriAI/litellm/commit/d95c7b6ec3ec0008787cad7ea4031291782838ba) | joshua-berri |
| 2026-11-30 | [fix(mcp): allow catalog pagination across client IP changes (#55121)](https://github.com/BerriAI/litellm/commit/7fb2c88b913cf08e6e85b24bfa149b598cde7b4b) | joshua-berri |
| 2026-11-30 | [feat(gateway): apply litellm_settings.cost_discount_config to nativel…](https://github.com/BerriAI/litellm/commit/2588982cd0cb518e6d6bf7b1a912cbb530405666) | yujonglee-berri |
| 2026-11-30 | [fix(caching): pass cache_params.namespace to the RedisCache the nativ…](https://github.com/BerriAI/litellm/commit/dc3556f806248fa764e347a3981ecb78107a510d) | yujonglee-berri |
| 2026-11-30 | [refactor(router): compute the Bedrock base model in router-core inste…](https://github.com/BerriAI/litellm/commit/066b1788fcae27469a5b5cc5a78ff33decc6d266) | yujonglee-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
