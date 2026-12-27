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
| 🐞 **Open issues + PRs** | [344](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 83% · Python 16% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.5 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 6d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 25d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 1mo ago</sub>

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
| 2026-12-27 | [fix(html): keep words and numbers whole in table cells with inline ma…](https://github.com/Unstructured-IO/unstructured/commit/69277b5a9c7ae07666f69832d25b89e014e9a585) | NamanSingh69 |
| 2026-12-27 | [feat(docx): optionally skip explicitly struck-through text (#4832)](https://github.com/Unstructured-IO/unstructured/commit/3fdfeb2b542ff7b36b9731f3500598d2fbaa31e5) | Afloat16 |
| 2026-12-27 | [fix(api): close the HTTP transport after partition requests (#4840)](https://github.com/Unstructured-IO/unstructured/commit/fb9864946b189e9ba4a17a9c7d05a16ac1e8165c) | Afloat16 |
| 2026-12-27 | [fix(html): read a page from a URL in the encoding its `<meta>` tag na…](https://github.com/Unstructured-IO/unstructured/commit/915fc3367f61c3d6d55f0568a62b6981851557e5) | zain2983 |
| 2026-12-27 | [fix: preserve checkbox state in HTML exports (#4761)](https://github.com/Unstructured-IO/unstructured/commit/7cc22ef55173587d5ac8763b8d4ddb6cc593b03b) | Afloat16 |
| 2026-12-27 | [fix(pptx): keep line breaks in table cell HTML (#5048)](https://github.com/Unstructured-IO/unstructured/commit/3e5907576b0a4a96d65727a2594599968156a2ae) | oummx666-sketch |
| 2026-12-27 | [fix(mixedbread): align embedding results with their input indices (#4…](https://github.com/Unstructured-IO/unstructured/commit/b049f60efb752be67616282d458401876648ff74) | Afloat16 |
| 2026-12-27 | [fix(md): recognize lists and tables that follow a line of text (#5026)](https://github.com/Unstructured-IO/unstructured/commit/6ceebe5dc5c9e63775aa00f2feb9ae5520229576) | sadiqkhzn |
| 2026-12-26 | [fix(partition): keep url, data_source and filetype of elements loaded…](https://github.com/Unstructured-IO/unstructured/commit/a14404055d6a709ff3905ca1fb3037d1f6fe0ecc) | hassaanch23 |
| 2026-12-26 | [fix(pptx): keep the text in SmartArt graphics (#5025)](https://github.com/Unstructured-IO/unstructured/commit/11b272855251f49d7a7397c62d7b52fb84d28d27) | sadiqkhzn |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
