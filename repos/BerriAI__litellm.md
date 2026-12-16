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
| ⭐ **Stars** | 65.1k |
| 🍴 **Forks** | 14.1k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.5](https://github.com/BerriAI/litellm/releases/tag/v1.113.5) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3579.5 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.5](https://github.com/BerriAI/litellm/releases/tag/v1.113.5)
<sub>2026-12-15 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.5
> …

### [v1.112.7](https://github.com/BerriAI/litellm/releases/tag/v1.112.7)
<sub>2026-12-15 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.7
> …

### [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4)
<sub>2026-12-13 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.4
> …

### [v1.108.31](https://github.com/BerriAI/litellm/releases/tag/v1.108.31) — 1.108.31 (LTS)
<sub>2026-12-13 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.6](https://github.com/BerriAI/litellm/releases/tag/v1.112.6)
<sub>2026-12-13 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.6
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [feat(cost-map): add databricks/databricks-deepseek-v4-1-flash-1214 (#…](https://github.com/BerriAI/litellm/commit/916e7e142d0e60fd249bb3fce6cb09efb662dd99) | devin-ai-integration[bot] |
| 2026-12-16 | [feat(cost-map): add Replicate kwaivgi/kling-v4.5-preview row (#58985)](https://github.com/BerriAI/litellm/commit/e13ed52bec592a666f4964cbbc4b14962806155d) | devin-ai-integration[bot] |
| 2026-12-16 | [fix(cost-map): lower Fal Kling 4.5 Preview 480p Draft Mode rate to $0…](https://github.com/BerriAI/litellm/commit/30970869ff1e723c8cf7196547a03c835b582cdc) | devin-ai-integration[bot] |
| 2026-12-16 | [feat(cost-map): add github_copilot/kimi-k3.1-pro and move the kimi-k3…](https://github.com/BerriAI/litellm/commit/63cee9def95eaa7c22ea17d290c44dfb99569679) | devin-ai-integration[bot] |
| 2026-12-16 | [fix(interactions): report the call's cost on the final streamed inter…](https://github.com/BerriAI/litellm/commit/5ce8dc9da67b679517c54b50554ddfb8f8dc5284) | kerry-berri |
| 2026-12-16 | [test(integration): expect reasoning.summary on bridged Responses echo…](https://github.com/BerriAI/litellm/commit/bb7041ed52dc67f7e0f54013c922ffaab6bc3ce3) | kerry-berri |
| 2026-12-16 | [test(integration): send the gate's backend name cell to a backend onl…](https://github.com/BerriAI/litellm/commit/c2177f24a1e3dbbccaa241df6d907678cbdf61c4) | mateo-berri |
| 2026-12-16 | [fix(ui): let admins email a new, usable key to its owner from Create …](https://github.com/BerriAI/litellm/commit/74b523b9af7c203b74686b3f8d8032696618db3b) | kenneth-berri |
| 2026-12-16 | [fix(proxy): backport access and configuration fixes to main (#58931)](https://github.com/BerriAI/litellm/commit/4c495ebe738d3458bccf63255f60937eacd22fd6) | shrey-berri |
| 2026-12-15 | [fix(ui): expand organization access groups and wildcards in team Mode…](https://github.com/BerriAI/litellm/commit/bc0bdbf534e8a9088e6411539ffdaf39f1599602) | asmaa-berriai |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
