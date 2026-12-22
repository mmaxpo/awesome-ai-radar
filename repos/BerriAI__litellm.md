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
| ⭐ **Stars** | 65.5k |
| 🍴 **Forks** | 14.3k |
| 🐞 **Open issues + PRs** | [6.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3753.6 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · 4d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

### [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) _(pre-release)_
<sub>2026-12-18 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.2
> …

### [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1)
<sub>2026-12-18 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.1
> …

### [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9)
<sub>2026-12-18 · 4d ago</sub>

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
| 2026-12-22 | [fix(prompts): keep the caller's temperature and max_tokens when a sto…](https://github.com/BerriAI/litellm/commit/bda4cf042faf3dc05f0cd6a649b9cbb0b0ba3446) | kerry-berri |
| 2026-12-22 | [fix(proxy): apply max_budget_in_organization and email lookups when m…](https://github.com/BerriAI/litellm/commit/672f845d51fdeb980fb7cf99151a666218eb13dc) | kerry-berri |
| 2026-12-22 | [fix(cost-map): use the AWS batch prices on Bedrock regional rows (#60…](https://github.com/BerriAI/litellm/commit/d72be3331a65d61fbbc286a91ffda9a44a1deb56) | devin-ai-integration[bot] |
| 2026-12-22 | [fix(router): exempt payloadless realtime and interaction call types i…](https://github.com/BerriAI/litellm/commit/2fb2270b2b6a16cb33e4ddd7bf832c20c04070e1) | asmaa-berriai |
| 2026-12-22 | [feat: warn Python 3.10 users that support ends on 2027-02-01 (#55534)](https://github.com/BerriAI/litellm/commit/d24e34f28faddbf6de29eb74913eb5810353121e) | mateo-berri |
| 2026-12-22 | [feat(roles): let a user read their own permissions (#59965)](https://github.com/BerriAI/litellm/commit/216d65c45dc2e23dedc0115189ad2b1a96f94ab5) | shrey-berri |
| 2026-12-22 | [feat(cost-map): add Vertex AI Claude Opus 5.6 and Claude Sonnet 5.6 r…](https://github.com/BerriAI/litellm/commit/d40480cad01125e25140bd9d9edf369eee7eef1e) | Yilmazzn |
| 2026-12-22 | [feat(logging): add strip_base64_files_from_logs to drop attachments f…](https://github.com/BerriAI/litellm/commit/c535383165cf5d1c1053753e5c17aa56a45d61b7) | yucheng-berri |
| 2026-12-22 | [fix(proxy): treat realtime HTTP calls as payloadless in spend and pro…](https://github.com/BerriAI/litellm/commit/50964b4c19ecd5763b01be3370ab06a50dcafac0) | kenneth-berri |
| 2026-12-22 | [feat(cost-map): add databricks Unity Gateway Claude Opus 5.6, Claude …](https://github.com/BerriAI/litellm/commit/feaecd8eb9799d5d6366a8bc89673d043dae52ec) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
