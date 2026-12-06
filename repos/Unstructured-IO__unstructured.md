# Unstructured-IO/unstructured

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Unstructured-IO/unstructured)

> Convert documents to structured data effortlessly. Unstructured is open-source ETL solution for transforming complex documents into clean, structured formats for language models.  Visit our website to learn more about our enterprise grade Platform product for production grade workflows, partitioning, enrichments, chunking and embedding.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Parse PDFs, Word, HTML etc. into clean chunks for LLMs |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 15.8k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [482](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 86% · Python 13% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.6 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 4d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 11d ago</sub>

> **What's Changed**
> **Enhancements**
> * perf: render the PDF once in hi_res instead of once per pipeline stage by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4530
> **Fixes**
> * fix: produce no elements for an empty CSV or TSV file by @Bensonluo in https://github.com/Unstructured-IO/unstructured/pull/4707
> * fix(metrics): separate threshold precision from the AP envelope by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4703
> …

### [0.27.37](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37)
<sub>2026-11-06 · 29d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(lang): keep the languages a caller passes on short ASCII text by @chrikrah in https://github.com/Unstructured-IO/unstructured/pull/4601
> * fix(pdf): extract vector-heavy PDFs with the fast strategy instead of returning nothing by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4540
> * fix(cleaners): stop swapping en and em dashes in replace_unicode_quotes by @chrikrah in https://github.com/Unstructured-IO/unstructured/pull/4654
> **Other changes**
> …

### [0.27.36](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.36)
<sub>2026-10-30 · 1mo ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.36-dev after 0.27.35 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4607
> * fix(xml): keep text that runs through child elements by @L4XB in https://github.com/Unstructured-IO/unstructured/pull/4573
> * fix(pptx): filter off-slide shapes by how much of the box is visible by @feiiiiii5 in https://github.com/Unstructured-IO/unstructured/pull/4604
> * fix(html_table): keep a declared rowspan of zero on empty cells by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4611
> …

### [0.27.35](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.35)
<sub>2026-10-27 · 1mo ago</sub>

> **What's Changed**
> **Other changes**
> * chore: replace per-PR changelog edits with generated release notes by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4578
> * fix(utils): compare bounding boxes for elements with no page number by @simpleqt in https://github.com/Unstructured-IO/unstructured/pull/4561
> * fix(chunking): measure combine thresholds in tokens when max_tokens is set by @joaquinhuigomez in https://github.com/Unstructured-IO/unstructured/pull/4528
> * ci: guard release versions without blocking ordinary PRs by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4589
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix(utils): handle empty token sequences in overlap analysis (#4803)](https://github.com/Unstructured-IO/unstructured/commit/f8753d068d10490b149cbacbf21f58f17526347b) | Afloat16 |
| 2026-12-05 | [fix: isolate Vertex AI credentials within each embedding client (#4796)](https://github.com/Unstructured-IO/unstructured/commit/b5b8ad1d8615769c109a877a5c15b70ee8a1dd02) | Afloat16 |
| 2026-12-05 | [perf(xlsx): release worksheet frames before reading the next sheet (#…](https://github.com/Unstructured-IO/unstructured/commit/219cc6b4cb9f34ec17d2473089fa57f0bf922871) | Afloat16 |
| 2026-12-04 | [ci: use cp -R in ingest diff scripts to satisfy shellcheck 0.12 (#4888)](https://github.com/Unstructured-IO/unstructured/commit/513dc1759c261319e58e69b4058f8fcbeea00b87) | cragwolfe |
| 2026-12-04 | [fix(html): leave form-control text out of table cells (#4872)](https://github.com/Unstructured-IO/unstructured/commit/7d4dada59da6b43316c1955b20e92deb39fcd2cc) | dfedoryshchev |
| 2026-12-03 | [fix(csv): read a file-like object that cannot seek, such as a pipe (#…](https://github.com/Unstructured-IO/unstructured/commit/1c30326805f7a0d7512967cba5cd74a88c7bea69) | Bensonluo |
| 2026-12-03 | [fix(xlsx): keep whole numbers and booleans in a column with an empty …](https://github.com/Unstructured-IO/unstructured/commit/3263b25f97e127bd1ebc8473c60fde1b82256ea5) | L4XB |
| 2026-12-02 | [fix(html): warn when deeply nested documents lose content (#4875)](https://github.com/Unstructured-IO/unstructured/commit/7431e521ac241aad903fee9189bb3145cf127c75) | cragwolfe |
| 2026-12-02 | [fix(email): fall back when the preferred MIME body is empty (#4821)](https://github.com/Unstructured-IO/unstructured/commit/ecfc5fb0917a6cca316abcd9ebb06cabfbe6ea8b) | Afloat16 |
| 2026-12-02 | [fix: read named input streams from their open handles (#4768)](https://github.com/Unstructured-IO/unstructured/commit/bf390ea7e2eafc30b68b5f982a5f275896befbb5) | Afloat16 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
