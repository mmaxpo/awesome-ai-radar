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
| ⭐ **Stars** | 64.1k |
| 🍴 **Forks** | 13.6k |
| 🐞 **Open issues + PRs** | [5.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.20](https://github.com/BerriAI/litellm/releases/tag/v1.108.20) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3207.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.20](https://github.com/BerriAI/litellm/releases/tag/v1.108.20) — 1.108.20 (LTS)
<sub>2026-11-27 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.19](https://github.com/BerriAI/litellm/releases/tag/v1.108.19) — 1.108.19 (LTS)
<sub>2026-11-26 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-dev.1) _(pre-release)_
<sub>2026-11-26 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-dev.1
> …

### [v1.108.18](https://github.com/BerriAI/litellm/releases/tag/v1.108.18) — 1.108.18 (LTS)
<sub>2026-11-26 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.109.5](https://github.com/BerriAI/litellm/releases/tag/v1.109.5)
<sub>2026-11-25 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.109.5
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [feat(gateway): send the response cost headers on a served call (#54963)](https://github.com/BerriAI/litellm/commit/ea7cac95ffbe107b416ecf2d3795eee339b5cd86) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): carry an end user's plain columns on its record and re…](https://github.com/BerriAI/litellm/commit/3261387b34b9ff475ab10c0a502f4c236f96d305) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): read a key's project natively and refuse its unserved …](https://github.com/BerriAI/litellm/commit/bbbfd8ea8163577def7ee2a49bf6b111318852fd) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): read a virtual key's owner natively and refuse its uns…](https://github.com/BerriAI/litellm/commit/30e6db9f57f290851b5f2c11cc6d52adbd59d8c9) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): read a team's metadata through the key's allowlist and…](https://github.com/BerriAI/litellm/commit/83233cc9b675ca9820a306c44d1979c81cffa3bd) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): carry a team's plain columns on its record and refuse …](https://github.com/BerriAI/litellm/commit/d26d06054ae5577239d1aa1f830d52ddacad3c38) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): read a key's team through auth-store (#54778)](https://github.com/BerriAI/litellm/commit/7c27f28da326a6373d5177879bc6bb44e76873fe) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): read the end user a body names and serve an unrestrict…](https://github.com/BerriAI/litellm/commit/eb8b8956e76f4db41ce127de1402cac23dc64bc0) | yujonglee-berri |
| 2026-11-28 | [fix(gateway): send a request that names an end user in metadata.user_…](https://github.com/BerriAI/litellm/commit/e7b494a7df401d184fecfa4f61af195e3df266ff) | yujonglee-berri |
| 2026-11-28 | [feat(gateway): serve budgeted keys on the Rust gateway (#54625)](https://github.com/BerriAI/litellm/commit/530a4454bb4babc4287a0ecc24f4750983d1ccd4) | maciej-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
