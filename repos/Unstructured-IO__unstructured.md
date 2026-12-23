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
| ⭐ **Stars** | 16.0k |
| 🍴 **Forks** | 1.5k |
| 🐞 **Open issues + PRs** | [434](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 85% · Python 14% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.7 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 2d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 21d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 28d ago</sub>

> **What's Changed**
> **Enhancements**
> * perf: render the PDF once in hi_res instead of once per pipeline stage by @CyMule in https://github.com/Unstructured-IO/unstructured/pull/4530
> **Fixes**
> * fix: produce no elements for an empty CSV or TSV file by @Bensonluo in https://github.com/Unstructured-IO/unstructured/pull/4707
> * fix(metrics): separate threshold precision from the AP envelope by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4703
> …

### [0.27.37](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.37)
<sub>2026-11-06 · 1mo ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(cleaners): extract image URLs that have a port or a ~ in the path…](https://github.com/Unstructured-IO/unstructured/commit/e50c4490e751881361f19dc61f99f3c9ef78842c) | shaurya703 |
| 2026-12-23 | [Simple typo fix (#4251)](https://github.com/Unstructured-IO/unstructured/commit/85a1490d06a018e12fd825a2405a426bfcb8fed1) | rchen19 |
| 2026-12-23 | [fix(cleaners): treat carriage returns as whitespace in extra-whitespa…](https://github.com/Unstructured-IO/unstructured/commit/ee15c12ee4bc8a58ece38c539457511069ee302d) | feiiiiii5 |
| 2026-12-23 | [fix: add 'el' and 'gr' as Greek language code aliases for Tesseract O…](https://github.com/Unstructured-IO/unstructured/commit/f6cb693188c8261bfb0fdfed0a8343ddd325f7cf) | s0wa48 |
| 2026-12-23 | [fix(filetype): trust a .txt extension before sniffing the content (#4…](https://github.com/Unstructured-IO/unstructured/commit/a1bd0b2fbeefad0edeea50331ed0eb08530c5b1e) | alialrikabi313 |
| 2026-12-23 | [fix(chunking): skip empty leading chunks for indented code (#4956)](https://github.com/Unstructured-IO/unstructured/commit/e753f4d39635432315a515adbf4f68e4c75eb6c7) | JennyMa11 |
| 2026-12-22 | [perf(chunking): reuse token counts during element admission (#4846)](https://github.com/Unstructured-IO/unstructured/commit/1faf2b3c9e6915cb64ee26accc475a8f36d9f4d9) | Afloat16 |
| 2026-12-22 | [fix: keep NDJSON records on one line when indentation is requested (#…](https://github.com/Unstructured-IO/unstructured/commit/7ccc61026e530efa484c4dd1d7e274b0b188aad9) | Afloat16 |
| 2026-12-22 | [fix: accept null optional nested metadata during rehydration (#4773)](https://github.com/Unstructured-IO/unstructured/commit/a6f0b5053b07e2811811818097a471569f7d45c3) | Afloat16 |
| 2026-12-22 | [fix: map long-s-t ligature (U+FB05) to 'st' not 'ft' (#4386)](https://github.com/Unstructured-IO/unstructured/commit/c3fb030e4c21a679a74b335508117d95b6bf85a6) | NishchayMahor |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
