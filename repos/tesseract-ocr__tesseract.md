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
| ⭐ **Stars** | 77.9k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [512](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-14 (yesterday) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.6 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 19d ago</sub>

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
| 2026-12-14 | [Fix output of tesserr after a change of debug_file (#4796)](https://github.com/tesseract-ocr/tesseract/commit/edf18e3da00c9c089282d959ef72f8e767424ada) | stweil |
| 2026-12-14 | [nsis: Support /D=directory and add /LANGUAGES=list for the installer](https://github.com/tesseract-ocr/tesseract/commit/29a8de616f2bab00e67cf6aff180a76e81d6b8a0) | stweil |
| 2026-12-14 | [nsis: Sort the additional languages of the installer by name (#4799)](https://github.com/tesseract-ocr/tesseract/commit/b86e3012e4d3b71045366140412940316cc933ac) | stweil |
| 2026-12-14 | [nsis: Write registry entries of a per-user installation to HKCU (#4778)](https://github.com/tesseract-ocr/tesseract/commit/19ab4fa34d805e1abce4c98392c1a277df6000b7) | stweil |
| 2026-12-14 | [Build libtiff without JBIG for the installer for Windows (#4794)](https://github.com/tesseract-ocr/tesseract/commit/23a413f46b25daac48dd07ee068953c68b459a74) | stweil |
| 2026-12-14 | [CI: Cache the files downloaded for the Windows installer (#4793)](https://github.com/tesseract-ocr/tesseract/commit/eb14a3059aac8010a1b5079510640e57e91f02ae) | stweil |
| 2026-12-13 | [Make the SSE4.1 kernel for integer matrices faster (#4790)](https://github.com/tesseract-ocr/tesseract/commit/1a8d209247850f343eb26a4ef33bde3d47b6d108) | stweil |
| 2026-12-12 | [Keep the table of maxima in Maxpool only for training (#4761)](https://github.com/tesseract-ocr/tesseract/commit/18ec4f3f241ac642625029d6120f12bf2e254ac9) | stweil |
| 2026-12-12 | [hocr: use right and bottom coordinates for ocr_page bbox (#4737)](https://github.com/tesseract-ocr/tesseract/commit/8e94d85c575332f4aae14534245836f8f657ec58) | lingyicute |
| 2026-12-12 | [training: reject a network specification with a layer which fails (#4…](https://github.com/tesseract-ocr/tesseract/commit/e1492c9bbadc637820426fe0cf66ec617672ba28) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
