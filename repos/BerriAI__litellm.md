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
| 🍴 **Forks** | 14.0k |
| 🐞 **Open issues + PRs** | [6.3k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.3](https://github.com/BerriAI/litellm/releases/tag/v1.113.3) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3483.8 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.3](https://github.com/BerriAI/litellm/releases/tag/v1.113.3)
<sub>2026-12-12 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.3
> …

### [v1.112.5](https://github.com/BerriAI/litellm/releases/tag/v1.112.5)
<sub>2026-12-12 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.5
> …

### [v1.114.0-rc.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.3) _(pre-release)_
<sub>2026-12-12 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-rc.3
> …

### [v1.108.30](https://github.com/BerriAI/litellm/releases/tag/v1.108.30) — 1.108.30 (LTS)
<sub>2026-12-11 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.114.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.2) _(pre-release)_
<sub>2026-12-11 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-rc.2
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(cost): keep the response body out of the model-is-none cost error…](https://github.com/BerriAI/litellm/commit/2b36e1255a9d504b146e96ba1c53e06ccbb23505) | kenneth-berri |
| 2026-12-12 | [feat(ui): link the Artifacts library to its feedback discussion (#58347)](https://github.com/BerriAI/litellm/commit/8d61e37e1054780423b840f105015eb25d2578ed) | moe-berri |
| 2026-12-12 | [feat(proxy): pin Claude gateway sign-in to a configured default team …](https://github.com/BerriAI/litellm/commit/4993529d119514cdecf424e074d165887d473bf6) | mrinal-berri |
| 2026-12-12 | [test(integration): pass a ProxyLogging to the ledger in the spend loc…](https://github.com/BerriAI/litellm/commit/99257fa11aa3b77765a56d4dbd962a9cc0cd1301) | kerry-berri |
| 2026-12-12 | [fix(mistral): map embedding dimensions to output_dimension for codest…](https://github.com/BerriAI/litellm/commit/343ab6a568a4d18fea10dcbc9dceedcc00d31f91) | kenneth-berri |
| 2026-12-12 | [fix(anthropic): report recovered provider 400s in /v1/messages adapte…](https://github.com/BerriAI/litellm/commit/40c32f2beda306b48ad4dd592fa8f7e129a79102) | ryan-crabbe-berri |
| 2026-12-12 | [fix(vertex/gemini): report recovered provider 4xx errors on retry pat…](https://github.com/BerriAI/litellm/commit/c04ad6654b9de7483de34b64a4a55011a1d26a87) | ryan-crabbe-berri |
| 2026-12-12 | [fix(logging): report recovered 4xx in shared HTTP and OpenAI chat ret…](https://github.com/BerriAI/litellm/commit/ee71f9c6f57968cc60deceea4f6d5dd56737fba0) | ryan-crabbe-berri |
| 2026-12-12 | [fix(dashscope): send X-DashScope-Async only when creating a video (#5…](https://github.com/BerriAI/litellm/commit/6ba391b890fcb3cd23275d558b499dd410553c11) | kenneth-berri |
| 2026-12-12 | [fix(router): import redis lazily so Router() works without the proxy …](https://github.com/BerriAI/litellm/commit/78dd8a01f8c4dc70649e38b1325724e4da4eff8c) | Jelly-RayTian |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
