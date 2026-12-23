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
| ⭐ **Stars** | 65.6k |
| 🍴 **Forks** | 14.3k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3791.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-rc.1
> …

### [v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0)
<sub>2026-12-22 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0
> …

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · 5d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(mcp): keep gateway initialize inside its 10 second limit when an …](https://github.com/BerriAI/litellm/commit/e82d957e222a412ea1b38a5893994ec70096666f) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(mcp): keep a key's parallel request cap when sampling outlives it…](https://github.com/BerriAI/litellm/commit/f13b4377f335ec8457685fcb68d733cfb9b53979) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(responses): keep a max-budget key usable while a buffer-first Res…](https://github.com/BerriAI/litellm/commit/47758400d58f4a759a75e184ecbb972c14b9fd0d) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(bedrock_mantle): refuse a reasoning effort the Mantle row turns o…](https://github.com/BerriAI/litellm/commit/9c46e1aa6bae9579cc27432c72db7a29e9eb35ed) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(literal_ai): upload leftover and failed steps on the sync path (#…](https://github.com/BerriAI/litellm/commit/11bcf0b6edfa26c7fb62c3a7a7119f7edf16e4d2) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(auth): a refused fine-tuning job read by provider id no longer ad…](https://github.com/BerriAI/litellm/commit/96baab5ea4b9fdaaf24306c300aee8344c715702) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(proxy): memory embeddings see the caller's headers and user (#60948)](https://github.com/BerriAI/litellm/commit/625b0717fe174becffc13a2cc8007a377f9bf6d7) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(argilla): deliver every logged call to Argilla when batching (#60…](https://github.com/BerriAI/litellm/commit/94ab94e895f1ad02288202effd0041a3a870772c) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(router): try the next fallback after a thinking binding-mismatch …](https://github.com/BerriAI/litellm/commit/e98a5609c184ca28b8b105d0ca595033c2a5007e) | devin-ai-integration[bot] |
| 2026-12-23 | [fix(guardrails): apply tool_permission rules on code execution sub-to…](https://github.com/BerriAI/litellm/commit/febf5343e546b0c146215b91d8886e17ad6f8dcf) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
