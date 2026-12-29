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
| 🍴 **Forks** | 14.5k |
| 🐞 **Open issues + PRs** | [6.5k](https://github.com/BerriAI/litellm/issues) |
| 💻 **Languages** | Python 82% · TypeScript 10% · Rust 7% |
| 📜 **License** | Other |
| 🏷 **Topics** | `anthropic` `langchain` `llm` `llmops` `openai` `ai-gateway` `azure-openai` `bedrock` `gateway` `openai-proxy` `vertex-ai` `llm-gateway` `litellm` `mcp-gateway` `rust` `rust-ai` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2023-07-27 |
| 📦 **Latest release** | [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3934.0 MB |
| 🌐 **Website** | https://docs.litellm.ai/docs/ |

## 📦 Recent releases

### [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3)
<sub>2026-12-25 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.114.3
> …

### [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1)
<sub>2026-12-25 · 4d ago</sub>

> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
>   --certificate-oidc-issuer https://token.actions.githubusercontent.com \
>   ghcr.io/berriai/litellm:v1.115.1
> …

### [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) — 1.108.35 (LTS)
<sub>2026-12-23 · 5d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) — 1.108.34 (LTS)
<sub>2026-12-23 · 6d ago</sub>

> > [!TIP]
> > The `lts` image tag always points to the latest LTS release. Pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch
> **Verify this release**
> ```bash
> cosign verify \
>   --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
> …

### [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) _(pre-release)_
<sub>2026-12-23 · 6d ago</sub>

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
| 2026-12-29 | [fix(cost): bill every OpenAI file search call in a response (#62047)](https://github.com/BerriAI/litellm/commit/3730a82f6dfe5e9c972058eee30517cec209c9ff) | kerry-berri |
| 2026-12-29 | [refactor(roles): name the setting enable_custom_roles (#62120)](https://github.com/BerriAI/litellm/commit/3eab5fea2911a63d251f7d9a59fdee2661df22b0) | shrey-berri |
| 2026-12-29 | [refactor: clean up the tech debt merged on 2026-12-28 (#62273)](https://github.com/BerriAI/litellm/commit/9aeb384b54e952475d42f53c003d19844a149c7f) | devin-ai-integration[bot] |
| 2026-12-29 | [fix(mcp): bound the memory kept for listed tools and refresh old defi…](https://github.com/BerriAI/litellm/commit/ebde20e20cb2cd96aa2112ea871ee8c531e32edf) | shrey-berri |
| 2026-12-29 | [test(integration): import the callback modules before the text comple…](https://github.com/BerriAI/litellm/commit/ae20caf4a2a1b362549b5457b8b57a7a377c8ff2) | mateo-berri |
| 2026-12-29 | [fix(proxy): honor a key's disabled callbacks on pass-through routes (…](https://github.com/BerriAI/litellm/commit/3b120c78665c8062118fd1a0b9eb0c71ed4aa4e5) | yucheng-berri |
| 2026-12-29 | [fix(proxy): warn when FORWARDED_ALLOW_IPS is * or only set in the con…](https://github.com/BerriAI/litellm/commit/cb7a0278912fd2c6e3243f9d6b8f4348adaed2f4) | mateo-berri |
| 2026-12-29 | [ci(cost-map): block a new model until its launch tests pass on releas…](https://github.com/BerriAI/litellm/commit/1a885988b6ff7aff94dbc45fbc079a60d456124b) | devin-ai-integration[bot] |
| 2026-12-29 | [fix(router): cool a pod-discovery deployment once no other pod is ans…](https://github.com/BerriAI/litellm/commit/a569ef18e49eecc77037ce2a6dd6efdcc5880410) | mateo-berri |
| 2026-12-29 | [fix(openai): send tool result PDFs to Gemini behind a gateway api_bas…](https://github.com/BerriAI/litellm/commit/4059deae9fe8abb1e89aba7ae3e64de0b415918e) | mateo-berri |

[See all commits ↗](https://github.com/BerriAI/litellm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BerriAI/litellm.git
```
