# tesseract-ocr/tesseract

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tesseract-ocr/tesseract)

> Tesseract Open Source OCR Engine (main repository)

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Classic open-source OCR engine |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 78.0k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [502](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 55.0 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 22d ago</sub>

> **What's Changed**
> This release fixes nine security advisories and many crashes, endless loops and timeouts with crafted images or model files.
> Other notable changes:
> * The layout analysis finds more text: text inside a scan border, between leaders and at the edge of the image, small words between lines of very large text, and rows made from two columns.
> * PDF files get a valid ToUnicode CMap, and two cases of invalid PAGE XML output are fixed.
> * The LSTM code is faster with more SIMD functions for ARM64 and x86_64.
> …

### [5.5.4](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.4)
<sub>2026-10-28 · 1mo ago</sub>

> **What's Changed**
> This release fixes 17 security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * fix build of training tool on windows with VS2022: by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4590
> * arch,viewer: add missing <cstdlib> and <string> by @tachalorah in https://github.com/tesseract-ocr/tesseract/pull/4592
> * Fix recursive static initialization in SIMDDetect::GetDetector() by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4598
> …

### [5.5.3](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.3)
<sub>2026-07-24 · 4mo ago</sub>

> **What's Changed**
> This release fixes two security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * Fix typos by @szepeviktor in https://github.com/tesseract-ocr/tesseract/pull/4497
> * Fix missing closing tags in multi-page PAGE XML output by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4506
> * Fix Apple CMAKE_SYSTEM_PROCESSOR not set when crosscompiling by @ppavacic in https://github.com/tesseract-ocr/tesseract/pull/4503
> …

### [5.5.2](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.2)
<sub>2025-12-26 · 11mo ago</sub>

> **What's Changed**
> * Simplify code for osdetect by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4436
> * Fix and improve configuration for cmake builds by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4437
> * Modernize some for loops and fix some signed/unsigned issues by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4438
> * Cmake optimization with warp2 by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4452
> * Update checkout action by @rettinghaus in https://github.com/tesseract-ocr/tesseract/pull/4461
> …

### [5.5.1](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.1)
<sub>2025-05-25 · 1y ago</sub>

> **What's Changed**
> * Fix linear congruential random number generator by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4357
> * Make list classes templated by @egorpugin in https://github.com/tesseract-ocr/tesseract/pull/4356
> * add cli `-c` parameter(s) to init vectors by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4363
> * handle colormaps correctly by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4369
> * use constexpr for kDawgMagicNumber by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4378
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Reject invalid files with pre-adapted templates](https://github.com/tesseract-ocr/tesseract/commit/90a44fa8b5b087494cc8c100c53b040106cc66ca) | stweil |
| 2026-12-19 | [Reject training checkpoints with wrong array sizes](https://github.com/tesseract-ocr/tesseract/commit/d16e83b1cc4031ed8e8defdd65c937bd52636f38) | stweil |
| 2026-12-19 | [Keep the boxes of a tab vector sorted by their bottom in ExtendToBox](https://github.com/tesseract-ocr/tesseract/commit/0c5843881593123ed9aa9e9ff76fe88a7d2467bf) | stweil |
| 2026-12-19 | [Apply the parameter dotproduct before the model is loaded](https://github.com/tesseract-ocr/tesseract/commit/98b6e68d8765fdd27de3bc431687b56b4faf504c) | stweil |
| 2026-12-19 | [nsis: Select the default language for all regions of a language](https://github.com/tesseract-ocr/tesseract/commit/1a30b55f4900d59f0cbeb5a4dd92b4cb9dbe0d78) | stweil |
| 2026-12-19 | [nsis: Fix wrong default languages in the installer for Windows](https://github.com/tesseract-ocr/tesseract/commit/9fb179f4b5de4e363931dcad49c4044387f2b799) | stweil |
| 2026-12-19 | [Don't take faintly printed text for an image in the layout analysis](https://github.com/tesseract-ocr/tesseract/commit/846d5542b1a5b8d43f915520e7c14bb03561ab02) | stweil |
| 2026-12-19 | [Keep the font tables of the model when reading adapted templates](https://github.com/tesseract-ocr/tesseract/commit/96670f4e52e1826f88e598d574150146c3d265af) | stweil |
| 2026-12-19 | [Count the labelled words in Tesseract::TidyUp](https://github.com/tesseract-ocr/tesseract/commit/cfa176b28b07bce2b8cb5236d8a78dd403c20ab8) | stweil |
| 2026-12-19 | [Reduce scope of local variables in wordrec (reported by Codacy)](https://github.com/tesseract-ocr/tesseract/commit/c3173d69b6f139c1c787aedfbf802b8e33f14d34) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
