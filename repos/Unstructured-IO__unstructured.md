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
| 🐞 **Open issues + PRs** | [359](https://github.com/Unstructured-IO/unstructured/issues) |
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
<sub>2026-12-20 · 11d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 1mo ago</sub>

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
| 2026-12-31 | [feat(chunking): add split_on_sentences to keep sentences whole when s…](https://github.com/Unstructured-IO/unstructured/commit/bf915c6808ee373ec10a034400ab7ea4c36a6137) | tathyasharma |
| 2026-12-31 | [fix(docx): keep the labels of lists numbered with Chinese, Japanese o…](https://github.com/Unstructured-IO/unstructured/commit/548f9edad794c083fc880cb46112e17c0f55770d) | SUNGMYEONGGI |
| 2026-12-31 | [fix: Read JSON and NDJSON with a UTF-8 BOM when encoding="utf-8" is s…](https://github.com/Unstructured-IO/unstructured/commit/bc11ab47033345715b163c298d2e3e98027f8c34) | iamnotokaysinceuleft |
| 2026-12-31 | [fix: retain literal markup in v2 HTML text (#4765)](https://github.com/Unstructured-IO/unstructured/commit/943183402e015017549f9fc1e21e3c74cd02635e) | Afloat16 |
| 2026-12-31 | [fix(cleaners): extract .webp image URLs (#5134)](https://github.com/Unstructured-IO/unstructured/commit/640db5597634b1a0638592b249fe86b353baf71c) | gagan-baghel |
| 2026-12-31 | [fix(text): recognize addresses in Washington, D.C. and in cities with…](https://github.com/Unstructured-IO/unstructured/commit/5f953b8315d8dee1e94fe4b974c30501570828f6) | DungNguyen2203 |
| 2026-12-31 | [fix: honor rounding=0 in metrics helpers (#4852)](https://github.com/Unstructured-IO/unstructured/commit/caf30c23e0050e0c4f73e28ff10aa6fe520dc47d) | feiiiiii5 |
| 2026-12-31 | [fix(docx): keep the labels of lists numbered with Korean letters (#5129)](https://github.com/Unstructured-IO/unstructured/commit/d0b716a507987af4eff3ab051ac939bf41434d8b) | SUNGMYEONGGI |
| 2026-12-31 | [fix(cleaners): recognize space-padded days in email timestamps (#5104)](https://github.com/Unstructured-IO/unstructured/commit/8c07d78d243a1487077b2ebb43367c100c5e8c26) | gubanqi |
| 2026-12-31 | [fix(metrics): promote narrow coordinates before IoU calculations (#4848)](https://github.com/Unstructured-IO/unstructured/commit/da18c4efa839b13d2f25917aa554607477898da8) | Afloat16 |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
