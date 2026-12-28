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
| 🐞 **Open issues + PRs** | [359](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 83% · Python 16% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.2 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 7d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 26d ago</sub>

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
| 2026-12-28 | [fix(staging): keep element embeddings when rehydrating serialized ele…](https://github.com/Unstructured-IO/unstructured/commit/9bfa5fd538d67db205e2788676b914f552ec7f02) | tanishqbaweja |
| 2026-12-28 | [fix(docx): preserve bold and italic runs inside nested tables (#5068)](https://github.com/Unstructured-IO/unstructured/commit/7d194a09b2daa1fc3ac11fd6cd1cedb7049ed311) | Vladic20 |
| 2026-12-28 | [fix(pptx): use less memory for very large SmartArt graphics (#5052)](https://github.com/Unstructured-IO/unstructured/commit/a8cc5a292eaebfdb2d0d87d85644308f41112303) | sadiqkhzn |
| 2026-12-28 | [fix(tables): preserve words around control characters in table cells …](https://github.com/Unstructured-IO/unstructured/commit/8eed4630914cf60cd4e882782aecc24ba8331e87) | xinxuxin |
| 2026-12-27 | [fix(email): decode Base64-wrapped email attachments before partitioni…](https://github.com/Unstructured-IO/unstructured/commit/ef61dbed7b0b054e66db2561d6828dfb97166935) | xinxuxin |
| 2026-12-27 | [fix(docx): keep words apart at a page or column break inside a paragr…](https://github.com/Unstructured-IO/unstructured/commit/86b9c2e88a6539e7c9148a941eed4b9bc3910889) | hassaanch23 |
| 2026-12-27 | [perf: reuse original elements when reading chunked tables (#5061)](https://github.com/Unstructured-IO/unstructured/commit/dd2122e63a811d94a4688282081c4f82b75ef256) | xinxuxin |
| 2026-12-27 | [fix(xlsx): do not link an element to a title on another worksheet (#5…](https://github.com/Unstructured-IO/unstructured/commit/dae314e4a25ac0f6e5fc85263be3d810bb90e948) | NamanSingh69 |
| 2026-12-27 | [fix(email): read Windows-1252 characters in text labelled iso-8859-1 …](https://github.com/Unstructured-IO/unstructured/commit/854ab745b3f3e2e8ebd226c1e37c4c07ba6af7aa) | Jotis86 |
| 2026-12-27 | [fix(html): keep words and numbers whole in table cells with inline ma…](https://github.com/Unstructured-IO/unstructured/commit/69277b5a9c7ae07666f69832d25b89e014e9a585) | NamanSingh69 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
