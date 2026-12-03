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
| ⭐ **Stars** | 64.4k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [5.8k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.112.1](https://github.com/BerriAI/litellm/releases/tag/v1.112.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3298.3 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.112.1](https://github.com/BerriAI/litellm/releases/tag/v1.112.1)
<sub>2026-12-02 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.1
> …

### [v1.108.23](https://github.com/BerriAI/litellm/releases/tag/v1.108.23) — 1.108.23 (LTS)
<sub>2026-12-02 · today</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.113.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) _(pre-release)_
<sub>2026-12-02 · today</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.113.0-rc.1
> …

### [v1.108.22](https://github.com/BerriAI/litellm/releases/tag/v1.108.22) — 1.108.22 (LTS)
<sub>2026-12-02 · yesterday</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.112.0](https://github.com/BerriAI/litellm/releases/tag/v1.112.0)
<sub>2026-12-01 · yesterday</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.112.0
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(proxy): validate prefix block hashes against recorded prompt usag…](https://github.com/BerriAI/litellm/commit/0363e2b788f8b26eadfe0c141430701f6a98c3d0) | mateo-berri |
| 2026-12-03 | [revert(proxy): remove per AI tool limits for teams and members (#55670)](https://github.com/BerriAI/litellm/commit/85f89d79b75736234848fee3cc9c630d730d5dc1) | ishaan-j-berri |
| 2026-12-03 | [test(responses): expect the billed usage.cost on compact wire replies…](https://github.com/BerriAI/litellm/commit/bb756f6c1b9765e2d1ccd13a71f82fb50dfe75af) | devin-ai-integration[bot] |
| 2026-12-03 | [fix(proxy): move prefix block hashing off the response path (#55543)](https://github.com/BerriAI/litellm/commit/475388900faf0eb6a7bd1846b4b804fcafb534db) | VincentG1234 |
| 2026-12-03 | [fix(ui): show newly created auto routers without a reload on multi-wo…](https://github.com/BerriAI/litellm/commit/b0835e3c90bca6d10acbdd19abd4820be0439cf3) | joshua-berri |
| 2026-12-03 | [test(responses): expect the billed usage.cost on compact ownership re…](https://github.com/BerriAI/litellm/commit/a3c1686abed460d2a301178d47b23632d2eddf65) | devin-ai-integration[bot] |
| 2026-12-03 | [feat(drop_params): warn when unsupported params are dropped (#55906)](https://github.com/BerriAI/litellm/commit/abf98c3cbf1b623c1e41cac92ebcc259278348f3) | mateo-berri |
| 2026-12-03 | [refactor(typing): clear 21 basedpyright Any errors across 15 files (#…](https://github.com/BerriAI/litellm/commit/84aedb7a4015d08890d1c620737f7aa5d5478f51) | mateo-berri |
| 2026-12-03 | [refactor(vertex_ai)!: remove the retired Google Imagen image translat…](https://github.com/BerriAI/litellm/commit/8b384e443c24941570d01b5879a42a490cd90523) | devin-ai-integration[bot] |
| 2026-12-03 | [fix(health): keep configured credentials when test_connection carries…](https://github.com/BerriAI/litellm/commit/51ceaf348121cfa3ba1cb649c45ce95aab932bd1) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
