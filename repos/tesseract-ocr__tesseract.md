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
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [504](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-10 (yesterday) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.6 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 15d ago</sub>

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
| 2026-12-10 | [Limit the work of fix_noisy_space_list for a word](https://github.com/tesseract-ocr/tesseract/commit/ab058d3919ba69074853afb4479a004bc1fc58cb) | stweil |
| 2026-12-10 | [Count the unigrams of an n-gram as permuter attempts](https://github.com/tesseract-ocr/tesseract/commit/dad7b641f89606f146601018ea0edf98c2b04746) | stweil |
| 2026-12-10 | [Compute the largest shape of the shape table only once](https://github.com/tesseract-ocr/tesseract/commit/7ed7587d87708b20149d93d5550e94a7fce638e7) | stweil |
| 2026-12-10 | [Fix memory leaks in baseapi_test when a model is missing (#4779)](https://github.com/tesseract-ocr/tesseract/commit/6fdf0b461400daf41d7c2549ec333b26e6b0d103) | stweil |
| 2026-12-10 | [Fix read beyond a variable when writing font spacing information](https://github.com/tesseract-ocr/tesseract/commit/550752da41c6d4ff9b465966cd69ce0ca432a598) | stweil |
| 2026-12-10 | [Fix the names of the zone, text and box files for OSD and training](https://github.com/tesseract-ocr/tesseract/commit/5ea8f4104dc1d1e5c3b7fdd80cae7ae66b524b97) | stweil |
| 2026-12-09 | [Restore the parameters after a retry from a backup in memory (#4759)](https://github.com/tesseract-ocr/tesseract/commit/836d71a678752c3e23d240855efe7ac2b09a7878) | stweil |
| 2026-12-09 | [Don't encode the line images for the recognition as PNG (#4767)](https://github.com/tesseract-ocr/tesseract/commit/961df59ed214ee5c9ffef9171574d67bcfcc71b7) | stweil |
| 2026-12-09 | [Fix PageIterator::GetImage for a rectangle which does not start at 0,…](https://github.com/tesseract-ocr/tesseract/commit/5665bfd1b5d109ff8ec006023bfa6d161e634b42) | thejesh23 |
| 2026-12-09 | [Fix null pointer dereference in ReadNormProtos](https://github.com/tesseract-ocr/tesseract/commit/2a6ce08e8f4a24e7d5933213e0fbbd170bbc5086) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
