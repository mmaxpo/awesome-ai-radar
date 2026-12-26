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
| ⭐ **Stars** | 66.2k |
| 🍴 **Forks** | 14.4k |
| 🐞 **Open issues + PRs** | [6.5k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3888.3 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · 3d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · 3d ago</sub>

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
| 2026-12-26 | [fix(nebius): keep uncatalogued models working with drop_params and an…](https://github.com/BerriAI/litellm/commit/4019924ae59f1be812216fd3bb60117639f4e3e5) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(gemini): return the song again for image detail original on Lyria…](https://github.com/BerriAI/litellm/commit/295a1f19eb87dce950aa611153636f5eac16f797) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(router): run the context window fallback when a streamed /v1/mess…](https://github.com/BerriAI/litellm/commit/4f4e55df00d2647082044235cbc586b264415727) | ryan-crabbe-berri |
| 2026-12-26 | [fix(bedrock): keep tool_choice for functions in additional_tools when…](https://github.com/BerriAI/litellm/commit/ba36c1648910a1d6bbd32960a0f79738d892084a) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(router): keep team-model affinity after admin failover and in mix…](https://github.com/BerriAI/litellm/commit/cd26e3ef3343821f35da96e68d0d5fb3e0340ddf) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(router): send traffic to a timed-out deployment again after the l…](https://github.com/BerriAI/litellm/commit/7533b3e47582231f28ba2d16f6b0dcbe001bca43) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(proxy): LDAP dry run lists disabled users past the 200 per-run li…](https://github.com/BerriAI/litellm/commit/5ef4a221469d2b07a1bfc8161ff224a683b44bb9) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(proxy): check pass-through prompts when a User-Agent tag picks th…](https://github.com/BerriAI/litellm/commit/4aa217e5f3b6ec2a1c9c872ed4a3f1eab9fa9028) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(ui): wrap long authors in the agent change request list (#61771)](https://github.com/BerriAI/litellm/commit/eb6942fb90c7785ea00d9ab0d75663da139123b3) | devin-ai-integration[bot] |
| 2026-12-26 | [fix(bedrock): route India OpenAI inference profiles named by ARN to C…](https://github.com/BerriAI/litellm/commit/3edfcaafce9f032076a2c22040e052fd3594504e) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
