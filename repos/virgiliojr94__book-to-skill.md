# virgiliojr94/book-to-skill

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/virgiliojr94/book-to-skill)

> Turn books and documents into structured, on-demand Agent Skills — ready to study, reference, and apply knowledge across AI agents.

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
| ⭐ **Stars** | 40.6k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [32](https://github.com/virgiliojr94/book-to-skill/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management` `llm` `pdf-to-markdown` `rag` `self-study` `study-tools` `book-to-skill` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-05-01 |
| 📦 **Latest release** | [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 3.2 MB |

## 📦 Recent releases

### [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0)
<sub>2026-12-03 · 15d ago</sub>

> **Added**
> - Add PD-04 offline runner with dry-run, budget gate and fixture adapter (#372)
> - Split Steps 7-11 into a lazily-loaded GENERATION.md
> - Add EVAL-001 dev dataset, calibration and holdout manifest (#374)
> - Ground generated skills in the source text (Step 9.5b)
> - Write optional provenance.json for Mode 1 skills (#390)
> …

### [v2.0.1](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.1)
<sub>2026-11-19 · 29d ago</sub>

> **[2.0.1] - 2026-11-19**
> **Added**
> - Add opt-in guided MCP setup directly in Step 0
> - Detect Arabic (الفصل/الباب) chapter headings (#346)
> - Detect Georgian (თავი) chapter headings (#325)
> **Documentation**
> …

### [v2.0.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.0)
<sub>2026-11-19 · 29d ago</sub>

> **[2.0.0] - 2026-11-19**
> **Added**
> - Replace the ASCII banner with two quiet lines, and fund the project at the end (#153)
> - Optional GitHub publishing for generated skills (#102)
> - Improve Persian chapter detection (#139)
> - Detect Hindi (Devanagari) chapter headings (#186)
> …

### [v1.4.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v1.4.0)
<sub>2026-08-10 · 4mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [ci: bump the github-actions group with 2 updates (#420)](https://github.com/virgiliojr94/book-to-skill/commit/47ebe3b06f741a4c751766adc3bb3ebf34a546ff) | dependabot[bot] |
| 2026-12-09 | [fix(config): expand ~ and make BOOK_SKILL_WORKDIR absolute (#339)](https://github.com/virgiliojr94/book-to-skill/commit/9b81bceb3ea9637e1aaadc600957753a462c0054) | divya0795 |
| 2026-12-08 | [ci: bump the github-actions group across 1 directory with 2 updates (…](https://github.com/virgiliojr94/book-to-skill/commit/4b9487a562bf06a7aa8e992a6d5f80690dc70281) | dependabot[bot] |
| 2026-12-08 | [docs(distribution): remove unmeasured determinism claim from Show HN …](https://github.com/virgiliojr94/book-to-skill/commit/3aed7722e05d01201f1b967370dba03b78f3c67a) | Virgilio Junior |
| 2026-12-08 | [docs(distribution): Extraction Demo naming, HF card MIT license and c…](https://github.com/virgiliojr94/book-to-skill/commit/c8c4e9e7b8d18d1b5bd37c8315357b2060ed6126) | Virgilio Junior |
| 2026-12-08 | [docs(i18n): sync RU, ZH-CN and JA READMEs with agent-agnostic positio…](https://github.com/virgiliojr94/book-to-skill/commit/5617f48132de1f8ccf7858c48bae38f848117608) | Virgilio Junior |
| 2026-12-08 | [docs(distribution): add offline extraction demo, skills.sh listing an…](https://github.com/virgiliojr94/book-to-skill/commit/125ee213dbbd06afd865980b939145d7b40fe6e6) | Virgilio Junior |
| 2026-12-08 | [docs(readme): set approved hero tagline and qualify file mode (C5, C6…](https://github.com/virgiliojr94/book-to-skill/commit/59ad27b3b485cdd0207b98efb36b74745e877b8e) | Virgilio Junior |
| 2026-12-08 | [docs(articles): publish three methodology articles with reproducible …](https://github.com/virgiliojr94/book-to-skill/commit/91b20fa27ada487b36ea618b1d239a6ff2a94048) | Virgilio Junior |
| 2026-12-03 | [docs: lead public metadata with agent-agnostic positioning (#400) (#401)](https://github.com/virgiliojr94/book-to-skill/commit/7675fe1c59cd0999953a0935c5617185370724e9) | Virgilio Junior |

[See all commits ↗](https://github.com/virgiliojr94/book-to-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/virgiliojr94/book-to-skill.git
```
