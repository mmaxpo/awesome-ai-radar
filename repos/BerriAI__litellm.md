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
| ⭐ **Stars** | 64.5k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [5.9k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3329.4 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2)
<sub>2026-12-04 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.2
> …

### [v1.108.25](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) — 1.108.25 (LTS)
<sub>2026-12-04 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.2) _(pre-release)_
<sub>2026-12-05 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-rc.2
> …

### [v1.114.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-dev.1) _(pre-release)_
<sub>2026-12-04 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0-dev.1
> …

### [v1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) — 1.108.24 (LTS)
<sub>2026-12-03 · yesterday</sub>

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
| 2026-12-05 | [test(unit): run unit tests in UTC on every host (#56185)](https://github.com/BerriAI/litellm/commit/a3719d7207516ef8c9244697745f51430bde4f1c) | mateo-berri |
| 2026-12-05 | [test(e2e): read LangSmith runs back through the v2 API (#55905)](https://github.com/BerriAI/litellm/commit/8a9378c2b6d927d3133fcdc716939b4ee6cddd07) | mateo-berri |
| 2026-12-05 | [perf(lens): cache user privacy decisions before exporting telemetry (…](https://github.com/BerriAI/litellm/commit/b31cd71b99d4a8c7f8fe12fc10ea0480278dbcae) | moe-berri |
| 2026-12-05 | [fix(backend): serve the LiteLLM Wrapped summary (#56436)](https://github.com/BerriAI/litellm/commit/aaee9a0f4d9601c50e796d7221f95af1f9146f7a) | moe-berri |
| 2026-12-05 | [style(agents): wrap lines over 120 chars from okta binding writes (#5…](https://github.com/BerriAI/litellm/commit/6c172dc05d67ad4686f0922710e2a15a8b71c6c2) | shrey-berri |
| 2026-12-05 | [test(responses): name the socket that missed the session-limit close …](https://github.com/BerriAI/litellm/commit/e73015c19be7207d26632b817f58b30c99af63c2) | devin-ai-integration[bot] |
| 2026-12-05 | [perf(agents): short negative cache for unbound agent clients (#53451)](https://github.com/BerriAI/litellm/commit/45cabcaa4ecb6b613ec6144979d098d0c61af5e8) | shrey-berri |
| 2026-12-05 | [feat(search): add Seltz as a search provider (#55925)](https://github.com/BerriAI/litellm/commit/809e51e09b1907d96e2ea2a1edc93ceb563f6f70) | mateo-berri |
| 2026-12-05 | [fix(token_counter): stop counting Gemini thought signatures in tool_c…](https://github.com/BerriAI/litellm/commit/70fdb5bc2f43aec5d602eb4aead1b1e342bed484) | ryan-crabbe-berri |
| 2026-12-05 | [fix(router): count embedding pre-call tokens without chat framing (#5…](https://github.com/BerriAI/litellm/commit/ff12c9b3d56160740249c353ad3c9c82c32b2c04) | ryan-crabbe-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
