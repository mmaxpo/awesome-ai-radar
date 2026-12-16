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
| ⭐ **Stars** | 59.5k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [317](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.14](https://github.com/alibaba/open-code-review/releases/tag/v1.14.14) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 60.8 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.14](https://github.com/alibaba/open-code-review/releases/tag/v1.14.14)
<sub>2026-12-15 · today</sub>

> **🚀 Features**
> - feat(allowlist): add Tera template support (#2157)
> - feat(action): review full PRs on push and deduplicate inline comments (#2250)
> **🐛 Bug Fixes**
> - fix(tool): accept string-typed file_patterns in code_search (#2165)
> - fix(prompts): preserve literal placeholders in review and scan inputs (#2303)
> …

### [v1.14.13](https://github.com/alibaba/open-code-review/releases/tag/v1.14.13)
<sub>2026-12-14 · yesterday</sub>

> **🚀 Features**
> - feat(review): pin workspace reviews to a shared snapshot (#2282)
> **🐛 Bug Fixes**
> - fix(preview): reject commit previews across a shallow boundary (#2281)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.12...v1.14.13

### [v1.14.12](https://github.com/alibaba/open-code-review/releases/tag/v1.14.12)
<sub>2026-12-12 · 3d ago</sub>

> **🚀 Features**
> - feat(review): support workspace analysis with isolated snapshots (#2273)
> **🐛 Bug Fixes**
> - fix(ci): update Go to 1.26.12 and x/net to v0.64.0 (#2274)
> **📖 Documentation**
> - docs: add a unified overview of coding agent integrations (#2224)
> …

### [v1.14.11](https://github.com/alibaba/open-code-review/releases/tag/v1.14.11)
<sub>2026-12-10 · 5d ago</sub>

> **🚀 Features**
> - feat(pages): add agent skill installation and simplify onboarding (#2255)
> - feat(pages): publish versioned AACR benchmark leaderboards (#2253)
> **🐛 Bug Fixes**
> - fix(tool): bound regex search excerpts around the first match (#2258)
> - fix(github-actions): skip suggestions equal to existing code (#2254)
> …

### [v1.14.10](https://github.com/alibaba/open-code-review/releases/tag/v1.14.10)
<sub>2026-12-09 · 6d ago</sub>

> **🚀 Features**
> - feat(i18n): add Brazilian Portuguese (pt-BR) translation (#2248)
> - feat(llm): add Qwen Cloud token plan preset (#1675)
> **🐛 Bug Fixes**
> - fix(vscode): preserve valid review results in noisy CLI output (#2243)
> - fix(plugin): isolate the Codex installation root (#2245)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [fix(tool): accept string-typed file_patterns in code_search (#2165)](https://github.com/alibaba/open-code-review/commit/9cb5ae13aa2a842e0f03e5638e5ac2f00df56931) | Komorebi-GZM |
| 2026-12-15 | [test: strengthen regression coverage and improve test isolation (#2307)](https://github.com/alibaba/open-code-review/commit/67f613e11083bd87d4382a7fecb8d349bb03d592) | lizhengfeng101 |
| 2026-12-15 | [feat(allowlist): add Tera template support (#2157)](https://github.com/alibaba/open-code-review/commit/e15d6738a6a26f60657a6826ab339de381c23acd) | gomitrah |
| 2026-12-15 | [chore: trim redundant comments and remove PR and issue references (#2…](https://github.com/alibaba/open-code-review/commit/473af9ec16eae8c943248dcc9007d4ede1f795bc) | lizhengfeng101 |
| 2026-12-15 | [Warn Windows users about backslash path separators in glob patterns (…](https://github.com/alibaba/open-code-review/commit/5b896c6a20c3253867c4d07aaa95419fe851b373) | subaru-ye |
| 2026-12-14 | [feat(action): review full PRs on push and deduplicate inline comments…](https://github.com/alibaba/open-code-review/commit/868682e1f1e2203a330e5f1b1ea10741ecfec850) | Qiyuanqiii |
| 2026-12-14 | [fix(prompts): preserve literal placeholders in review and scan inputs…](https://github.com/alibaba/open-code-review/commit/c1786c228e66477ab8dad8a6731b1491686b5c05) | lizhengfeng101 |
| 2026-12-14 | [fix(preview): reject commit previews across a shallow boundary (#2281)](https://github.com/alibaba/open-code-review/commit/d15d02ffda8f4319406af310d9fec1a2b32eedda) | LuisQin01 |
| 2026-12-14 | [feat(review): pin workspace reviews to a shared snapshot (#2282)](https://github.com/alibaba/open-code-review/commit/30e6cbc16991b9ffc260046caf50c2a9310ca342) | lizhengfeng101 |
| 2026-12-11 | [feat(review): support workspace analysis with isolated snapshots (#2273)](https://github.com/alibaba/open-code-review/commit/d924178d2637413fbf924d138922a59a778c2c5a) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
