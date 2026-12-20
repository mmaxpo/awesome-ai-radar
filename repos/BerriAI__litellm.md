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
| ⭐ **Stars** | 65.4k |
| 🍴 **Forks** | 14.2k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3704.3 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · 2d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

### [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) _(pre-release)_
<sub>2026-12-18 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.2
> …

### [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1)
<sub>2026-12-18 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.1
> …

### [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9)
<sub>2026-12-18 · 2d ago</sub>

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
| 2026-12-20 | [feat(proxy): search memory by content and add native MCP tools (#59860)](https://github.com/BerriAI/litellm/commit/92e8285a7e92fdfb300419b406d6c397b00ceebd) | moe-berri |
| 2026-12-20 | [feat(decisions): add Articul8 Bivia provider (dec-1) (#57962)](https://github.com/BerriAI/litellm/commit/c5c31c528f0072d0fe29edadb8787780a028516a) | srmeda |
| 2026-12-20 | [fix(messages): honor supports_adaptive_thinking on native /v1/message…](https://github.com/BerriAI/litellm/commit/3e199ec86145a86df104986c549399fd1409ee04) | jesus-berri |
| 2026-12-20 | [test(integration): expect a team member granted /key/delete to delete…](https://github.com/BerriAI/litellm/commit/35cdf1251fd25a6d40a9da1f7651eae14fdc390e) | kerry-berri |
| 2026-12-19 | [fix(bedrock): send every output of a tool call under one toolResult b…](https://github.com/BerriAI/litellm/commit/c74f24f24054f8aa30b4c07a9cb53189f66ecea9) | kenneth-berri |
| 2026-12-19 | [perf(router): scan the model price list once per model list build or …](https://github.com/BerriAI/litellm/commit/a1b4fcac69053008b0a4e123207ec93efb99e9fd) | kenneth-berri |
| 2026-12-19 | [feat(cost-map): add fireworks_ai GLM 5.3 Flash Ultra-fast router (#60…](https://github.com/BerriAI/litellm/commit/c7c1ab48c877d9d208136413424ef7b34d7d4d25) | devin-ai-integration[bot] |
| 2026-12-19 | [fix(proxy): honor the team /key/delete member permission on /key/dele…](https://github.com/BerriAI/litellm/commit/2d8235660f77c5f6f8d283f689b667bed5c7f61a) | kenneth-berri |
| 2026-12-19 | [fix(responses): return 400 for Responses operations a provider cannot…](https://github.com/BerriAI/litellm/commit/ebeeb5f4d2c583f949e82f02a14cda8575ba5a75) | kenneth-berri |
| 2026-12-19 | [feat(artifacts): add threaded comments to the reader and agent tools …](https://github.com/BerriAI/litellm/commit/6e3a533f30e0e58882dc79c69c78ad29ef4f70ec) | moe-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
