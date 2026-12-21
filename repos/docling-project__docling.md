# docling-project/docling

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/docling-project/docling)

> Get your documents ready for gen AI

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Convert PDFs/Office docs into AI-ready structured data (IBM) |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 72.2k |
| 🍴 **Forks** | 5.7k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/docling-project/docling/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `convert` `documents` `pdf` `tables` `document-parser` `document-parsing` `docx` `html` `markdown` `pdf-converter` `pdf-to-json` `pdf-to-text` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2024-07-09 |
| 📦 **Latest release** | [v2.159.1](https://github.com/docling-project/docling/releases/tag/v2.159.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 561.3 MB |
| 🌐 **Website** | https://docling-project.github.io/docling |

## 📦 Recent releases

### [v2.159.1](https://github.com/docling-project/docling/releases/tag/v2.159.1)
<sub>2026-12-16 · 4d ago</sub>

> **Fix**
> * **models:** Align table cell grid offsets with cell geometry ([#4088](https://github.com/docling-project/docling/issues/4088)) ([`84ea4b8`](https://github.com/docling-project/docling/commit/84ea4b8b212ba2a9545485ab654b6970bbad824d))
> * **mediawiki:** Render a redirect page as a link to its target ([#5956](https://github.com/docling-project/docling/issues/5956)) ([`bae625a`](https://github.com/docling-project/docling/commit/bae625a44b343d929b9a1e72c1a9007482c6d1fd))
> * **asciidoc:** Open listing and literal blocks on four or more delimiters ([#5045](https://github.com/docling-project/docling/issues/5045)) ([`0f7640a`](https://github.com/docling-project/docling/commit/0f7640a0cc3d079c25327854cb67854a4d2644c5))
> * **mediawiki:** Close unclosed quotes at line end ([#5823](https://github.com/docling-project/docling/issues/5823)) ([`64898c1`](https://github.com/docling-project/docling/commit/64898c1d6c4bb0ce3ad0afb79469b9d8cf1ef715))
> * **tests:** Stop triggering LayoutOptions deprecation warning ([#5183](https://github.com/docling-project/docling/issues/5183)) ([`180f9de`](https://github.com/docling-project/docling/commit/180f9de72daf20f7c5d04a336f8dc7438d3f6910))
> …

### [v2.159.0](https://github.com/docling-project/docling/releases/tag/v2.159.0)
<sub>2026-12-14 · 7d ago</sub>

> **Feature**
> * **service:** Create service models for extraction APIs ([#4218](https://github.com/docling-project/docling/issues/4218)) ([`a6f2a91`](https://github.com/docling-project/docling/commit/a6f2a9112d9590cdb10d144b4aa8c32acb533d88))
> **Fix**
> * **latex:** Keep ties, dashes and quotes typed as ~ -- --- `` '' ([#5578](https://github.com/docling-project/docling/issues/5578)) ([`8020a63`](https://github.com/docling-project/docling/commit/8020a63ab69d73335a8f2d50ff5a58f24eca3fb4))
> * **latex:** Decode a source with a byte-order mark in its encoding ([#5859](https://github.com/docling-project/docling/issues/5859)) ([`0f18def`](https://github.com/docling-project/docling/commit/0f18deff0c952840a599b8718a646b95865d2171))
> * **latex:** Drop index entries and resolve glossary macros ([#5750](https://github.com/docling-project/docling/issues/5750)) ([`ea2a13c`](https://github.com/docling-project/docling/commit/ea2a13c35b219d83a1c5ace80a8130b4c81b0f37))
> …

### [v2.158.0](https://github.com/docling-project/docling/releases/tag/v2.158.0)
<sub>2026-12-10 · 10d ago</sub>

> **Feature**
> * **asr:** Add a preset registry and per-request ASR options ([#5546](https://github.com/docling-project/docling/issues/5546)) ([`54bf06c`](https://github.com/docling-project/docling/commit/54bf06cba7bed67b9fdfc5cee71a93a339285f79))
> * **iwork:** Read text boxes and cell comments in Numbers ([#5771](https://github.com/docling-project/docling/issues/5771)) ([`364924e`](https://github.com/docling-project/docling/commit/364924e5766a58c20ec6ac01cf45532c3f4a5f51))
> **Fix**
> * **latex:** Parse \multicolumn and \multirow spans from AST ([#5725](https://github.com/docling-project/docling/issues/5725)) ([`582b59c`](https://github.com/docling-project/docling/commit/582b59c003ac375699246d35eca2566eecedfd12))
> * **latex:** Don't add an empty row after a trailing row break ([#5018](https://github.com/docling-project/docling/issues/5018)) ([`2e82b1c`](https://github.com/docling-project/docling/commit/2e82b1c6aab278082210611e7ce1dbdf6429c854))
> …

### [v2.157.0](https://github.com/docling-project/docling/releases/tag/v2.157.0)
<sub>2026-12-08 · 13d ago</sub>

> **Feature**
> * **forms:** Key form fields with a trained classifier ([#5712](https://github.com/docling-project/docling/issues/5712)) ([`dd1a6ec`](https://github.com/docling-project/docling/commit/dd1a6ec60074bfedc70b6abf484896bcfc1ae85d))
> * **xml:** Add wikitext xml backend ([#5536](https://github.com/docling-project/docling/issues/5536)) ([`c58d312`](https://github.com/docling-project/docling/commit/c58d312a0eaaecaa94401ed7e566b99141c1c0d8))
> * **xlsx:** Render elapsed-time number formats ([#5647](https://github.com/docling-project/docling/issues/5647)) ([`673cfc7`](https://github.com/docling-project/docling/commit/673cfc7e213a2f84b1be1a135a0b25a79f8c15c4))
> **Fix**
> * **docx,xlsx,pptx:** Keep every level of multi-level chart categories ([#5683](https://github.com/docling-project/docling/issues/5683)) ([`a0bd015`](https://github.com/docling-project/docling/commit/a0bd0155522ad8d058d78a642f65b7fb4335a652))
> …

### [v2.156.0](https://github.com/docling-project/docling/releases/tag/v2.156.0)
<sub>2026-12-02 · 19d ago</sub>

> **Feature**
> * Use Granite Docling V2 500m as default VLM preset ([#5693](https://github.com/docling-project/docling/issues/5693)) ([`d7d3c58`](https://github.com/docling-project/docling/commit/d7d3c58a854a84ba8689605f035d496f1477c29d))
> **Fix**
> * **mineru:** Normalize equation delimiters before export ([#5223](https://github.com/docling-project/docling/issues/5223)) ([`086c8d1`](https://github.com/docling-project/docling/commit/086c8d105af27e471357b5c70723a28edbe81f59))
> * Adapt backends and ground truth to docling-core serializer improvements ([#5643](https://github.com/docling-project/docling/issues/5643)) ([`d84605b`](https://github.com/docling-project/docling/commit/d84605b945259fc142368224ec0832a4cb8e9a77))
> **Performance**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(xbrl): refuse a malformed reference URL instead of aborting the l…](https://github.com/docling-project/docling/commit/21103b7cee765d54e070a1d04af859c0f9337330) | leninworld |
| 2026-12-21 | [fix(jats): preserve authored figure alternative text (#5907)](https://github.com/docling-project/docling/commit/4f5052c6dd3e20824240cb2fa9b22b8fbfd91f8f) | carlomarmo |
| 2026-12-21 | [fix(jats): retain nested sections in structured abstracts (#5916)](https://github.com/docling-project/docling/commit/ab817785f15888621adfd65442bc6eef6a04b6c8) | DivyamTalwar |
| 2026-12-21 | [fix(jats): preserve grouped table footnotes (#5905)](https://github.com/docling-project/docling/commit/d65c94bccb81e071ee93e7f6a651a61e4c9e4a21) | carlomarmo |
| 2026-12-21 | [fix(jats): preserve explicit uri link targets (#5967)](https://github.com/docling-project/docling/commit/9fab9172e228e56167d2736df7e9ef081d1afc97) | carlomarmo |
| 2026-12-21 | [fix(latex): emit theorem and proof headings with text formatting (#5754)](https://github.com/docling-project/docling/commit/e9957fb969c8dc170386308da6db2aea81a52679) | xixi-box |
| 2026-12-21 | [fix(latex): read \paragraph and \part titles as headings (#5188)](https://github.com/docling-project/docling/commit/de6ad88d3840a24ed0c2c8b28abef1e946dfce45) | Fahmid-Arman |
| 2026-12-21 | [fix(latex): keep the tabular position and column spec out of the cell…](https://github.com/docling-project/docling/commit/9037c05d4c74ecfa761dce9821499619976d9e8e) | SanyamWadhwa07 |
| 2026-12-21 | [fix(latex): keep words apart across spacing and page macros (#5774)](https://github.com/docling-project/docling/commit/1a8a9b6c8ad9dcfc2dcad91ccd6b179f357ecfaa) | xixi-box |
| 2026-12-21 | [fix(latex): keep table color arguments out of the cell text (#6069)](https://github.com/docling-project/docling/commit/726d18e29129b30e1befa9aa9ed245e62a455eb1) | SanyamWadhwa07 |

[See all commits ↗](https://github.com/docling-project/docling/commits)

## ⬇️ Get it

```bash
git clone https://github.com/docling-project/docling.git
```
