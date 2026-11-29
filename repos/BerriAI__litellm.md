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
| ⭐ **Stars** | 64.1k |
| 🍴 **Forks** | 13.7k |
| 🐞 **Open issues + PRs** | [5.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 81% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1) — 2026-11-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3228.6 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.0-rc.2) _(pre-release)_
<sub>2026-11-29 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.0-rc.2
> …

### [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1)
<sub>2026-11-29 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.111.1
> …

### [v1.108.21](https://github.com/BerriAI/litellm/releases/tag/v1.108.21) — 1.108.21 (LTS)
<sub>2026-11-28 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-dev.2) _(pre-release)_
<sub>2026-11-28 · today</sub>

> **Verify Docker Image Signature**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-dev.2
> …

### [v1.108.20](https://github.com/BerriAI/litellm/releases/tag/v1.108.20) — 1.108.20 (LTS)
<sub>2026-11-27 · yesterday</sub>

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
| 2026-11-29 | [feat(gateway): sign a JWT's user in natively, once the request is ser…](https://github.com/BerriAI/litellm/commit/6d8c2e009e512c0932b6577f0fa4dcbaff4528be) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): serve a JWT caller that holds a team or a user nativel…](https://github.com/BerriAI/litellm/commit/66157739bcba81e35de46965d0a220ea375e8b5f) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): answer a JWT's user with its team membership natively …](https://github.com/BerriAI/litellm/commit/5d36be657597700997f452add9444ecd4fedda66) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): answer whether a JWT's team may call a model from the …](https://github.com/BerriAI/litellm/commit/6f4b7330d85a44383cc52e3b7def73d9f6b5fb72) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): read a JWT's body before authenticating it, so the aut…](https://github.com/BerriAI/litellm/commit/02f39dd2241b4450d61f4dc097eda1837a1d8075) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): read a JWT's team, membership and user through auth-st…](https://github.com/BerriAI/litellm/commit/a95077f3ba35c05aead4bf42bb7c3cf34e8273c6) | yujonglee-berri |
| 2026-11-29 | [feat(auth): decline a JWT decision that reads a model the host has no…](https://github.com/BerriAI/litellm/commit/050b64596118dffc506c4380f000c1a29e0faebf) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): let a JWT's x-litellm-team-id reach the auth core (#54…](https://github.com/BerriAI/litellm/commit/f372c68b96e22f01245c664dcf835eb38079fbac) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): wire read-only JWT-to-key mapping (Via::MappedJwt) ove…](https://github.com/BerriAI/litellm/commit/eabae0374ef7b818bd0f83a092c84239a30a6772) | yujonglee-berri |
| 2026-11-29 | [feat(gateway): add native JWT JWKS/OIDC IO, document cache, and Crede…](https://github.com/BerriAI/litellm/commit/1c1295148ddbff00ec8865427f617f19faadd195) | yujonglee-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
