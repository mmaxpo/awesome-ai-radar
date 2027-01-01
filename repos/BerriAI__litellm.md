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
| ⭐ **Stars** | 66.5k |
| 🍴 **Forks** | 14.6k |
| 🐞 **Open issues + PRs** | [6.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4021.7 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 1.108.36 (LTS)
<sub>2026-12-30 · 2d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) _(pre-release)_
<sub>2026-12-30 · 2d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.117.0-rc.1
> …

### [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0)
<sub>2026-12-29 · 2d ago</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0
> …

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 7d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 7d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(mcp): replace catalog entries that pointed at unpublished package…](https://github.com/BerriAI/litellm/commit/3a9adf2d93c410b4872e6293d731121d0e5ae83b) | ishaan-j-berri |
| 2027-01-01 | [fix(proxy): keep sign-in redirects relative when PROXY_BASE_URL is em…](https://github.com/BerriAI/litellm/commit/15f44ec78d1b616068d5a53d8747ee2e95e2312a) | mateo-berri |
| 2027-01-01 | [fix(router): deliver a refused streamed web search instead of falling…](https://github.com/BerriAI/litellm/commit/ac1c4cd599aa3d819c5ca8a9ad2b405e84334e35) | devin-ai-integration[bot] |
| 2027-01-01 | [fix(azure_ai): accept the sampling params a gpt-5 base_model offers o…](https://github.com/BerriAI/litellm/commit/ea4972736fac36fbafa0da831d45bce34ae81cb1) | mateo-berri |
| 2027-01-01 | [fix(sso): resume a signed-in browser's return_to without an identity …](https://github.com/BerriAI/litellm/commit/85374694d973853d61c22c1a624fbc063a31f961) | ishaan-j-berri |
| 2027-01-01 | [fix(router): answer agent text completions once on Hyperbolic, W&B an…](https://github.com/BerriAI/litellm/commit/478ea068cb8f76638dd454ae6c33044add500e98) | mateo-berri |
| 2027-01-01 | [fix(cli): let lite models add and update take os.environ/NAME for a t…](https://github.com/BerriAI/litellm/commit/a9b467c929f557e4bb41f5a4f110bce6c7fd164b) | mateo-berri |
| 2027-01-01 | [fix(proxy): show model details for keys limited to a team-scoped wild…](https://github.com/BerriAI/litellm/commit/42d0a4d3e58cd6a954263144f1c7c6c6d3094713) | mateo-berri |
| 2027-01-01 | [fix(websearch_interception): cache the fallback's streamed answer aft…](https://github.com/BerriAI/litellm/commit/2f9eaa8ea98342ac52f708caf594d76e7a1f5b68) | mateo-berri |
| 2027-01-01 | [fix(router): send agent text completions, fallbacks and agent pairs t…](https://github.com/BerriAI/litellm/commit/409e681fd863bc31af7bf8e43ca88e0f03166116) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
