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
| ⭐ **Stars** | 64.9k |
| 🍴 **Forks** | 14.0k |
| 🐞 **Open issues + PRs** | [6.2k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3424.1 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.4](https://github.com/BerriAI/litellm/releases/tag/v1.112.4)
<sub>2026-12-10 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.4
> …

### [v1.114.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.1) _(pre-release)_
<sub>2026-12-10 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-rc.1
> …

### [v1.113.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.1)
<sub>2026-12-09 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.1
> …

### [v1.108.29](https://github.com/BerriAI/litellm/releases/tag/v1.108.29) — 1.108.29 (LTS)
<sub>2026-12-09 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.28](https://github.com/BerriAI/litellm/releases/tag/v1.108.28) — 1.108.28 (LTS)
<sub>2026-12-08 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(proxy): reject unusable budget durations on the project and tag e…](https://github.com/BerriAI/litellm/commit/b35d7d4a8faf2b978a13894ba2c8829e9d1a3b69) | kerry-berri |
| 2026-12-10 | [perf(sdk): load the OpenAI Assistants SDK types on first use instead …](https://github.com/BerriAI/litellm/commit/1af8fa8861a0a049dbecd599172c494523be5f92) | kenneth-berri |
| 2026-12-10 | [fix(responses): bill reasoning deltas when a stream is cut or fails p…](https://github.com/BerriAI/litellm/commit/e897b517a286d67031294e9972bec1a5575fe27f) | kenneth-berri |
| 2026-12-10 | [fix(proxy): read the recorded batch cost from the logging object in t…](https://github.com/BerriAI/litellm/commit/1ea7c007e07ad5d8bb8eefeb70c68b089ed4b279) | kerry-berri |
| 2026-12-10 | [fix(messages): honor thinking_always_on for provider-prefixed passthr…](https://github.com/BerriAI/litellm/commit/b38dab18a3c9f6b45bc9bbfd8c90e95589956ad9) | kenneth-berri |
| 2026-12-10 | [fix(black_forest_labs): forward image_prompt on image generation (#57…](https://github.com/BerriAI/litellm/commit/9292e922090dba7f79bc1d61a5de16cbfa37329a) | kenneth-berri |
| 2026-12-10 | [feat(cost-map): add gemini/gemini-transcribe-1 and gemini/gemini-tran…](https://github.com/BerriAI/litellm/commit/f3b01eb29d62332440a9e8d610efd1be20f8f1ae) | devin-ai-integration[bot] |
| 2026-12-10 | [fix(batches): stop charging a paid raw batch to the model budget of a…](https://github.com/BerriAI/litellm/commit/8e76aa317f0f73e02595d21490e90c109fada963) | devin-ai-integration[bot] |
| 2026-12-10 | [fix(mcp): keep a prior OAuth scope advertised verbatim with a comma o…](https://github.com/BerriAI/litellm/commit/198ca097f3a1ece901df05d5f0da31edecafd682) | devin-ai-integration[bot] |
| 2026-12-10 | [fix(proxy): write the spend row for a /v1/messages stream when the ca…](https://github.com/BerriAI/litellm/commit/a5661257ce4621ce77be623c0502bd3603afdb30) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
