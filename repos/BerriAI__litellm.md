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
| ⭐ **Stars** | 65.0k |
| 🍴 **Forks** | 14.1k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3515.1 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4)
<sub>2026-12-13 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.4
> …

### [v1.108.31](https://github.com/BerriAI/litellm/releases/tag/v1.108.31) — 1.108.31 (LTS)
<sub>2026-12-13 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.6](https://github.com/BerriAI/litellm/releases/tag/v1.112.6)
<sub>2026-12-13 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.6
> …

### [v1.115.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-dev.2) _(pre-release)_
<sub>2026-12-13 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-dev.2
> …

### [v1.113.3](https://github.com/BerriAI/litellm/releases/tag/v1.113.3)
<sub>2026-12-12 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.3
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(bedrock): separate a converted mid-conversation system note from …](https://github.com/BerriAI/litellm/commit/0b7ca7929e008fb960e647e0bcea6645ff7112d5) | kerry-berri |
| 2026-12-14 | [fix(mcp): reject missing OAuth state cookie before decrypting handle …](https://github.com/BerriAI/litellm/commit/356f3978ddde1faa931bf9b72d8fb5b4e9c57243) | hirthickraj2015 |
| 2026-12-14 | [fix(a2a): report the A2A task state on the OTel request span (#58345)](https://github.com/BerriAI/litellm/commit/d46c1b58970422f37b24f4967cdabaa7129117e4) | kenneth-berri |
| 2026-12-14 | [fix(proxy): count charged failure rows in Prometheus spend and the sp…](https://github.com/BerriAI/litellm/commit/d99716a805e0add3bfd872e85dc79843245e629d) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(proxy): log the route's call type on failed assistants, files, ba…](https://github.com/BerriAI/litellm/commit/fbcea6ced91efcb0736f98cb406af38cb371feb8) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(logging): log OpenAI input_audio data as a size placeholder (#58443)](https://github.com/BerriAI/litellm/commit/2c912245a15881e3a1bb5ccf7dc0643a11459747) | yucheng-berri |
| 2026-12-14 | [fix(router): stop sync Router.completion retrying and falling back pa…](https://github.com/BerriAI/litellm/commit/2ac81c286ca6a8ef986edaa5c884654ad22a8ace) | devin-ai-integration[bot] |
| 2026-12-14 | [feat(terraform): add litellm_team server_metadata and PATCH metadata …](https://github.com/BerriAI/litellm/commit/4ab3f8c0ae4c53a51fc22a5e8d6913f6148a4721) | yassin-berriai |
| 2026-12-14 | [fix(gemini): send parallel tool results in the order of their calls (…](https://github.com/BerriAI/litellm/commit/f55ff959db36e3c9ca5e5bfe09fee5cb3e495f54) | kenneth-berri |
| 2026-12-14 | [fix(ui): show web search calls in request logs (#58595)](https://github.com/BerriAI/litellm/commit/94efb52f2be5c14d06d767fc1a265798bcf6e533) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
