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
| ⭐ **Stars** | 59.4k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [327](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.13](https://github.com/alibaba/open-code-review/releases/tag/v1.14.13) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 60.9 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.13](https://github.com/alibaba/open-code-review/releases/tag/v1.14.13)
<sub>2026-12-14 · today</sub>

> **🚀 Features**
> - feat(review): pin workspace reviews to a shared snapshot (#2282)
> **🐛 Bug Fixes**
> - fix(preview): reject commit previews across a shallow boundary (#2281)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.12...v1.14.13

### [v1.14.12](https://github.com/alibaba/open-code-review/releases/tag/v1.14.12)
<sub>2026-12-12 · 2d ago</sub>

> **🚀 Features**
> - feat(review): support workspace analysis with isolated snapshots (#2273)
> **🐛 Bug Fixes**
> - fix(ci): update Go to 1.26.12 and x/net to v0.64.0 (#2274)
> **📖 Documentation**
> - docs: add a unified overview of coding agent integrations (#2224)
> …

### [v1.14.11](https://github.com/alibaba/open-code-review/releases/tag/v1.14.11)
<sub>2026-12-10 · 4d ago</sub>

> **🚀 Features**
> - feat(pages): add agent skill installation and simplify onboarding (#2255)
> - feat(pages): publish versioned AACR benchmark leaderboards (#2253)
> **🐛 Bug Fixes**
> - fix(tool): bound regex search excerpts around the first match (#2258)
> - fix(github-actions): skip suggestions equal to existing code (#2254)
> …

### [v1.14.10](https://github.com/alibaba/open-code-review/releases/tag/v1.14.10)
<sub>2026-12-09 · 5d ago</sub>

> **🚀 Features**
> - feat(i18n): add Brazilian Portuguese (pt-BR) translation (#2248)
> - feat(llm): add Qwen Cloud token plan preset (#1675)
> **🐛 Bug Fixes**
> - fix(vscode): preserve valid review results in noisy CLI output (#2243)
> - fix(plugin): isolate the Codex installation root (#2245)
> …

### [v1.14.9](https://github.com/alibaba/open-code-review/releases/tag/v1.14.9)
<sub>2026-12-04 · 10d ago</sub>

> **🚀 Features**
> - feat(llm): add JSON provider catalog output (#1700)
> **🐛 Bug Fixes**
> - fix(llmloop): apply context limits to tool-less retries (#2073)
> **🔧 Refactoring**
> - refactor(analysis): identify the OCR build and narrow context reads (#2193)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [feat(action): review full PRs on push and deduplicate inline comments…](https://github.com/alibaba/open-code-review/commit/868682e1f1e2203a330e5f1b1ea10741ecfec850) | Qiyuanqiii |
| 2026-12-14 | [fix(prompts): preserve literal placeholders in review and scan inputs…](https://github.com/alibaba/open-code-review/commit/c1786c228e66477ab8dad8a6731b1491686b5c05) | lizhengfeng101 |
| 2026-12-14 | [fix(preview): reject commit previews across a shallow boundary (#2281)](https://github.com/alibaba/open-code-review/commit/d15d02ffda8f4319406af310d9fec1a2b32eedda) | LuisQin01 |
| 2026-12-14 | [feat(review): pin workspace reviews to a shared snapshot (#2282)](https://github.com/alibaba/open-code-review/commit/30e6cbc16991b9ffc260046caf50c2a9310ca342) | lizhengfeng101 |
| 2026-12-11 | [feat(review): support workspace analysis with isolated snapshots (#2273)](https://github.com/alibaba/open-code-review/commit/d924178d2637413fbf924d138922a59a778c2c5a) | lizhengfeng101 |
| 2026-12-11 | [docs: add a unified overview of coding agent integrations (#2224)](https://github.com/alibaba/open-code-review/commit/a5486f67c94980c02cc437fe2944542ed1eaf1d6) | Qiyuanqiii |
| 2026-12-11 | [fix(ci): update Go to 1.26.12 and x/net to v0.64.0 (#2274)](https://github.com/alibaba/open-code-review/commit/eccd0f1a07a37f8dc423d4f8e00228375722f8cb) | lizhengfeng101 |
| 2026-12-10 | [docs: explain requirements-aware review context (#1376)](https://github.com/alibaba/open-code-review/commit/6bb0753a002fc6277ddb93be8980cba580362eab) | Wanming08 |
| 2026-12-10 | [fix(tool): bound regex search excerpts around the first match (#2258)](https://github.com/alibaba/open-code-review/commit/3e206f47fdebbd38ad1e71b674eb3ba103e53764) | lizhengfeng101 |
| 2026-12-10 | [ci(coverage): publish main branch Go coverage to Codecov (#2260)](https://github.com/alibaba/open-code-review/commit/8106c8c0e832efa4f3ba7de44105fe70fca051f1) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
