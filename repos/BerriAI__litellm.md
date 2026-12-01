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
| ⭐ **Stars** | 64.3k |
| 🍴 **Forks** | 13.7k |
| 🐞 **Open issues + PRs** | [5.7k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.112.0](https://github.com/BerriAI/litellm/releases/tag/v1.112.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3262.4 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.0](https://github.com/BerriAI/litellm/releases/tag/v1.112.0)
<sub>2026-12-01 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.0
> …

### [v1.112.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.0-rc.2) _(pre-release)_
<sub>2026-11-29 · 2d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.0-rc.2
> …

### [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1)
<sub>2026-11-29 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.111.1
> …

### [v1.108.21](https://github.com/BerriAI/litellm/releases/tag/v1.108.21) — 1.108.21 (LTS)
<sub>2026-11-28 · 3d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-dev.2) _(pre-release)_
<sub>2026-11-28 · 3d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-dev.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(spend): write legacy spend rows when metadata is excluded from th…](https://github.com/BerriAI/litellm/commit/4c912ec35c442597ac076e413c42ecc994f44d4f) | kerry-berri |
| 2026-12-01 | [fix(cost): bill custom threshold rates no pricing field declares (#55…](https://github.com/BerriAI/litellm/commit/5f55323690fe28ea2dd0b56f73c32deb05703605) | kenneth-berri |
| 2026-12-01 | [refactor(typing): clear 42 basedpyright Any errors across 8 files (#5…](https://github.com/BerriAI/litellm/commit/d81e7cc8ab92c9831cbb4f41de5cd3dd0d3c36f5) | mateo-berri |
| 2026-12-01 | [feat(cost-map): add Daybreak Red GPT-6 Cyber on Bedrock (us, global a…](https://github.com/BerriAI/litellm/commit/560f9449300839bb81912eaafb693e5f2fcc2f24) | devin-ai-integration[bot] |
| 2026-12-01 | [feat(gnani): add Timbre text to speech on /v1/audio/speech (#55586)](https://github.com/BerriAI/litellm/commit/3df2908b81eb067d102fac69f7d19a8bd87a0de1) | devin-ai-integration[bot] |
| 2026-12-01 | [fix(logging): keep the Vertex responseId in streamed /v1/messages and…](https://github.com/BerriAI/litellm/commit/abd2d2892f5eae2589f1a11dcb0457169ffa2d63) | mateo-berri |
| 2026-12-01 | [ci(rust): give the rust-wheel job 45 minutes instead of 30 (#55024)](https://github.com/BerriAI/litellm/commit/27dfae46575a53d09c3e1555c23f758402a733c9) | kerry-berri |
| 2026-12-01 | [feat(proxy): add per AI tool limits for teams and members (#55520)](https://github.com/BerriAI/litellm/commit/b5bdbff85fbbcc0fa7f3eedc378a412c90862dd0) | ishaan-j-berri |
| 2026-12-01 | [fix(proxy): price a cancelled or timed-out request's prompt at the de…](https://github.com/BerriAI/litellm/commit/b3cabc78c01af11d68ac89c520151e8ff86e1529) | mateo-berri |
| 2026-12-01 | [bump: litellm-proxy-extras 0.4.123 -> 0.4.124, litellm-enterprise 0.1…](https://github.com/BerriAI/litellm/commit/00cff6aa9c11a8d31a10b0dcbc7c33b771f27359) | yuneng-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
