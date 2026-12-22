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
| ⭐ **Stars** | 59.8k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [313](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 70% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.5 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.15.0](https://github.com/alibaba/open-code-review/releases/tag/v1.15.0)
<sub>2026-12-22 · today</sub>

> **🐛 Bug Fixes**
> - fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)
> - fix(examples): pin Node 24 on Debian Trixie to meet the Git version requirement (#2220)
> **📖 Documentation**
> - docs(cli): clarify how --background-file resolves relative paths (#2261)
> - docs(npm): clarify cached hints when updates are disabled (#2262)
> …

### [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17)
<sub>2026-12-21 · yesterday</sub>

> **🐛 Bug Fixes**
> - fix(pages): restore homepage rendering and catch blank production builds (#2380)
> **📖 Documentation**
> - docs(review): correct the default exclude list and test it against the json (#1541)
> - docs(i18n): add Indonesian integrations and troubleshooting guides (#2323)
> **Other Changes**
> …

### [v1.14.16](https://github.com/alibaba/open-code-review/releases/tag/v1.14.16)
<sub>2026-12-19 · 2d ago</sub>

> **🚀 Features**
> - feat(agent): group review files using diff evidence and file relationships (#2316)
> **🐛 Bug Fixes**
> - fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.15...v1.14.16

### [v1.14.15](https://github.com/alibaba/open-code-review/releases/tag/v1.14.15)
<sub>2026-12-17 · 4d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): coerce string-typed line arguments in file_read (#1900)
> **📖 Documentation**
> - docs(readme): refresh and localize highlights screenshots (#2321)
> - docs(cli): clarify how to check for rejected comment submissions (#2320)
> - docs(i18n): add Indonesian review and diagnostics guides (#2315)
> …

### [v1.14.14](https://github.com/alibaba/open-code-review/releases/tag/v1.14.14)
<sub>2026-12-15 · 6d ago</sub>

> **🚀 Features**
> - feat(allowlist): add Tera template support (#2157)
> - feat(action): review full PRs on push and deduplicate inline comments (#2250)
> **🐛 Bug Fixes**
> - fix(tool): accept string-typed file_patterns in code_search (#2165)
> - fix(prompts): preserve literal placeholders in review and scan inputs (#2303)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [perf(review): reassess evidence after three code search rounds (#2398)](https://github.com/alibaba/open-code-review/commit/b4f617a60f22ba6f158e41b7a3884681cac18ce0) | lizhengfeng101 |
| 2026-12-22 | [ci: skip root Go jobs for independent changes (#2399)](https://github.com/alibaba/open-code-review/commit/bd5e1ed7952274ea2af3a55aa852b54f5f488345) | lizhengfeng101 |
| 2026-12-22 | [fix(ci): run OCR reviews on Node 24 with Debian Trixie (#1563)](https://github.com/alibaba/open-code-review/commit/f1cdcb963e3a9d5c01b08a099059b748234b316c) | wu21-web |
| 2026-12-22 | [fix(examples): pin Node 24 on Debian Trixie to meet the Git version r…](https://github.com/alibaba/open-code-review/commit/4399ca8bfc3663663cd1aed1f92ce26ec7367720) | GenosseFlosse |
| 2026-12-22 | [docs(cli): clarify how --background-file resolves relative paths (#2261)](https://github.com/alibaba/open-code-review/commit/d4b858c78fa412b1937cb9d7d9de687cf62352b3) | XY-code1 |
| 2026-12-21 | [docs(npm): clarify cached hints when updates are disabled (#2262)](https://github.com/alibaba/open-code-review/commit/51bf5e259b546d7fb98e25dc9cf41c2f185f1e69) | XY-code1 |
| 2026-12-21 | [perf(review): make review planning opt-in (#2379)](https://github.com/alibaba/open-code-review/commit/b3d51d1260798705a67a6e771b5d2c1b35d1bc79) | lizhengfeng101 |
| 2026-12-21 | [fix(pages): restore homepage rendering and catch blank production bui…](https://github.com/alibaba/open-code-review/commit/15356c310b6387bc10d45637e81e688abaf34a62) | lizhengfeng101 |
| 2026-12-21 | [docs(review): correct the default exclude list and test it against th…](https://github.com/alibaba/open-code-review/commit/9decaf9e22a07bc80c49dfa96fbe666becc181d1) | basil-k-aji-dev |
| 2026-12-21 | [docs(i18n): add Indonesian integrations and troubleshooting guides (#…](https://github.com/alibaba/open-code-review/commit/8a616f4e8952e0a6ff2f4f3a08edac57386cd3c9) | Yoruxyv |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
