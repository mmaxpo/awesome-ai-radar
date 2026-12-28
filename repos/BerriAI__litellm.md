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
| ⭐ **Stars** | 66.3k |
| 🍴 **Forks** | 14.5k |
| 🐞 **Open issues + PRs** | [6.6k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3892.4 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 3d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · 4d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · 5d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · 5d ago</sub>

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
| 2026-12-28 | [feat(prometheus): add litellm_event_loop_lag_seconds gauge for each w…](https://github.com/BerriAI/litellm/commit/ec332dc6cdfe70205150374e53469107115573d6) | yucheng-berri |
| 2026-12-28 | [feat(cost-map): add Fireworks GLM 5.4 Spot serverless row (#62048)](https://github.com/BerriAI/litellm/commit/281d7d6076c43b402a732044acd56df3c8bd8a52) | devin-ai-integration[bot] |
| 2026-12-28 | [fix(model_armor): make logging_only scan what pre_call and post_call …](https://github.com/BerriAI/litellm/commit/ac2f4990faf0deb1fd4a5a3b9ec1920d68b470b5) | yucheng-berri |
| 2026-12-28 | [fix(router): report a streamed fallback as successful or failed when …](https://github.com/BerriAI/litellm/commit/fc4b25fcb0d47a21af81e81528c75eb3e5e875d2) | yucheng-berri |
| 2026-12-28 | [fix(proxy): removing the last allowed IP lets every address back in (…](https://github.com/BerriAI/litellm/commit/ab4392e26b2041f688526c4e0a1d152d2e446532) | yucheng-berri |
| 2026-12-28 | [fix(cost-map): raise together_ai DeepSeek-V4.1-Flash-1214-spot to Tog…](https://github.com/BerriAI/litellm/commit/4a4cab0f7208aea1fc55b2d0c9475962a42af02a) | devin-ai-integration[bot] |
| 2026-12-28 | [feat(ui): filter the discovered agents list and mark agents that are …](https://github.com/BerriAI/litellm/commit/76997d2f1a1ff67a094b602d0d75670b2483eacd) | shrey-berri |
| 2026-12-28 | [feat(ui): move discovery cloud accounts into a panel and name failed …](https://github.com/BerriAI/litellm/commit/c341f1cebc1da858ee12fce3831cb62a7ddd34b6) | shrey-berri |
| 2026-12-28 | [fix(proxy): check the session budget of the session a call is charged…](https://github.com/BerriAI/litellm/commit/f9535a99a8a50f3517ea3377a0f22c35e1aafab0) | kenneth-berri |
| 2026-12-28 | [refactor(roles): simplify the permissions, roles and toolset picker s…](https://github.com/BerriAI/litellm/commit/2d3218e41a111426d61db8b1588b035cd07204d0) | shrey-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
