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
| ⭐ **Stars** | 65.1k |
| 🍴 **Forks** | 14.1k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.5](https://github.com/BerriAI/litellm/releases/tag/v1.113.5) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3595.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.5](https://github.com/BerriAI/litellm/releases/tag/v1.113.5)
<sub>2026-12-15 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.5
> …

### [v1.112.7](https://github.com/BerriAI/litellm/releases/tag/v1.112.7)
<sub>2026-12-15 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.7
> …

### [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4)
<sub>2026-12-13 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.4
> …

### [v1.108.31](https://github.com/BerriAI/litellm/releases/tag/v1.108.31) — 1.108.31 (LTS)
<sub>2026-12-13 · 3d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.6](https://github.com/BerriAI/litellm/releases/tag/v1.112.6)
<sub>2026-12-13 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.6
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [feat(cost-map): add baseten/deepseek-ai/DeepSeek-V4.1-Flash-1214-Fast…](https://github.com/BerriAI/litellm/commit/69f3fa761bf62506b828414bbb4dac1e7f07e377) | devin-ai-integration[bot] |
| 2026-12-16 | [fix(cost-map): move meta/muse-ember-1.1 to its regular rates after th…](https://github.com/BerriAI/litellm/commit/61ed2b04b7cf40a3d366522f46759c8b31ce304d) | devin-ai-integration[bot] |
| 2026-12-16 | [feat(cost-map): add together_ai DeepSeek-V4.1-Flash-1214 and its spot…](https://github.com/BerriAI/litellm/commit/a81a037ecfe53ade0ccf30fccf68f6c18e6fc299) | devin-ai-integration[bot] |
| 2026-12-16 | [fix(streaming): keep each choice's own finish_reason on chat streams …](https://github.com/BerriAI/litellm/commit/a4b8b27c8b8c301aea20e9aa6c5e4f834ba64198) | kenneth-berri |
| 2026-12-16 | [fix(perplexity): route Agent API models through Responses without a c…](https://github.com/BerriAI/litellm/commit/aef0aeeaafe3c8c18d08cf1aa4aef465b2893c53) | kenneth-berri |
| 2026-12-16 | [fix(proxy): decode per-request fallbacks sent as multipart form field…](https://github.com/BerriAI/litellm/commit/94c4f2dae04762e4c00330b7a2fa254fc8038f6d) | kenneth-berri |
| 2026-12-16 | [feat(mcp): serve client-specific resource metadata for delegated OAut…](https://github.com/BerriAI/litellm/commit/a4f884392c27407162a3f375407f8402de819c9a) | shrey-berri |
| 2026-12-16 | [fix(messages): forward configured provider_affinity_header on native …](https://github.com/BerriAI/litellm/commit/210d599921bb6009b51886d8a96e6838cb8eb4e6) | ryan-crabbe-berri |
| 2026-12-16 | [fix(anthropic): stop asking non-reasoning models for encrypted reason…](https://github.com/BerriAI/litellm/commit/3da19475111f6f5760c5a6dad0db8324f6951f05) | kenneth-berri |
| 2026-12-16 | [fix(proxy): reject an unparseable grace_period on /key/regenerate ins…](https://github.com/BerriAI/litellm/commit/aee00334db3e476d71bf6201e97e930dd1169f55) | kenneth-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
