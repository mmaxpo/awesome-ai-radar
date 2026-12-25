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
| ⭐ **Stars** | 78.1k |
| 🍴 **Forks** | 11.0k |
| 🐞 **Open issues + PRs** | [513](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 55.3 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.6](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.6)
<sub>2026-12-19 · 5d ago</sub>

> **What's Changed**
> This release fixes many crashes, memory errors, endless loops and long run times with crafted images, model files or parameter values. Most of them were found by a security scan and by OSS-Fuzz. All users should update.
> The attached installer for Windows (64 bit) is not signed, so Windows may show a SmartScreen warning when it is started.
> Other notable changes:
> * The LSTM code is faster on ARM64 (NEON, SDOT, i8mm) and on x86_64 (SSE4.1, AVX2, AVX512-VNNI), for recognition and for training.
> * The installer for Windows is built with llvm-mingw and MSYS2, supports `/D=directory` and `/LANGUAGES=list`, and writes the registry entries of a per-user installation to HKCU.
> …

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 28d ago</sub>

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
<sub>2026-07-24 · 5mo ago</sub>

> **What's Changed**
> This release fixes two security advisories and several smaller issues.
> In addition, it provides some smaller updates and improvements:
> * Fix typos by @szepeviktor in https://github.com/tesseract-ocr/tesseract/pull/4497
> * Fix missing closing tags in multi-page PAGE XML output by @stweil with @Copilot in https://github.com/tesseract-ocr/tesseract/pull/4506
> * Fix Apple CMAKE_SYSTEM_PROCESSOR not set when crosscompiling by @ppavacic in https://github.com/tesseract-ocr/tesseract/pull/4503
> …

### [5.5.2](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.2)
<sub>2025-12-26 · 12mo ago</sub>

> **What's Changed**
> * Simplify code for osdetect by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4436
> * Fix and improve configuration for cmake builds by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4437
> * Modernize some for loops and fix some signed/unsigned issues by @stweil in https://github.com/tesseract-ocr/tesseract/pull/4438
> * Cmake optimization with warp2 by @zdenop in https://github.com/tesseract-ocr/tesseract/pull/4452
> * Update checkout action by @rettinghaus in https://github.com/tesseract-ocr/tesseract/pull/4461
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [CI: run nightly builds from one gated workflow and save runner time (…](https://github.com/tesseract-ocr/tesseract/commit/ca358dea5d40c8a24e0738ec808f948db42df7c6) | stweil |
| 2026-12-24 | [Detect NEON dot product and i8mm instructions on Windows ARM64 (#4838)](https://github.com/tesseract-ocr/tesseract/commit/c96141d36dcc34fc3da28d7d31abca9f36f721be) | hasanainshuja |
| 2026-12-21 | [CI: Use UCRT64 instead of MINGW64 for the MSYS2 build (#4824)](https://github.com/tesseract-ocr/tesseract/commit/86c6c547f9377e4e0211509ba9f40203d2e413e6) | stweil |
| 2026-12-21 | [autotools: remove unset RVV_CXXFLAGS from Makefile.am (#4823)](https://github.com/tesseract-ocr/tesseract/commit/ce4c7f5f78c6e3e51a4c52f57915411e62c17201) | stweil |
| 2026-12-21 | [riscv: declare DotProduct asm clobbers and check compiler support (#4…](https://github.com/tesseract-ocr/tesseract/commit/4a503512ac747a6d3a4f7b874c2cd798a00a9f17) | carlosqwqqwq |
| 2026-12-19 | [Create new release 5.5.6](https://github.com/tesseract-ocr/tesseract/commit/fd17c671c51d6f752f5497345b8cd789297042a6) | stweil |
| 2026-12-19 | [viewer: ignore messages which are not valid events](https://github.com/tesseract-ocr/tesseract/commit/f791267da799b2e7f20589ae071728e0e4a75e13) | stweil |
| 2026-12-19 | [Fix crash in the equation detection for a partition without usable blobs](https://github.com/tesseract-ocr/tesseract/commit/39783ba9fc58bd36e9c8c4ad9caf46bdfc975e1f) | stweil |
| 2026-12-19 | [lstm: limit the nesting depth of the networks in a model](https://github.com/tesseract-ocr/tesseract/commit/a11ff032c8596e5b42ea1ab595285d1b2af999af) | stweil |
| 2026-12-19 | [osd: don't score pseudo-scripts which have no score](https://github.com/tesseract-ocr/tesseract/commit/9c96f74eb9e2fbc8f29aa4ff26999d2dce624fed) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
