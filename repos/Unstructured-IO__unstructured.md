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
| ⭐ **Stars** | 16.1k |
| 🍴 **Forks** | 1.5k |
| 🐞 **Open issues + PRs** | [346](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 82% · Python 17% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 242.3 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 10d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 29d ago</sub>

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
<sub>2026-10-30 · 2mo ago</sub>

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
| 2026-12-31 | [fix: honor rounding=0 in metrics helpers (#4852)](https://github.com/Unstructured-IO/unstructured/commit/caf30c23e0050e0c4f73e28ff10aa6fe520dc47d) | feiiiiii5 |
| 2026-12-31 | [fix(docx): keep the labels of lists numbered with Korean letters (#5129)](https://github.com/Unstructured-IO/unstructured/commit/d0b716a507987af4eff3ab051ac939bf41434d8b) | SUNGMYEONGGI |
| 2026-12-31 | [fix(cleaners): recognize space-padded days in email timestamps (#5104)](https://github.com/Unstructured-IO/unstructured/commit/8c07d78d243a1487077b2ebb43367c100c5e8c26) | gubanqi |
| 2026-12-31 | [fix(metrics): promote narrow coordinates before IoU calculations (#4848)](https://github.com/Unstructured-IO/unstructured/commit/da18c4efa839b13d2f25917aa554607477898da8) | Afloat16 |
| 2026-12-31 | [fix: preserve complete HTML fragments during export (#4763)](https://github.com/Unstructured-IO/unstructured/commit/141a325db5a1084346e11bdbb3cc73160e8ae02d) | Afloat16 |
| 2026-12-31 | [fix(api): preserve an empty document in batch responses (#4737)](https://github.com/Unstructured-IO/unstructured/commit/6ed62380b3a1a35d9a9ec30a30d040b7bd5c6384) | Afloat16 |
| 2026-12-31 | [fix(md): keep footnotes that are a single word or URL (#5003)](https://github.com/Unstructured-IO/unstructured/commit/b196277b9d6a1a108ad9d4b3b390cf8e12cee12c) | kkschauhan |
| 2026-12-29 | [feat(chunking): optionally record the section title of each chunk whe…](https://github.com/Unstructured-IO/unstructured/commit/af6f4ca27de6185ab6430e34b0909126da17fd8c) | Jotis86 |
| 2026-12-29 | [fix(html): keep fieldset, legend and search text apart from the text …](https://github.com/Unstructured-IO/unstructured/commit/07921e636a0b32cb35b7671ed8078c5746691b5e) | Marcello00921 |
| 2026-12-29 | [fix: preserve row boundaries in HtmlTable and spreadsheet text (#5049)](https://github.com/Unstructured-IO/unstructured/commit/bbbd7ed355397aea990d559528143ca44b87d7d5) | shivanshjain456 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
