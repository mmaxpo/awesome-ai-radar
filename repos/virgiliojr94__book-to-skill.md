# virgiliojr94/book-to-skill

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/virgiliojr94/book-to-skill)

> Turn any technical book PDF into a Claude Code skill — ready to study, reference, and use while you work.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Turn books into agent skills |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 39.6k |
| 🍴 **Forks** | 4.2k |
| 🐞 **Open issues + PRs** | [31](https://github.com/virgiliojr94/book-to-skill/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management` `llm` `pdf-to-markdown` `rag` `self-study` `study-tools` `book-to-skill` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-05-01 |
| 📦 **Latest release** | [v2.0.1](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.1) — 2026-11-19 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 2.8 MB |

## 📦 Recent releases

### [v2.0.1](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.1)
<sub>2026-11-19 · 13d ago</sub>

> **[2.0.1] - 2026-11-19**
> **Added**
> - Add opt-in guided MCP setup directly in Step 0
> - Detect Arabic (الفصل/الباب) chapter headings (#346)
> - Detect Georgian (თავი) chapter headings (#325)
> **Documentation**
> …

### [v2.0.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.0)
<sub>2026-11-19 · 13d ago</sub>

> **[2.0.0] - 2026-11-19**
> **Added**
> - Replace the ASCII banner with two quiet lines, and fund the project at the end (#153)
> - Optional GitHub publishing for generated skills (#102)
> - Improve Persian chapter detection (#139)
> - Detect Hindi (Devanagari) chapter headings (#186)
> …

### [v1.4.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v1.4.0)
<sub>2026-08-10 · 3mo ago</sub>

> Extraction reliability release: six fixes for silent content loss or silent wrong answers, plus the first changelog generated from commit messages.
> **Highlights**
> - **Scanned PDFs fail fast.** An image-only PDF used to run the whole extraction chain — Docling across every page in technical mode — before failing with a message about Unicode sanitization. It now stops on the first pages in ~0.01s and tells you to run `ocrmypdf` (#130), and the docs finally state the limit (#132).
> - **Real words stopped being deleted.** Page-edge cleanup treated any short word built from `ivxlcdm` as a page number, so "MIX", "CIVIL" and "VIVID" vanished when they were alone on a page's first or last line (#119).
> - **Table-of-contents detection no longer depends on input order.** With multiple sources, `has_toc` was re-derived over the joined corpus and its 30k-char window only ever covered the first book — the same two books in the opposite order gave opposite answers (#114).
> - **A single unreadable file no longer aborts the batch** (#120), and `~` in a quoted glob is expanded, so the README's own example works (#118).
> …

### [v1.3.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v1.3.0)
<sub>2026-07-30 · 4mo ago</sub>

> **book-to-skill v1.3.0**
> 36 commits since v1.2.0. This release is security-heavy and adds multilingual chapter detection.
> **🔒 Security**
> - **Generated-skill prompt-injection scan** — a dependency-free advisory scanner flags instruction-override phrases, model-control tags, invisible Unicode, authority-widening frontmatter, and exfiltration-shaped content before a generated skill is accepted or published. Findings never echo attacker-controlled text (#73, #74).
> - **Invisible-Unicode extraction hardening** — every parser result now strips zero-width `U+200B/200C/200D/2060/FEFF` and the Unicode tag block `U+E0000–E007F`, reports the removal count, and rejects sources with no visible content after the scrub (#73, #75, #85).
> - **DOCX XXE / Billion Laughs** and **subprocess argument-injection** hardening, plus **dependency CVE review** on PRs (#53, #54).
> …

### [v1.2.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v1.2.0) — v1.2.0 — installable package + multilingual chapter detection
<sub>2026-06-17 · 5mo ago</sub>

> book-to-skill v1.2.0 turns the project into an installable Python package and makes chapter detection genuinely multilingual.
> **Highlights**
> **📦 Installable package + CLI**
> `book-to-skill` is now a real `book_to_skill` package: `pip install` it, run the `book-to-skill` console script or `python -m book_to_skill`, and pull only the extractors you need via extras (`epub`, `pdf`, `docx`, `rtf`, `technical`, `all`). The base install stays dependency-free with stdlib fallbacks, and `python3 scripts/extract.py` still works unchanged, so existing skill flows keep running.
> **🌍 Multilingual chapter detection**
> - Markdown / AsciiDoc ATX headings (`#`, `==`) detected when no numeric "Chapter N" is present.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [Merge pull request #378 from virgiliojr94/feat/skill-generation-split…](https://github.com/virgiliojr94/book-to-skill/commit/9f2753ced13dff27a2f3db7861667aab207c730d) | virgiliojr94 |
| 2026-12-02 | [chore(skill): reconcile #378 with master and keep grounding in GENERA…](https://github.com/virgiliojr94/book-to-skill/commit/db4a1d8b4d932e257c8ab32cff44b6f6569f0261) | virgiliojr94 |
| 2026-12-02 | [Merge pull request #376 from virgiliojr94/feat/fidelity-373](https://github.com/virgiliojr94/book-to-skill/commit/12f9ba1b1007672bd5932f570c5931b175f60380) | virgiliojr94 |
| 2026-12-02 | [Merge pull request #377 from virgiliojr94/feat/eval001-374-dataset](https://github.com/virgiliojr94/book-to-skill/commit/8b2cb3cefb23169d93ed1d53408416dfa93b1c53) | virgiliojr94 |
| 2026-12-02 | [fix(skill): keep Step 9.5b wording within SKILL.md line budget](https://github.com/virgiliojr94/book-to-skill/commit/46e78c515f8a302b84feed94846f3b35e7a17419) | virgiliojr94 |
| 2026-12-02 | [fix(tools): refuse symlinked skill files in ground_check](https://github.com/virgiliojr94/book-to-skill/commit/7f79a2ec1e4c6f1d26628de56b7283dcb8ee7edc) | virgiliojr94 |
| 2026-12-02 | [fix(tools): normalize typographic artifacts in claim matching](https://github.com/virgiliojr94/book-to-skill/commit/2a5f93924a99f701662fb5f1494d97cdacfc49c9) | virgiliojr94 |
| 2026-12-02 | [feat(tools): ground generated skills in the source text (Step 9.5b)](https://github.com/virgiliojr94/book-to-skill/commit/ca044af5cd70f85257d416c736a8cdc7b21468c7) | nycterent |
| 2026-12-02 | [fix(epub): remove duplicate _IMAGE_EXTENSIONS introduced by rebase](https://github.com/virgiliojr94/book-to-skill/commit/ed5dd0807f36bc9d5cab3c027ae1250535d68bf2) | virgiliojr94 |
| 2026-12-01 | [fix(skill): resync GENERATION.md with master and fix split regressions](https://github.com/virgiliojr94/book-to-skill/commit/0d90a40269cf01e1cd0a5cf90a19edef52e0d229) | virgiliojr94 |

[See all commits ↗](https://github.com/virgiliojr94/book-to-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/virgiliojr94/book-to-skill.git
```
