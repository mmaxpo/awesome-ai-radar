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
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.30](https://github.com/BerriAI/litellm/releases/tag/v1.108.30) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3472.1 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.30](https://github.com/BerriAI/litellm/releases/tag/v1.108.30) — 1.108.30 (LTS)
<sub>2026-12-11 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.114.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.2) _(pre-release)_
<sub>2026-12-11 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-rc.2
> …

### [v1.113.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.2)
<sub>2026-12-11 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.2
> …

### [v1.115.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-dev.1) _(pre-release)_
<sub>2026-12-10 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-dev.1
> …

### [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4)
<sub>2026-12-10 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.4
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(vertex_ai): accept WebP, BMP, HEIC, HEIF, and AVIF images for Gem…](https://github.com/BerriAI/litellm/commit/a6951a1b63bf9a7b5c19c3cb90a30ecc1ecc3455) | kenneth-berri |
| 2026-12-11 | [feat(router): send new sessions to the least busy kubernetes pod (#56…](https://github.com/BerriAI/litellm/commit/7fe579ba0856ebb60b167527bfef2193af4a6f8f) | yassin-berriai |
| 2026-12-11 | [feat(artifacts): show document previews in the library (#58150)](https://github.com/BerriAI/litellm/commit/4573502d36e42ad48dafe8407df573915275d5c3) | moe-berri |
| 2026-12-11 | [feat(skill-hub): cache and serve skills imported from GitLab and self…](https://github.com/BerriAI/litellm/commit/f3509f9b64c2cef953c69dfccbb60e360b68f662) | ryan-crabbe-berri |
| 2026-12-11 | [feat(cost-map): add global.openai.gpt-6.3-astra and us.openai.gpt-6.3…](https://github.com/BerriAI/litellm/commit/e3d23d8baefe87adfa165742812fe21aacde1ba9) | devin-ai-integration[bot] |
| 2026-12-11 | [feat(proxy): upload UI Theme logo and favicon images into the S3 logg…](https://github.com/BerriAI/litellm/commit/e0fd6662c5160ef8df3c990c7e19b9041f07574b) | jesus-berri |
| 2026-12-11 | [feat(cost-map): add gpt-6.3-astra and chatgpt/gpt-6.3-astra at OpenAI…](https://github.com/BerriAI/litellm/commit/3f134ba971c6cffc30a30642a7e7b0258eef0ee0) | devin-ai-integration[bot] |
| 2026-12-11 | [feat(otel): add excluded_services_scope to apply datastore exclusions…](https://github.com/BerriAI/litellm/commit/d5691ee869290adf3b890c5d044b0f6ca8f68c47) | mrinal-berri |
| 2026-12-11 | [fix(bedrock): allow web_search on bedrock-runtime Responses API (#58019)](https://github.com/BerriAI/litellm/commit/4b611502104319935bdf55b773d7fac63261ed6a) | ryan-crabbe-berri |
| 2026-12-11 | [refactor(cost): split shared/utils.py by concern (#57394)](https://github.com/BerriAI/litellm/commit/14994a4996f19559396951473d794f67d927e6a2) | kerry-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
