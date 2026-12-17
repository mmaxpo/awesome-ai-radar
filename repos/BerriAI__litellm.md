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
| ⭐ **Stars** | 65.2k |
| 🍴 **Forks** | 14.2k |
| 🐞 **Open issues + PRs** | [6.4k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.113.6](https://github.com/BerriAI/litellm/releases/tag/v1.113.6) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3621.4 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.113.6](https://github.com/BerriAI/litellm/releases/tag/v1.113.6)
<sub>2026-12-17 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.6
> …

### [v1.112.8](https://github.com/BerriAI/litellm/releases/tag/v1.112.8)
<sub>2026-12-17 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.8
> …

### [v1.115.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.1) _(pre-release)_
<sub>2026-12-16 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.0-rc.1
> …

### [v1.108.32](https://github.com/BerriAI/litellm/releases/tag/v1.108.32) — 1.108.32 (LTS)
<sub>2026-12-16 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.114.0](https://github.com/BerriAI/litellm/releases/tag/v1.114.0)
<sub>2026-12-16 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.0
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [feat(cost-map): add TypeSafe AI Jev 1.16.0 on Databricks Unity Gatewa…](https://github.com/BerriAI/litellm/commit/533ae6b095701d91d17b96f4724728146e4f5756) | devin-ai-integration[bot] |
| 2026-12-17 | [feat(skills): refresh cached Skills Hub skills from their sources on …](https://github.com/BerriAI/litellm/commit/6b8efa28318031ffc704d1f90df0aefaede244fe) | ryan-crabbe-berri |
| 2026-12-17 | [fix(google_genai): return the response cost header on unary bridged g…](https://github.com/BerriAI/litellm/commit/57d96b4009ee406383d27e849ae4ba53454ddefd) | kerry-berri |
| 2026-12-17 | [test(mcp): verify Atlassian Jira reads and tool pagination (#59045)](https://github.com/BerriAI/litellm/commit/9252face292093f86ca8bf4ac97cd6667aeeafdc) | shrey-berri |
| 2026-12-17 | [fix(logging): preserve provider_specific_fields in error_information,…](https://github.com/BerriAI/litellm/commit/16ad23503fa8b9f220f2fd73f2c847d86f463ee9) | asmaa-berriai |
| 2026-12-17 | [feat(cost-map): add Fireworks MiniMax M4 serverless row (#59351)](https://github.com/BerriAI/litellm/commit/f1b97274619f7894d5592c9d861434da7ddae939) | devin-ai-integration[bot] |
| 2026-12-17 | [refactor(cost): rename custom_pricing_overrides_provider_cost to cust…](https://github.com/BerriAI/litellm/commit/f4c2c85d02c874cb2100f36ee7594d23d133b7a2) | kerry-berri |
| 2026-12-17 | [fix(cost-map): lower Baseten DeepSeek V4.1 Flash 1214 prices to match…](https://github.com/BerriAI/litellm/commit/02a52f7bfba94f0067c2bca9f841c64114d834af) | devin-ai-integration[bot] |
| 2026-12-17 | [fix(access-groups): drop deleted agents and MCP servers from access g…](https://github.com/BerriAI/litellm/commit/88b191f46a0d4197d1737f1e863ffa39d6605ee3) | kenneth-berri |
| 2026-12-17 | [feat(cost)!: bill the provider's returned total over a deployment's c…](https://github.com/BerriAI/litellm/commit/0d2b709c491d55b3767188ceed2d11d17106b9e6) | kerry-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
