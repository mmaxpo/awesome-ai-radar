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
| ⭐ **Stars** | 40.7k |
| 🍴 **Forks** | 4.4k |
| 🐞 **Open issues + PRs** | [37](https://github.com/virgiliojr94/book-to-skill/issues) |
| 💻 **Languages** | Python 90% · JavaScript 6% · CSS 2% · HTML 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `context-engineering` `document-processing` `edtech` `knowledge-base` `knowledge-management` `llm` `pdf-to-markdown` `rag` `self-study` `study-tools` `book-to-skill` |
| 🕒 **Last activity** | 2026-12-20 (yesterday) |
| 📅 **Created** | 2026-05-01 |
| 📦 **Latest release** | [v2.2.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.2.0) — 2026-12-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 3.3 MB |

## 📦 Recent releases

### [v2.2.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.2.0) — v2.2.0 — Book-to-Skill Studio
<sub>2026-12-20 · 2d ago</sub>

> **Book-to-Skill Studio**
> v2.2.0 adds **Book-to-Skill Studio**, an optional local web interface in `ui/`. Upload a book, review the chapters the extractor found, pick your agent (Claude Code, Codex or Gemini CLI) and a model, and follow the conversion live.
> The Studio runs the same official flow as the CLI. A skill joins the library only after it passes the format check, the injection scan, the fidelity check against the source text and the Studio's local-path check, and every skill gets a `provenance.json`.
> ```bash
> cd ui
> docker compose up --build -d
> …

### [v2.1.0](https://github.com/virgiliojr94/book-to-skill/releases/tag/v2.1.0)
<sub>2026-12-03 · 18d ago</sub>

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
| 2026-12-20 | [docs(skill): stop pointing generated skills at the deleted work direc…](https://github.com/virgiliojr94/book-to-skill/commit/9baabdea8d47218fd7041d11df57949bd5da656e) | virgiliojr94 |
| 2026-12-20 | [docs: use consistent mode names in skill steps (#430)](https://github.com/virgiliojr94/book-to-skill/commit/b5e41347341942cc8e6529946599e226271838d6) | sakaintp |
| 2026-12-20 | [chore(release): v2.2.0](https://github.com/virgiliojr94/book-to-skill/commit/f42edd62ce7d4839dd73e1ecd25aa513d287dcae) | claude |
| 2026-12-20 | [Merge pull request #431 from virgiliojr94/studio/official-flow](https://github.com/virgiliojr94/book-to-skill/commit/66a4a133c0af0a7abbacd01076737ef370b28809) | virgiliojr94 |
| 2026-12-20 | [fix(studio): make path and log guards visible to CodeQL](https://github.com/virgiliojr94/book-to-skill/commit/bca93fac2b2d1adf93b9232aa747a0d7af5dcea8) | claude |
| 2026-12-19 | [docs: point CLI and agent users at the Book-to-Skill Studio](https://github.com/virgiliojr94/book-to-skill/commit/807b631489226b88eb5efb621ef2822c5170dfc9) | claude |
| 2026-12-19 | [fix(studio): agent-chosen names, one output language, no local paths …](https://github.com/virgiliojr94/book-to-skill/commit/971c545967f3e83442b26c8e5b951d64a9fb2006) | claude |
| 2026-12-19 | [feat(studio): fetch the model list live instead of hardcoding it](https://github.com/virgiliojr94/book-to-skill/commit/47733644e86f773226ec1186ca50ab390f154dda) | claude |
| 2026-12-19 | [fix(studio): run the agent on the user's login with the model they pick](https://github.com/virgiliojr94/book-to-skill/commit/c39f71e4a2353b164af34101c8aab5f92a0d0d5c) | claude |
| 2026-12-19 | [docs(studio): print the right address when running without Docker](https://github.com/virgiliojr94/book-to-skill/commit/0c4bc4f36f9df1ca40d14a5b97dab8861e6b721c) | claude |

[See all commits ↗](https://github.com/virgiliojr94/book-to-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/virgiliojr94/book-to-skill.git
```
