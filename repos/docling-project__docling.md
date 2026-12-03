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
| ⭐ **Stars** | 71.4k |
| 🍴 **Forks** | 5.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/docling-project/docling/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `convert` `documents` `pdf` `tables` `document-parser` `document-parsing` `docx` `html` `markdown` `pdf-converter` `pdf-to-json` `pdf-to-text` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2024-07-09 |
| 📦 **Latest release** | [v2.156.0](https://github.com/docling-project/docling/releases/tag/v2.156.0) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 494.5 MB |
| 🌐 **Website** | https://docling-project.github.io/docling |

## 📦 Recent releases

### [v2.156.0](https://github.com/docling-project/docling/releases/tag/v2.156.0)
<sub>2026-12-02 · today</sub>

> **Feature**
> * Use Granite Docling V2 500m as default VLM preset ([#5693](https://github.com/docling-project/docling/issues/5693)) ([`d7d3c58`](https://github.com/docling-project/docling/commit/d7d3c58a854a84ba8689605f035d496f1477c29d))
> **Fix**
> * **mineru:** Normalize equation delimiters before export ([#5223](https://github.com/docling-project/docling/issues/5223)) ([`086c8d1`](https://github.com/docling-project/docling/commit/086c8d105af27e471357b5c70723a28edbe81f59))
> * Adapt backends and ground truth to docling-core serializer improvements ([#5643](https://github.com/docling-project/docling/issues/5643)) ([`d84605b`](https://github.com/docling-project/docling/commit/d84605b945259fc142368224ec0832a4cb8e9a77))
> **Performance**
> …

### [v2.155.0](https://github.com/docling-project/docling/releases/tag/v2.155.0)
<sub>2026-11-30 · 2d ago</sub>

> **Feature**
> * **vlm:** Add Granite Docling v2 presets (500M, 2B) with MLX, doclang tasks and crop-based layout path ([#5612](https://github.com/docling-project/docling/issues/5612)) ([`cc8aa2b`](https://github.com/docling-project/docling/commit/cc8aa2be71a40ed659cf5321e3e9e1e517bb2856))
> **Fix**
> * **pptx:** Read a chart title linked to a cell ([#5622](https://github.com/docling-project/docling/issues/5622)) ([`01f7db4`](https://github.com/docling-project/docling/commit/01f7db4097b6050e691898d6656b537cbf627540))
> * **table:** Preserve native line cells when word cells are absent ([#5531](https://github.com/docling-project/docling/issues/5531)) ([`68a965c`](https://github.com/docling-project/docling/commit/68a965c936cc0eb978e79d836798169719bde7c3))
> **Documentation**
> …

### [v2.154.0](https://github.com/docling-project/docling/releases/tag/v2.154.0)
<sub>2026-11-26 · 6d ago</sub>

> **Feature**
> * **iwork:** Read number, date and checkbox cells in Pages and Keynote tables ([#5215](https://github.com/docling-project/docling/issues/5215)) ([`1637d24`](https://github.com/docling-project/docling/commit/1637d24d77286edf4208bacd2daf5a148cf474a8))
> **Fix**
> * **ocr:** Make the Tesseract CLI DPI hint optional ([#5564](https://github.com/docling-project/docling/issues/5564)) ([`9e196f7`](https://github.com/docling-project/docling/commit/9e196f7dc29c40afa8d229151d547fe494f6a306))
> * **email:** Keep display name of Exchange sender in .msg files ([#5420](https://github.com/docling-project/docling/issues/5420)) ([`8a3c661`](https://github.com/docling-project/docling/commit/8a3c661fa16aa2dd8caec0a603259152d9269e79))
> * **email:** Strip trailing NUL characters from .msg properties and body ([#5552](https://github.com/docling-project/docling/issues/5552)) ([`490746a`](https://github.com/docling-project/docling/commit/490746a0d2f46cc5d50b93befc8978375e8a9fcf))
> …

### [v2.153.0](https://github.com/docling-project/docling/releases/tag/v2.153.0)
<sub>2026-11-25 · 7d ago</sub>

> **Feature**
> * **pdf:** Expose docling-parse do_char_normalization in PdfBackendOptions ([#5541](https://github.com/docling-project/docling/issues/5541)) ([`3f95a7c`](https://github.com/docling-project/docling/commit/3f95a7cb6ff1f1841315c4b2a2dad6d63ae8a693))
> **Fix**
> * **email:** Follow-up fixes for the 'format=flowed' support ([#5557](https://github.com/docling-project/docling/issues/5557)) ([`0521b43`](https://github.com/docling-project/docling/commit/0521b4334488bfdaa76ecfcdc4a6db7d11792c44))
> * **uspto:** Put table cells with sub- or superscripts in rich cells ([#5236](https://github.com/docling-project/docling/issues/5236)) ([`ec4ac75`](https://github.com/docling-project/docling/commit/ec4ac75d24f81f8f71f855f91ad2c3c204946574))
> * **msword:** Keep the sign of a negative drawing position ([#4292](https://github.com/docling-project/docling/issues/4292)) ([`8dec7e1`](https://github.com/docling-project/docling/commit/8dec7e155e936911cac792cec56b2b01932b1b9c))
> …

### [v2.152.0](https://github.com/docling-project/docling/releases/tag/v2.152.0)
<sub>2026-11-23 · 9d ago</sub>

> **Feature**
> * **pdf:** Cancel queued PDF parsing when conversions stop ([#5456](https://github.com/docling-project/docling/issues/5456)) ([`4c0a96d`](https://github.com/docling-project/docling/commit/4c0a96de53af1032a2f2ac0375fdd7f844672349))
> * **service:** Let the server choose the default pipeline ([#4875](https://github.com/docling-project/docling/issues/4875)) ([`adfdff3`](https://github.com/docling-project/docling/commit/adfdff3426692a736145c3a3e0ac4fc837615d1e))
> * Turn audio/video transcripts and slide media into tracks ([#4752](https://github.com/docling-project/docling/issues/4752)) ([`5182e55`](https://github.com/docling-project/docling/commit/5182e556308958f3ac4762bb7d03a092c2f339c9))
> * **heading-hierarchy:** Read keyword markers of other languages ([#5474](https://github.com/docling-project/docling/issues/5474)) ([`557df04`](https://github.com/docling-project/docling/commit/557df045572672b4cf62a119c5252af49938a10b))
> * **vlm:** Add native MLX support for Nemotron 3.5 Parse ([#4934](https://github.com/docling-project/docling/issues/4934)) ([`825c774`](https://github.com/docling-project/docling/commit/825c77458b4d05ed7071d0789dc8e40ba9d18211))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [chore: bump version to 2.156.0 [skip ci]](https://github.com/docling-project/docling/commit/24b03bbd75eedc45e1213310b076401fe5dd40dd) | github-actions[bot] |
| 2026-12-02 | [perf(vlm): decode Granite Docling v2 on MLX with its MTP heads (#5695)](https://github.com/docling-project/docling/commit/c3d7ba62bd2517ad3e4f58b5767a829d5929be70) | cau-git |
| 2026-12-02 | [fix(mineru): normalize equation delimiters before export (#5223)](https://github.com/docling-project/docling/commit/086c8d105af27e471357b5c70723a28edbe81f59) | matt8s |
| 2026-12-01 | [fix: adapt backends and ground truth to docling-core serializer impro…](https://github.com/docling-project/docling/commit/d84605b945259fc142368224ec0832a4cb8e9a77) | ceberam |
| 2026-12-01 | [feat: use Granite Docling V2 500m as default VLM preset (#5693)](https://github.com/docling-project/docling/commit/d7d3c58a854a84ba8689605f035d496f1477c29d) | dolfim-ibm |
| 2026-11-30 | [chore: bump version to 2.155.0 [skip ci]](https://github.com/docling-project/docling/commit/4335cd36b13d927a3d3bc71d6b08e351251e6ff4) | github-actions[bot] |
| 2026-11-30 | [feat(vlm): add Granite Docling v2 presets (500M, 2B) with MLX, doclan…](https://github.com/docling-project/docling/commit/cc8aa2be71a40ed659cf5321e3e9e1e517bb2856) | nassarofficial |
| 2026-11-28 | [fix(pptx): read a chart title linked to a cell (#5622)](https://github.com/docling-project/docling/commit/01f7db4097b6050e691898d6656b537cbf627540) | chuenchen309 |
| 2026-11-27 | [docs: add security rules for untrusted input to AGENTS.md (#5616)](https://github.com/docling-project/docling/commit/40e490c8d93ef51e4f270feb02c3bb14851f0405) | dolfim-ibm |
| 2026-11-27 | [docs: copy the VLM spec before mutating it in the RTX guide (#5632)](https://github.com/docling-project/docling/commit/6d2b925b57e8cfee111500a09aebff60e9b38033) | VenishPaneliya |

[See all commits ↗](https://github.com/docling-project/docling/commits)

## ⬇️ Get it

```bash
git clone https://github.com/docling-project/docling.git
```
