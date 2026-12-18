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
| ⭐ **Stars** | 65.3k |
| 🍴 **Forks** | 14.2k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3654.8 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

### [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) _(pre-release)_
<sub>2026-12-18 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.2
> …

### [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1)
<sub>2026-12-18 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.1
> …

### [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9)
<sub>2026-12-18 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.9
> …

### [v1.113.7](https://github.com/BerriAI/litellm/releases/tag/v1.113.7)
<sub>2026-12-18 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.7
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(guardrails): send a string message in A2A JSON-RPC guardrail erro…](https://github.com/BerriAI/litellm/commit/cbe95ee202fe85b002d6abf90ddbbd049e1d4c70) | max33verstappenf1 |
| 2026-12-18 | [feat(cost-map): add fal_ai/pixelcut/expand (#59607)](https://github.com/BerriAI/litellm/commit/2439843353689fa545a435e9520789c7401655cf) | devin-ai-integration[bot] |
| 2026-12-18 | [security(proxy): align request checks, guardrail billing, spend logs …](https://github.com/BerriAI/litellm/commit/1d30220df3ced2855ce218caac6aa2e7db3bd790) | shrey-berri |
| 2026-12-18 | [fix(mcp): fail closed on unexpected errors in get_allowed_tools_for_s…](https://github.com/BerriAI/litellm/commit/5011af9ec871998814922866ab1a645286abc06c) | shrey-berri |
| 2026-12-18 | [fix(guardrails): read google_text_moderation thresholds at request ti…](https://github.com/BerriAI/litellm/commit/9ed5b774d17bed34ad21e2924418433db88967fb) | yucheng-berri |
| 2026-12-18 | [feat(cost-map): add together_ai DeepSeek-V4.1-Flash-1214-fast at Toge…](https://github.com/BerriAI/litellm/commit/9d595297c4cec3f16f960cbe598bdb1ce9d880b1) | devin-ai-integration[bot] |
| 2026-12-18 | [fix(proxy): ignore an empty model_group_alias entry when skipping the…](https://github.com/BerriAI/litellm/commit/fc362d164a2faf499bbb8bc2e2226f6a6a82fbd0) | mihidumh |
| 2026-12-18 | [test(gemini): pin that a custom row seeded from a built-in row takes …](https://github.com/BerriAI/litellm/commit/e7aed01c848be462901fc649f09dbfc0c0c5f032) | kerry-berri |
| 2026-12-18 | [docs(fips): tell agents and Greptile how crypto must work in fips_mod…](https://github.com/BerriAI/litellm/commit/591f6a701fa64df8a2833a92455cf7617acc5592) | yucheng-berri |
| 2026-12-18 | [fix(cost-map): rolling model metadata audit (2026-12-17) (#59484)](https://github.com/BerriAI/litellm/commit/d2065ca1f136a828e692005bd008c74c7d7acb59) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
