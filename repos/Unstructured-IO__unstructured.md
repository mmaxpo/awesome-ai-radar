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
| 🐞 **Open issues + PRs** | [372](https://github.com/Unstructured-IO/unstructured/issues) |
| 💻 **Languages** | HTML 85% · Python 14% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `deep-learning` `document-parsing` `machine-learning` `nlp` `ocr` `information-retrieval` `data-pipelines` `ml` `preprocessing` `pdf-to-text` `natural-language-processing` `pdf` `pdf-to-json` `document-image-analysis` `donut` `document-image-processing` `document-parser` `docx` `langchain` `llm` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2022-09-26 |
| 📦 **Latest release** | [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.0 MB |
| 🌐 **Website** | https://www.unstructured.io/ |

## 📦 Recent releases

### [0.27.40](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.40)
<sub>2026-12-20 · 3d ago</sub>

> **What's Changed**
> **Fixes**
> * fix(html): skip HTML comments in the v2 ontology parser by @qued in https://github.com/Unstructured-IO/unstructured/pull/4954
> **Other changes**
> * chore: start 0.27.40-dev after 0.27.39 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4874
> * fix(pdf): align link offsets with decoded text by @Afloat16 in https://github.com/Unstructured-IO/unstructured/pull/4847
> …

### [0.27.39](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.39)
<sub>2026-12-02 · 22d ago</sub>

> **What's Changed**
> **Other changes**
> * chore: start 0.27.39-dev after 0.27.38 release by @ryannikolaidis in https://github.com/Unstructured-IO/unstructured/pull/4855
> * fix(nlp): allow disabling the runtime spaCy model download by @Eapp1e in https://github.com/Unstructured-IO/unstructured/pull/4652
> * fix(html): keep the alt text of an image in a table cell by @Harshil26202 in https://github.com/Unstructured-IO/unstructured/pull/4710
> * fix(csv): read a CSV or TSV filename only from the local filesystem by @cragwolfe in https://github.com/Unstructured-IO/unstructured/pull/4797
> …

### [0.27.38](https://github.com/Unstructured-IO/unstructured/releases/tag/0.27.38)
<sub>2026-11-24 · 29d ago</sub>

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
| 2026-12-24 | [fix(audio): partition non-seekable file streams (#4878)](https://github.com/Unstructured-IO/unstructured/commit/6d334c1474149d64cf0d84bb9965a006f92790ae) | pcbeingused33 |
| 2026-12-24 | [docs: match the case of the code of conduct link (#4955)](https://github.com/Unstructured-IO/unstructured/commit/acbfcf8100176277d2cdac1340d2e425e0a0aa57) | luxiaoyu070 |
| 2026-12-24 | [docs: fix GitHub Docs contributing guidelines link (#4511)](https://github.com/Unstructured-IO/unstructured/commit/5c9a7036584a71538a77368ad3af0edd5209b8c1) | pratikgx |
| 2026-12-24 | [fix(ndjson): preserve source modification time during rehydration (#4…](https://github.com/Unstructured-IO/unstructured/commit/04f0d8de699297e92080b4bbd8abc9b10de1519e) | Zhi-Xiang-Guo |
| 2026-12-24 | [fix(embed): expose vector metadata as interface properties (#4732)](https://github.com/Unstructured-IO/unstructured/commit/13e86fe274dc49bef7e6b0914bde6770cfee6f33) | Afloat16 |
| 2026-12-24 | [fix(embed): default VertexAI embedding model to gemini-embedding-001 …](https://github.com/Unstructured-IO/unstructured/commit/2393a4b1ecfcbd3ce96927e9936b2ea5a0b08cec) | pcbeingused33 |
| 2026-12-24 | [fix: keep server redirect queries separate from initial request param…](https://github.com/Unstructured-IO/unstructured/commit/a21bc7b7ef38e485dd650cef2f48a0e3fed35b6f) | Afloat16 |
| 2026-12-24 | [chore(pdf): remove the pdfminer psparser patch that can no longer app…](https://github.com/Unstructured-IO/unstructured/commit/3fee0f8d7d34f609c96de6589a41c6a772321d3a) | KRRT7 |
| 2026-12-24 | [#3713 fix the wrong file path in README.md (#3714)](https://github.com/Unstructured-IO/unstructured/commit/2cbc861e6ebddad0d55965a1b55e67b792b0de08) | shaofengshi |
| 2026-12-24 | [ci: pin ludeeus/action-shellcheck to a full commit SHA (#4396)](https://github.com/Unstructured-IO/unstructured/commit/37c88359c699d87393b3928913425666edcc1c09) | kobihikri |

[See all commits ↗](https://github.com/Unstructured-IO/unstructured/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Unstructured-IO/unstructured.git
```
