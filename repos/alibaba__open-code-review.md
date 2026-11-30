# alibaba/open-code-review

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Alibaba's AI code-review CLI: LLM agent + deterministic checks, line-level comments, CI-ready |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 57.4k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [345](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.5](https://github.com/alibaba/open-code-review/releases/tag/v1.14.5) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 57.4 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.5](https://github.com/alibaba/open-code-review/releases/tag/v1.14.5)
<sub>2026-11-30 · today</sub>

> **🚀 Features**
> - feat: support OCR_HOME for persistent CLI storage (#2090)
> - feat(opencode): support delegated review execution (#1926) (#1929)
> - feat(pages): add Indonesian UI localization (#2112)
> **🐛 Bug Fixes**
> - fix(cmd): allow rules check in non-git directories (#2054)
> …

### [v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)
<sub>2026-11-26 · 4d ago</sub>

> **🚀 Features**
> - feat(allowlist): exclude C and C++ test and benchmark paths (#2081)
> - feat(i18n): add Vietnamese (vi-VN) translation (#2035)
> - feat(skills): review GitHub PRs from pinned snapshots (#2038)
> - feat(session): persist retry reports in session end (#1083)
> **🐛 Bug Fixes**
> …

### [v1.14.3](https://github.com/alibaba/open-code-review/releases/tag/v1.14.3)
<sub>2026-11-24 · 6d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): return a model-facing error for invalid code_search regex (#1811)
> - fix(deps): update OpenTelemetry to v1.47.0 (#2067)
> **📖 Documentation**
> - docs(actions): explain how to allow pull_request_target (#2068)
> - docs(review-rules): note that include also overrides the extension allowlist (#1913)
> …

### [v1.14.2](https://github.com/alibaba/open-code-review/releases/tag/v1.14.2)
<sub>2026-11-23 · 7d ago</sub>

> **🚀 Features**
> - feat(i18n): add Turkish README, site docs and VS Code localization (#1986)
> **🐛 Bug Fixes**
> - fix(rules): recognize BOM-prefixed Objective-C source (#1964)
> **🔧 Refactoring**
> - refactor: adopt modern Go stdlib helpers (#1566)
> …

### [v1.14.1](https://github.com/alibaba/open-code-review/releases/tag/v1.14.1)
<sub>2026-11-22 · 8d ago</sub>

> **🚀 Features**
> - feat(skills): include behavior and impact in native and delegated reviews (#2029)
> **🐛 Bug Fixes**
> - fix(tool): reject workspace named pipes before opening (#1979)
> - fix(examples): fail GitFlic and Gerrit jobs when ocr review fails (#2032)
> - fix(cli): show token usage in analysis reports (#2030)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [feat: support OCR_HOME for persistent CLI storage (#2090)](https://github.com/alibaba/open-code-review/commit/de86a3b8461833376ede9c1ad03cf267d9056432) | iluv7 |
| 2026-11-30 | [fix(cmd): allow rules check in non-git directories (#2054)](https://github.com/alibaba/open-code-review/commit/d3a67211395aae82ef4b39efffd5c655765a5258) | wzxsdf |
| 2026-11-30 | [fix(pages): pages docs does not redirect (URL) to docs index with 404…](https://github.com/alibaba/open-code-review/commit/954fd19af0ad05f7d892711923da5db0caa845d1) | wu21-web |
| 2026-11-30 | [feat(opencode): support delegated review execution (#1926) (#1929)](https://github.com/alibaba/open-code-review/commit/4e04c92886ae11802519954c8ea80da7007a43ec) | ritik2005yadav |
| 2026-11-30 | [fix(ci): show review coverage in PR and MR summaries (#2107)](https://github.com/alibaba/open-code-review/commit/92c488526dee9b9c80ed1fa475222095bcfbbea7) | Qiyuanqiii |
| 2026-11-30 | [docs(skills): align integration guides with current workflow (#2093)](https://github.com/alibaba/open-code-review/commit/8f8f515c43d3d28bc294b6ddc0dd7da6d9382846) | biheto |
| 2026-11-30 | [feat(pages): add Indonesian UI localization (#2112)](https://github.com/alibaba/open-code-review/commit/13ac7d9db8b90993c4ad8d448eadc9d4d1874baf) | Yoruxyv |
| 2026-11-30 | [docs(cli): document resuming a scan (#2134)](https://github.com/alibaba/open-code-review/commit/4af859a8231c730e9fee23ea099bc1376ecea9be) | terminalchai |
| 2026-11-30 | [docs(copilot): install the complete skill in Turkish guide (#2092)](https://github.com/alibaba/open-code-review/commit/51fde25c5ac80a6fa288e78005c4b1dd9e2fb45d) | biheto |
| 2026-11-30 | [docs(roadmap): refresh shipped features and review priorities (#2135)](https://github.com/alibaba/open-code-review/commit/aad93aa662f2c4161714257780ab493a736e616f) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
