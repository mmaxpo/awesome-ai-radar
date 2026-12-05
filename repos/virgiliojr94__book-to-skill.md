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
| ⭐ **Stars** | 39.7k |
| 🍴 **Forks** | 4.3k |
| 🐞 **Open issues + PRs** | [27](https://github.com/virgiliojr94/book-to-skill/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management` `llm` `pdf-to-markdown` `rag` `self-study` `study-tools` `book-to-skill` |
| 🕒 **Last activity** | 2026-12-03 (yesterday) |
| 📅 **Created** | 2026-05-01 |
| 📦 **Latest release** | [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0) — 2026-12-03 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 2.9 MB |

## 📦 Recent releases

### [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0)
<sub>2026-12-03 · yesterday</sub>

> **Added**
> - Add PD-04 offline runner with dry-run, budget gate and fixture adapter (#372)
> - Split Steps 7-11 into a lazily-loaded GENERATION.md
> - Add EVAL-001 dev dataset, calibration and holdout manifest (#374)
> - Ground generated skills in the source text (Step 9.5b)
> - Write optional provenance.json for Mode 1 skills (#390)
> …

### [v2.0.1](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.1)
<sub>2026-11-19 · 15d ago</sub>

> **[2.0.1] - 2026-11-19**
> **Added**
> - Add opt-in guided MCP setup directly in Step 0
> - Detect Arabic (الفصل/الباب) chapter headings (#346)
> - Detect Georgian (თავი) chapter headings (#325)
> **Documentation**
> …

### [v2.0.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.0)
<sub>2026-11-19 · 16d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [docs: lead public metadata with agent-agnostic positioning (#400) (#401)](https://github.com/virgiliojr94/book-to-skill/commit/7675fe1c59cd0999953a0935c5617185370724e9) | virgiliojr94 |
| 2026-12-03 | [chore(release): v2.1.0](https://github.com/virgiliojr94/book-to-skill/commit/b53c8114dd79a68a5ead683fb3e347532454f447) | virgiliojr94 |
| 2026-12-03 | [ci(smoke): run eval runner dry-run as a process (#397)](https://github.com/virgiliojr94/book-to-skill/commit/951113238f7d3181ab5c8e484504516f13ed6016) | virgiliojr94 |
| 2026-12-03 | [docs: correct test baseline and remove unverified 51x row (#395) (#396)](https://github.com/virgiliojr94/book-to-skill/commit/13fe25f3d4d32d3d3c0639352d36a6a8e219cb1e) | virgiliojr94 |
| 2026-12-03 | [feat(evals): add skill_tree identity hash for run manifests (#384) (#…](https://github.com/virgiliojr94/book-to-skill/commit/f5b0c0587e5b9c1ba124a5d067e1e5eec7c88f84) | virgiliojr94 |
| 2026-12-03 | [feat(provenance): write optional provenance.json for Mode 1 skills (#…](https://github.com/virgiliojr94/book-to-skill/commit/6951f4687cb6c2fb987208526cccd7fc0b825add) | virgiliojr94 |
| 2026-12-03 | [docs: remove unsupported claims, label measured vs estimated (#387) (…](https://github.com/virgiliojr94/book-to-skill/commit/502b36b229f60e028bb74875f92722bbcbaa5fbb) | virgiliojr94 |
| 2026-12-03 | [docs: publish EVAL-001 public methodology (#385) (#389)](https://github.com/virgiliojr94/book-to-skill/commit/482304c86e6c7e3e25694eb80a067a2bc81aa1b6) | virgiliojr94 |
| 2026-12-02 | [Merge pull request #378 from virgiliojr94/feat/skill-generation-split…](https://github.com/virgiliojr94/book-to-skill/commit/9f2753ced13dff27a2f3db7861667aab207c730d) | virgiliojr94 |
| 2026-12-02 | [chore(skill): reconcile #378 with master and keep grounding in GENERA…](https://github.com/virgiliojr94/book-to-skill/commit/db4a1d8b4d932e257c8ab32cff44b6f6569f0261) | virgiliojr94 |

[See all commits ↗](https://github.com/virgiliojr94/book-to-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/virgiliojr94/book-to-skill.git
```
