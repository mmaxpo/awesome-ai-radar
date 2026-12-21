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
| 🍴 **Forks** | 14.3k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3707.0 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)
<sub>2026-12-19 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.2
> …

### [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) _(pre-release)_
<sub>2026-12-18 · 3d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0-dev.1
> …

### [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) _(pre-release)_
<sub>2026-12-18 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.2
> …

### [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1)
<sub>2026-12-18 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.1
> …

### [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9)
<sub>2026-12-18 · 3d ago</sub>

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
| 2026-12-21 | [fix(cost-map): add Google Search grounding price to gemini/gemini-liv…](https://github.com/BerriAI/litellm/commit/985e8504153499d75cd1471405c24eb947c64166) | devin-ai-integration[bot] |
| 2026-12-21 | [fix(vertex_ai): map batch startTime, endTime, and completionStats to …](https://github.com/BerriAI/litellm/commit/ac4ced3216def44742aae650f4cbbdab70a8b4a6) | asmaa-berriai |
| 2026-12-21 | [feat(cost-map): add fal_ai TBC Mischief 1 and Mischief 2 image-to-vid…](https://github.com/BerriAI/litellm/commit/18414b517f4a120286cfdb5699a80882031db6ab) | devin-ai-integration[bot] |
| 2026-12-21 | [fix(auth): route groups never grant a fine-tuning job read by provide…](https://github.com/BerriAI/litellm/commit/c88f817e5b1b7d5bfa7cfb1a1c6a36c134dcf4d9) | mateo-berri |
| 2026-12-21 | [fix(mcp): sign tools/list when a policy scoped to one MCP tool enable…](https://github.com/BerriAI/litellm/commit/10188bd6ccd49c199400dd36f985b48aaccac2af) | mateo-berri |
| 2026-12-20 | [fix(databricks): stop replaying assistant reasoning to Grok endpoints…](https://github.com/BerriAI/litellm/commit/8ef5ff99c2546696c516e9cda0904479d6408040) | mateo-berri |
| 2026-12-20 | [fix(ui): show the user's own budget on the Usage spend card again (#5…](https://github.com/BerriAI/litellm/commit/4c75f7250ebf770fa59aae76b305a0d123763f37) | mateo-berri |
| 2026-12-20 | [fix(router): let a set cache read rate stand in for its threshold and…](https://github.com/BerriAI/litellm/commit/50343998bf8687a9f0b1d3987c7f5f636a6aa9f5) | mateo-berri |
| 2026-12-20 | [fix(databricks): keep the text message item next to the image items (…](https://github.com/BerriAI/litellm/commit/8f941e6cecb6445fef0b23277c897536da6b05ae) | mateo-berri |
| 2026-12-20 | [fix(guardrails): keep folded stream scans billable when the request f…](https://github.com/BerriAI/litellm/commit/08f9ede75406e199eb9208fad60cd43b65d9d00d) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
