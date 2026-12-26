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
| ⭐ **Stars** | 40.9k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [30](https://github.com/virgiliojr94/book-to-skill/issues) |
| 💻 **Languages** | Python 90% · JavaScript 6% · CSS 2% · HTML 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management` `llm` `pdf-to-markdown` `rag` `self-study` `study-tools` `book-to-skill` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-05-01 |
| 📦 **Latest release** | [v2.2.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.2.0) — 2026-12-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 3.4 MB |

## 📦 Recent releases

### [v2.2.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.2.0) — v2.2.0 — Book-to-Skill Studio
<sub>2026-12-20 · 6d ago</sub>

> **Book-to-Skill Studio**
> v2.2.0 adds **Book-to-Skill Studio**, an optional local web interface in `ui/`. Upload a book, review the chapters the extractor found, pick your agent (Claude Code, Codex or Gemini CLI) and a model, and follow the conversion live.
> The Studio runs the same official flow as the CLI. A skill joins the library only after it passes the format check, the injection scan, the fidelity check against the source text and the Studio's local-path check, and every skill gets a `provenance.json`.
> ```bash
> cd ui
> docker compose up --build -d
> …

### [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0)
<sub>2026-12-03 · 22d ago</sub>

> **Added**
> - Add PD-04 offline runner with dry-run, budget gate and fixture adapter (#372)
> - Split Steps 7-11 into a lazily-loaded GENERATION.md
> - Add EVAL-001 dev dataset, calibration and holdout manifest (#374)
> - Ground generated skills in the source text (Step 9.5b)
> - Write optional provenance.json for Mode 1 skills (#390)
> …

### [v2.0.1](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.1)
<sub>2026-11-19 · 1mo ago</sub>

> **[2.0.1] - 2026-11-19**
> **Added**
> - Add opt-in guided MCP setup directly in Step 0
> - Detect Arabic (الفصل/الباب) chapter headings (#346)
> - Detect Georgian (თავი) chapter headings (#325)
> **Documentation**
> …

### [v2.0.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.0.0)
<sub>2026-11-19 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(skill): drop the XML-like placeholder from the SKILL.md descripti…](https://github.com/virgiliojr94/book-to-skill/commit/c5eb6e85934d9abd1fdc33fafb266a2c78ef13c8) | dex0shubham |
| 2026-12-25 | [fix(discovery_tax): reuse the extractor estimate when tiktoken is mis…](https://github.com/virgiliojr94/book-to-skill/commit/73e97b2fb028e8fad11edb2ec8602ce2929742ba) | virgiliojr94 |
| 2026-12-23 | [docs(generation): state the Search & Read exception to Step 9.5b (#42…](https://github.com/virgiliojr94/book-to-skill/commit/f1ff43e4f0f940a45731b7736efd36a087c4a713) | aryatafvizi |
| 2026-12-23 | [deps: bump the python group with 9 updates (#436)](https://github.com/virgiliojr94/book-to-skill/commit/43ef077690882592d4065562a1410372484c17e7) | dependabot[bot] |
| 2026-12-23 | [ci: bump the github-actions group with 2 updates (#435)](https://github.com/virgiliojr94/book-to-skill/commit/e255f9b681f8d5f58621fcf5da89d69c89c00522) | dependabot[bot] |
| 2026-12-23 | [docs: scope cost estimate to full conversion (#441)](https://github.com/virgiliojr94/book-to-skill/commit/e7ecd4e312b00800b8a80f23ab8817fea262d81f) | sakaintp |
| 2026-12-23 | [docs(skill): instruct agent to ask before installing missing extracto…](https://github.com/virgiliojr94/book-to-skill/commit/f1271d470b3548b0213a1466db59de847f478f2d) | Raj-Vaghela |
| 2026-12-23 | [docs(readme): stop pinning an exact test count (#439)](https://github.com/virgiliojr94/book-to-skill/commit/93622183d3af84e713e8dd211098475d4eff5835) | Tiranex |
| 2026-12-23 | [fix(pdf): keep page breaks in text extraction for ground_check (#437)](https://github.com/virgiliojr94/book-to-skill/commit/e916be8221d0cd7456febe07d4c1919d6cb3fc84) | diegoazevedo-inov |
| 2026-12-20 | [docs(skill): stop pointing generated skills at the deleted work direc…](https://github.com/virgiliojr94/book-to-skill/commit/9baabdea8d47218fd7041d11df57949bd5da656e) | virgiliojr94 |

[See all commits ↗](https://github.com/virgiliojr94/book-to-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/virgiliojr94/book-to-skill.git
```
