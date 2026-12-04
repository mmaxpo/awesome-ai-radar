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
| ⭐ **Stars** | 64.5k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [5.9k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3309.3 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.1) _(pre-release)_
<sub>2026-12-04 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-dev.1
> …

### [v1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) — 1.108.24 (LTS)
<sub>2026-12-03 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.1](https://github.com/BerriAI/litellm/releases/tag/v1.112.1)
<sub>2026-12-02 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.1
> …

### [v1.108.23](https://github.com/BerriAI/litellm/releases/tag/v1.108.23) — 1.108.23 (LTS)
<sub>2026-12-02 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) _(pre-release)_
<sub>2026-12-02 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-rc.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [feat(providers): add Lyceum as an OpenAI-compatible provider (#55796)](https://github.com/BerriAI/litellm/commit/c2cc04fc36d934e61ef48bb1978611263267d10e) | mateo-berri |
| 2026-12-04 | [fix(cost-map): set Baseten GLM-5.4 cached input price to $0.18 per 1M…](https://github.com/BerriAI/litellm/commit/4193405febb9e030bec828fadfa4a334e64440e1) | devin-ai-integration[bot] |
| 2026-12-04 | [fix(otel): honor message redaction and the mask flags on Langfuse OTe…](https://github.com/BerriAI/litellm/commit/fd2c0b32361d5b87288b76e63f980203ca291260) | mateo-berri |
| 2026-12-04 | [feat(ui): show gateway Wrapped recap to proxy admins after upgrade (#…](https://github.com/BerriAI/litellm/commit/e6051e1ef9e69ac85b7e6c95d658047167fd5bf5) | ishaan-j-berri |
| 2026-12-04 | [refactor(agents): rename _forget_bindings to _evict_cached_bindings (…](https://github.com/BerriAI/litellm/commit/26a596cbd180894e689eafc6479cc5291d249c28) | shrey-berri |
| 2026-12-04 | [fix(otel): honour OTEL_METRIC_EXPORT_INTERVAL for the OTel metric rea…](https://github.com/BerriAI/litellm/commit/d63b3c96d738f44659882b68632d3b458c741fba) | mateo-berri |
| 2026-12-04 | [fix(alerts): route budget refusals through shared policies (#56113)](https://github.com/BerriAI/litellm/commit/d89ea4f7ce8f159d16ec9f645361f06de041d53e) | tin-berri |
| 2026-12-04 | [fix(responses): refuse by-id response calls for models with no native…](https://github.com/BerriAI/litellm/commit/0f67afce5aea14af63a7535d902e198348a1b46e) | kenneth-berri |
| 2026-12-04 | [ci: cap outside contributor PRs at 20 changed files (#56165)](https://github.com/BerriAI/litellm/commit/42f3afc2620a44ddd20df87b9c184721e0ce627c) | ryan-crabbe-berri |
| 2026-12-04 | [ci: remove the issue classifier and duplicate issue check workflows (…](https://github.com/BerriAI/litellm/commit/d5c25f9116b39578e1b89e5159a393b7a8863943) | kerry-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
