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
| ⭐ **Stars** | 66.4k |
| 🍴 **Forks** | 14.6k |
| 🐞 **Open issues + PRs** | [6.5k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3972.9 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) — 1.108.36 (LTS)
<sub>2026-12-30 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) _(pre-release)_
<sub>2026-12-30 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.117.0-rc.1
> …

### [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0)
<sub>2026-12-29 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.116.0
> …

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 5d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 5d ago</sub>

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
| 2026-12-30 | [fix(mcp): skip the response cache on a keyed request's chat and Respo…](https://github.com/BerriAI/litellm/commit/b0839b672f956a325d9a46f58957daa446210592) | mateo-berri |
| 2026-12-30 | [fix(auth): answer 403 when a team-less caller's access group only rea…](https://github.com/BerriAI/litellm/commit/6ee2e68b81327afe7fb57b70c0b1789f1f677c70) | devin-ai-integration[bot] |
| 2026-12-30 | [fix(responses): stop a non-string user from failing streamed bridge t…](https://github.com/BerriAI/litellm/commit/6cddf1707336aeb7e58b507ef28242d807a17547) | mateo-berri |
| 2026-12-30 | [feat(guardrails): add Ed25519 JWKS support and A2A signing groundwork…](https://github.com/BerriAI/litellm/commit/bd264cca9cf2a74efc241ed8660ac3d93ba6d1d2) | hirthickraj2015 |
| 2026-12-30 | [fix(bedrock): leave the external id out of the web identity STS login…](https://github.com/BerriAI/litellm/commit/d5b40dede2aee920ecbbc8648f2a7ecc1d3eafd1) | mateo-berri |
| 2026-12-30 | [fix(router): keep a deployment's own AWS credentials when a request s…](https://github.com/BerriAI/litellm/commit/704edef7333cdc3cc6298f0a159c9cd65e59e482) | mateo-berri |
| 2026-12-30 | [feat(model-catalog): read the _latency_optimized price fields so rows…](https://github.com/BerriAI/litellm/commit/56e6fe30d36feb95ac5465df74d5c5ac2a7954ce) | mateo-berri |
| 2026-12-30 | [docs(agents): fix the root cause of a bug instead of patching around …](https://github.com/BerriAI/litellm/commit/7718a149580b865a30c2139d6850aea58e3634f1) | mateo-berri |
| 2026-12-30 | [fix(proxy): drop client-sent callback credentials on the queue route …](https://github.com/BerriAI/litellm/commit/848c60a284a94abbb0c4f32938c521f1f18ec71a) | mateo-berri |
| 2026-12-30 | [fix(bedrock): honor an explicit aws_session_name when aws_role_name i…](https://github.com/BerriAI/litellm/commit/4524e64c559ab472402e092f8ad182f6c3e838d2) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
