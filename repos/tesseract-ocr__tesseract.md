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
| ⭐ **Stars** | 77.8k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [509](https://github.com/tesseract-ocr/tesseract/issues) |
| 💻 **Languages** | C++ 95% · CMake 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tesseract` `tesseract-ocr` `ocr` `lstm` `machine-learning` `ocr-engine` `hacktoberfest` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2014-08-12 |
| 📦 **Latest release** | [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.8 MB |
| 🌐 **Website** | https://tesseract-ocr.github.io/ |

## 📦 Recent releases

### [5.5.5](https://github.com/tesseract-ocr/tesseract/releases/tag/5.5.5)
<sub>2026-11-26 · 11d ago</sub>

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
| 2026-12-08 | [Add aarch64 optimizations with NEON, SDOT and i8mm (#4741)](https://github.com/tesseract-ocr/tesseract/commit/9e26afd2c86f7398dd1eea3259ff12c2c6cd1f21) | wuleiwuleiwulei |
| 2026-12-08 | [Add Linux aarch64 CI for the NEON / SDOT / i8mm code (#4752)](https://github.com/tesseract-ocr/tesseract/commit/75df2f8822731d1211e66ae2689441b422969638) | zdenop |
| 2026-12-07 | [ci: Sign Windows binaries, uninstaller and installer with SignPath](https://github.com/tesseract-ocr/tesseract/commit/674f17c99d8da8db0e932450d4e1789d7ff08345) | stweil |
| 2026-12-07 | [Add a code signing policy to README.md](https://github.com/tesseract-ocr/tesseract/commit/32e46ab6e3bd4248ee9f8797b280a27fd32d8a2d) | stweil |
| 2026-12-07 | [Use "images" instead of "pixels" for variables holding Pix images](https://github.com/tesseract-ocr/tesseract/commit/ea183f270f0f26cab0c096cf3d5a09ec000176be) | stweil |
| 2026-12-05 | [Fix typos in variable names](https://github.com/tesseract-ocr/tesseract/commit/043c237ba0027aa836be7a94813dfbded8e24bb1) | stweil |
| 2026-12-05 | [Merge pull request #4750 from JayPokale/fix-typos-20261205](https://github.com/tesseract-ocr/tesseract/commit/c4d116e928d67523963d3cfd2ce6a5a838ebe2d9) | zdenop |
| 2026-12-05 | [Fix typos in comments](https://github.com/tesseract-ocr/tesseract/commit/bab5bedc3ab8c407cbde7fa2bc8059d93576560f) | JayPokale |
| 2026-12-03 | [Don't change the git configuration in nsis/build.sh](https://github.com/tesseract-ocr/tesseract/commit/fe4a1552cad7b466e37a5f614595d13fb0923a4a) | stweil |
| 2026-12-03 | [Don't pass an empty SIGNCODE to makensis](https://github.com/tesseract-ocr/tesseract/commit/25459f75a013e8ce1b1616374d872d12f80d4a29) | stweil |

[See all commits ↗](https://github.com/tesseract-ocr/tesseract/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tesseract-ocr/tesseract.git
```
