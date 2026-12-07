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
| 🐞 **Open issues + PRs** | [6.0k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.26](https://github.com/BerriAI/litellm/releases/tag/v1.108.26) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3329.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.2) _(pre-release)_
<sub>2026-12-05 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-dev.2
> …

### [v1.108.26](https://github.com/BerriAI/litellm/releases/tag/v1.108.26) — 1.108.26 (LTS)
<sub>2026-12-05 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2)
<sub>2026-12-04 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.2
> …

### [v1.108.25](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) — 1.108.25 (LTS)
<sub>2026-12-04 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.2) _(pre-release)_
<sub>2026-12-05 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-rc.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [feat(cost-map): add Fal Happy Wan text-to-video and image-to-video ro…](https://github.com/BerriAI/litellm/commit/dd2fdfc0ee0bf46acdf2024f6d70a6c23a7e4821) | devin-ai-integration[bot] |
| 2026-12-06 | [fix(cost): keep registered flat rates when scheduled tiers apply (#56…](https://github.com/BerriAI/litellm/commit/1b47d9144bc67f860599ef06f625506da8039ed3) | mateo-berri |
| 2026-12-06 | [feat(gateway): serve /v1/messages deployments that set model_info.mod…](https://github.com/BerriAI/litellm/commit/a5be9bf24c6311b980d77f6f9e2d21db74e661be) | yujonglee-berri |
| 2026-12-06 | [fix(cohere): send strict_tools instead of per-tool strict and drop to…](https://github.com/BerriAI/litellm/commit/061cdc75fa9dfcb52b0aa0cc304297193543886e) | mateo-berri |
| 2026-12-06 | [fix(bedrock): count bedrock/mantle models on Mantle in one request (#…](https://github.com/BerriAI/litellm/commit/096fa06a2d1be15bb1be0e80e648b7c093a00dd9) | mateo-berri |
| 2026-12-06 | [fix(bedrock): stream text, finish reason and usage for Bedrock Mistra…](https://github.com/BerriAI/litellm/commit/9ab2a1fce374eb20faf7ed5532df27e671e244d9) | devin-ai-integration[bot] |
| 2026-12-06 | [fix(token_counter): count OpenAI input_audio content blocks instead o…](https://github.com/BerriAI/litellm/commit/cde17abc12690913e4f064f6aa6340ee72ee0b60) | mateo-berri |
| 2026-12-06 | [fix(responses): reject bridged messages without a role (#56421)](https://github.com/BerriAI/litellm/commit/0b1cab258843958ba93fe62a28bde2894b8fec8f) | mateo-berri |
| 2026-12-06 | [fix(bedrock): send the OpenAI chat body to Invoke for Qwen3 and new M…](https://github.com/BerriAI/litellm/commit/8dd8ff096e51f3e0d427cc426350750bff544041) | devin-ai-integration[bot] |
| 2026-12-06 | [test(vertex_ai): speed up the batch json_schema memory tests and trac…](https://github.com/BerriAI/litellm/commit/c79f6589ce34f421223881699d98ecc325e5e52f) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
