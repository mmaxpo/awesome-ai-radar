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
| ⭐ **Stars** | 65.9k |
| 🍴 **Forks** | 14.4k |
| 🐞 **Open issues + PRs** | [6.5k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3872.2 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-rc.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(model_info): charge direct Ollama and Hugging Face price edits an…](https://github.com/BerriAI/litellm/commit/118a5eb392dad5670113b4f76bb6c0226f1cbe88) | devin-ai-integration[bot] |
| 2026-12-25 | [fix(ui): apply relative nginx paths and accept nginx commands when an…](https://github.com/BerriAI/litellm/commit/39dd557eb1f830da2514d3ab02e0466fb4157d15) | devin-ai-integration[bot] |
| 2026-12-25 | [fix(langsmith): keep one malformed caller run id or name from losing …](https://github.com/BerriAI/litellm/commit/4a52123f99da25845a1315dbc2d1f4c0b390aba4) | devin-ai-integration[bot] |
| 2026-12-25 | [fix(responses): check managed file access and map file ids on every R…](https://github.com/BerriAI/litellm/commit/acccfe9d4ab6948a9baf0b9c3a24b0c705a9645a) | mateo-berri |
| 2026-12-25 | [fix(cost): bill a 1-hour cache write the row has no price for at twic…](https://github.com/BerriAI/litellm/commit/083700bdf13c5a537965bf595d366d72985c4c69) | mateo-berri |
| 2026-12-25 | [fix(bedrock): estimate usage when a Converse stream reports 0/0 token…](https://github.com/BerriAI/litellm/commit/90f2c7728527dc5e256e488656f9f8a2a1030a39) | mateo-berri |
| 2026-12-25 | [fix(anthropic): drop a follow-up's thinking blocks on targets that ch…](https://github.com/BerriAI/litellm/commit/9fa7cacc6f08d143f7f68e496adf685b9e6a493d) | chopratejas |
| 2026-12-25 | [test(mcp): give the admin MCP worker-kill test a 60 second client tim…](https://github.com/BerriAI/litellm/commit/805dce98ce2964e20b5ac6d7786baac4b948a494) | tin-berri |
| 2026-12-25 | [fix(databricks): bill Claude 1-hour cache writes at the 1-hour rate o…](https://github.com/BerriAI/litellm/commit/b16e2ea12ce5b8954ca887cff66f7fab83ffff25) | mateo-berri |
| 2026-12-25 | [fix(responses): stream a cut message's output_item.done as incomplete…](https://github.com/BerriAI/litellm/commit/93e2df9d18ef3bf1466c883ced1a7ce566252a12) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
