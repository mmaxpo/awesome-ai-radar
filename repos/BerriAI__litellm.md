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
| ⭐ **Stars** | 65.7k |
| 🍴 **Forks** | 14.4k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3841.9 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-rc.1
> …

### [v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0)
<sub>2026-12-22 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0
> …

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · 5d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(proxy): keep streams and per-chunk hooks working beside a guardra…](https://github.com/BerriAI/litellm/commit/4c2ff8f8033a3712457f8728dadd049ec4c731a8) | devin-ai-integration[bot] |
| 2026-12-24 | [feat(ui): create and edit roles from the Roles tab (#59969)](https://github.com/BerriAI/litellm/commit/4d16a9bf86d012af897db3c9bc5b89cf2bbfe68a) | shrey-berri |
| 2026-12-24 | [fix(proxy): cancel the provider batch when LiteLLM cannot save a new …](https://github.com/BerriAI/litellm/commit/cf0639b06654d47b432b871cc557a9dbd4b1bb79) | devin-ai-integration[bot] |
| 2026-12-24 | [fix(bedrock): send only valid adaptive thinking fields on profile ARN…](https://github.com/BerriAI/litellm/commit/f4d62b01cee30154063ae42a6239bc0ce6e78cba) | devin-ai-integration[bot] |
| 2026-12-24 | [feat(proxy): order the Codex model catalog by model_info.codex_priori…](https://github.com/BerriAI/litellm/commit/273119bca1e5c31b069359f745e41a28f7b7f57c) | azmi2409 |
| 2026-12-24 | [feat(ui): see and delete roles on the Roles tab (#59980)](https://github.com/BerriAI/litellm/commit/49917deeb079c20c346868627c63bee6b510b0f1) | shrey-berri |
| 2026-12-24 | [feat(ui): give and take roles on a user page (#59979)](https://github.com/BerriAI/litellm/commit/a57cedb4437881761605ce8679606148850c4051) | shrey-berri |
| 2026-12-24 | [feat(roles): let a proxy admin create, edit and delete roles (#59967)](https://github.com/BerriAI/litellm/commit/6a5abd67957afa47097a2bf48d73cf5a11f1fb3c) | shrey-berri |
| 2026-12-24 | [feat(roles): let a role change and delete MCP servers from the dashbo…](https://github.com/BerriAI/litellm/commit/2cde7cda9dad4a58959ce348e8cc811c22a3bd12) | shrey-berri |
| 2026-12-24 | [fix(cost): bill a fastest_response winner at the service tier it was …](https://github.com/BerriAI/litellm/commit/43c705d8dfe5dd508efddf725f6c130fd3bcd2d3) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
