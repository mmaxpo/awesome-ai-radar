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
| ⭐ **Stars** | 64.7k |
| 🍴 **Forks** | 13.9k |
| 🐞 **Open issues + PRs** | [6.1k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.27](https://github.com/BerriAI/litellm/releases/tag/v1.108.27) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3343.9 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.27](https://github.com/BerriAI/litellm/releases/tag/v1.108.27) — 1.108.27 (LTS)
<sub>2026-12-07 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.3](https://github.com/BerriAI/litellm/releases/tag/v1.112.3)
<sub>2026-12-07 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.3
> …

### [v1.114.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.2) _(pre-release)_
<sub>2026-12-05 · 2d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-dev.2
> …

### [v1.108.26](https://github.com/BerriAI/litellm/releases/tag/v1.108.26) — 1.108.26 (LTS)
<sub>2026-12-05 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2)
<sub>2026-12-04 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(cost-map): add batch prices to xai grok-4.5 and grok-4.20 alias r…](https://github.com/BerriAI/litellm/commit/670d58229b8f2e4bf6aeb3c03f1c7c7420659765) | devin-ai-integration[bot] |
| 2026-12-08 | [feat(gateway): skip the approval page when a user signs in to the con…](https://github.com/BerriAI/litellm/commit/01c3731c7bb8fa609ffc398c5e679f52b7c7926c) | tin-berri |
| 2026-12-08 | [test(integration): pass the database to health_readiness in the worke…](https://github.com/BerriAI/litellm/commit/c5491f52acd33bf138d6d8bb6a88eeb84f974aad) | kerry-berri |
| 2026-12-08 | [fix(proxy): refuse to boot when the Rust database pool cannot connect…](https://github.com/BerriAI/litellm/commit/f2da2943b1187eef8654ed128baad7c9bf693feb) | yujonglee-berri |
| 2026-12-08 | [feat(redis): read the server version once per Rust client (#56833)](https://github.com/BerriAI/litellm/commit/d080d3c3320e61923eb22d713d9a8ce025fe90cb) | yujonglee-berri |
| 2026-12-08 | [test(mcp): use a stub master key in the pagination integration tests …](https://github.com/BerriAI/litellm/commit/197ede8c4263f7049e9cb3669d07cdab171bc9d3) | shrey-berri |
| 2026-12-08 | [feat(model-catalog): read the provider that sells a cost map row (#56…](https://github.com/BerriAI/litellm/commit/1ca00baeb93a6b64b953f19eece827faa2c3146f) | yujonglee-berri |
| 2026-12-08 | [test(db): read a virtual key through strict PgBouncer and Supavisor c…](https://github.com/BerriAI/litellm/commit/469e80d0cbd3564c7a0fbf84638d084cbac3fd17) | yujonglee-berri |
| 2026-12-08 | [test(ui): stop the embedded Lens credentials test racing the theme me…](https://github.com/BerriAI/litellm/commit/5dfcbfad75c59f22a24a629b04d29d96e24176fe) | devin-ai-integration[bot] |
| 2026-12-08 | [refactor: deduplicate Antigravity setup, Cohere checks and Presidio m…](https://github.com/BerriAI/litellm/commit/0f30c405eed947ba2f9e6eaa58c8ffda89e907e7) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
