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
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4022.4 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 1.108.36 (LTS)
<sub>2026-12-30 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) _(pre-release)_
<sub>2026-12-30 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.117.0-rc.1
> …

### [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0)
<sub>2026-12-29 · yesterday</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0
> …

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 6d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 6d ago</sub>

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
| 2026-12-31 | [fix(decisions): send a global drop_params to the next LiteLLM proxy o…](https://github.com/BerriAI/litellm/commit/ff6ab1459e9f186d937b48d61d1f89e096dea6cc) | devin-ai-integration[bot] |
| 2026-12-31 | [feat(roles): make role endpoints work for callers without a user (#62…](https://github.com/BerriAI/litellm/commit/c2753296094758e6b786e622aee1af71b1474fb3) | shrey-berri |
| 2026-12-31 | [feat(model-catalog): read the bedrock_supports_converse_tool_result_s…](https://github.com/BerriAI/litellm/commit/48f97d2e5d218698dea98998ac8526d8daf7ffde) | mateo-berri |
| 2026-12-31 | [feat(vscode-extension): sign in with SSO, connect the Copilot seat, r…](https://github.com/BerriAI/litellm/commit/33303ed7dcd356337870516f5e1d03de4a79dd5d) | devin-ai-integration[bot] |
| 2026-12-31 | [docs(fine-tuning): fix the create and cancel examples in the API refe…](https://github.com/BerriAI/litellm/commit/d23a3d36782aaabaa8eae63c24ed9e930f2cf47e) | devin-ai-integration[bot] |
| 2026-12-31 | [fix(spend-logs): stop the stored request body cleanup at the depth sa…](https://github.com/BerriAI/litellm/commit/acd5a1fd9f885f7dcb94cc861424c974877442f3) | mateo-berri |
| 2026-12-31 | [feat(model-catalog): read the xai_supports_none_reasoning_effort cost…](https://github.com/BerriAI/litellm/commit/f60eee684fe1d0bec492c7c3301ac09ae9971ec0) | mateo-berri |
| 2026-12-31 | [fix(aws_textract): answer 401 instead of 500 when OCR's AWS credentia…](https://github.com/BerriAI/litellm/commit/acde35177f45134cc77a254b2994f1e400bae493) | mateo-berri |
| 2026-12-31 | [fix(proxy): list a tool set providers accept on the hosted admin MCP …](https://github.com/BerriAI/litellm/commit/1cd52e32f7a42eddf8d83a0940c0e25341154d36) | mateo-berri |
| 2026-12-31 | [fix(sandbox): build the code execution result model on Python 3.14 (#…](https://github.com/BerriAI/litellm/commit/408f6fc68884b66a3ae92a8e39b94c03593dc99b) | devin-ai-integration[bot] |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
