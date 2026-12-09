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
| ⭐ **Stars** | 64.8k |
| 🍴 **Forks** | 13.9k |
| 🐞 **Open issues + PRs** | [6.2k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.28](https://github.com/BerriAI/litellm/releases/tag/v1.108.28) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3406.9 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.28](https://github.com/BerriAI/litellm/releases/tag/v1.108.28) — 1.108.28 (LTS)
<sub>2026-12-08 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0](https://github.com/BerriAI/litellm/releases/tag/v1.113.0)
<sub>2026-12-08 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0
> …

### [v1.108.27](https://github.com/BerriAI/litellm/releases/tag/v1.108.27) — 1.108.27 (LTS)
<sub>2026-12-07 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.3](https://github.com/BerriAI/litellm/releases/tag/v1.112.3)
<sub>2026-12-07 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.3
> …

### [v1.114.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.2) _(pre-release)_
<sub>2026-12-05 · 3d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-dev.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [fix(recraft): forward strength, negative_prompt, and style_id on imag…](https://github.com/BerriAI/litellm/commit/4be8e255273b7d772bcdf29a1ea4c5798a4a4ec0) | kenneth-berri |
| 2026-12-09 | [fix(router): pin a configured fallback dict target to its _target_ord…](https://github.com/BerriAI/litellm/commit/eae358aae6b73af4bd0ff8a455284a0e66554c0e) | kerry-berri |
| 2026-12-09 | [refactor(cost): resolve the cost request in one function (#57383)](https://github.com/BerriAI/litellm/commit/9529f8f408da1b0009f9e208dadcbcb5f2d5473f) | kerry-berri |
| 2026-12-09 | [fix(cost): price a /v1/messages retry or fallback as the deployment i…](https://github.com/BerriAI/litellm/commit/8fcfcae91429ba6caf40b6d82fe3bf0c55003b72) | maciej-berri |
| 2026-12-09 | [refactor(batches): keep the recorded batch cost out of callback metad…](https://github.com/BerriAI/litellm/commit/67fd84eff5b7830f4f55060e161a3850ed825217) | kenneth-berri |
| 2026-12-09 | [refactor(cost): split cost_per_token into named steps (#57375)](https://github.com/BerriAI/litellm/commit/a886485806c14750f7ddc63b569c1bd6e08e2534) | kerry-berri |
| 2026-12-09 | [fix(gateway): bill input and cache tokens on /v1/messages streams who…](https://github.com/BerriAI/litellm/commit/bc23c46729f34615fce9218dc35833d65716172c) | devin-ai-integration[bot] |
| 2026-12-09 | [fix(stability): send the selected SD3 model to Stability (#57522)](https://github.com/BerriAI/litellm/commit/2468cbc708f6eb88028128b2c0ffa4e78df71770) | kenneth-berri |
| 2026-12-09 | [fix(logging): reuse the registered dynamic_rate_limiter_v3 when a loo…](https://github.com/BerriAI/litellm/commit/31af76a3c1a2121c920475de8610aab65dfc06e9) | kenneth-berri |
| 2026-12-09 | [fix(a2a): use the A2A agent timeout for a2a/ chat completions when no…](https://github.com/BerriAI/litellm/commit/0196c6b5aded10df5919fe364d85856b092a6bda) | kenneth-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
