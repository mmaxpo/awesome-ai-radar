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
| 🐞 **Open issues + PRs** | [6.3k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3654.1 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

### [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) _(pre-release)_
<sub>2026-12-18 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.2
> …

### [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1)
<sub>2026-12-18 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.1
> …

### [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9)
<sub>2026-12-18 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.9
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(snowflake): preserve full Cortex endpoint URLs in api_base (#59494)](https://github.com/BerriAI/litellm/commit/bf6c751bb3e63acefd3d14b2aceba756aeb329af) | mateo-di |
| 2026-12-19 | [test(integration): list claude_subscription as a chat provider kept o…](https://github.com/BerriAI/litellm/commit/4f11d1490635b02245fea9a9797f2deda2e3f1c9) | kerry-berri |
| 2026-12-19 | [test(integration): expect a true union branch to reach Google as an e…](https://github.com/BerriAI/litellm/commit/f059eef950a0a42d93d6c517f83cecb7e4c47600) | kerry-berri |
| 2026-12-19 | [fix(ui): move subscription fixed costs to the bottom of Usage and col…](https://github.com/BerriAI/litellm/commit/2e880fe5fab9569be3a900aafabf605f472e0033) | mateo-berri |
| 2026-12-19 | [fix(databricks): replay assistant reasoning as reasoning content bloc…](https://github.com/BerriAI/litellm/commit/64c6521cfac545981efac2e185685418b33c9c25) | jjthomas |
| 2026-12-19 | [feat(proxy): return supported_endpoints on /v1/models (#59859)](https://github.com/BerriAI/litellm/commit/9ee5101fffbc67a61c105e88b044b4e16d17b170) | mateo-berri |
| 2026-12-19 | [fix(pricing): sync databricks deepseek-v4-1-flash-1214, gpt-6-3-astra…](https://github.com/BerriAI/litellm/commit/0862d514db51561b85e7dd9b0764c3d407c35d3a) | devin-ai-integration[bot] |
| 2026-12-19 | [feat(proxy): expose the updated LiteAdmin MCP catalog on first use (#…](https://github.com/BerriAI/litellm/commit/0be643d575a22874e49ea7a9778135d7d5886d3c) | moe-berri |
| 2026-12-19 | [feat(proxy): support decisions mode models as safeguards_classifier_m…](https://github.com/BerriAI/litellm/commit/b38afabb11ead8b973154e8dba2576914c2a8dd2) | kerry-berri |
| 2026-12-19 | [revert(proxy): remove hosted MCP connector setup from OAuth sessions …](https://github.com/BerriAI/litellm/commit/71216d6de22e8346642c3da602dc22a4f219afe8) | moe-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
