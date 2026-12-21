# opencv/opencv

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/opencv/opencv)

> Open Source Computer Vision Library

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | The standard computer-vision library (pip install opencv-python) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 92.1k |
| 🍴 **Forks** | 57.2k |
| 🐞 **Open issues + PRs** | [3.0k](https://github.com/opencv/opencv/issues) |
| 💻 **Languages** | C++ 87% · Python 4% · C 3% · CMake 2% · Java 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `opencv` `c-plus-plus` `computer-vision` `deep-learning` `image-processing` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2012-07-19 |
| 📦 **Latest release** | [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — 2026-11-06 |
| 🌿 **Default branch** | `5.x` |
| 💾 **Size** | 565.4 MB |
| 🌐 **Website** | https://opencv.org |

## 📦 Recent releases

### [5.1.0](https://github.com/opencv/opencv/releases/tag/5.1.0) — OpenCV 5.1.0
<sub>2026-11-06 · 1mo ago</sub>

> OpenCV 5.1.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version510).

### [4.14.0](https://github.com/opencv/opencv/releases/tag/4.14.0) — OpenCV 4.14.0
<sub>2026-07-19 · 5mo ago</sub>

> OpenCV 4.14.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4140).
> **NOTE:** Windows-on-Arm binaries have been validated on Qualcomm Snapdragon devices. Devices with private L2 caches, PPL auto-partitioning may fail in some cases. For those, we recommend building with OpenMP and using it instead.

### [5.0.0](https://github.com/opencv/opencv/releases/tag/5.0.0) — OpenCV 5.0.0
<sub>2026-06-06 · 6mo ago</sub>

> OpenCV 5.0.0 released!
> OpenCV 5.0.0 overview: https://opencv.org/opencv-5
> OpenCV 4.x -> 5.x migration guide: https://github.com/opencv/opencv/wiki/OpenCV-4-to-5-migration
> **NOTE:** The original Android SDK  was built with old NDK and includes standard C++ library not properly aligned for devices with 16kb pages. Please use the package with "16kb-page-fix" suffix for Google Play releases.
> **NOTE:** Windows-on-Arm binaries have been validated on Qualcomm Snapdragon devices. Devices with private L2 caches, PPL auto-partitioning may fail in some cases. For those, we recommend building with OpenMP and using it instead.

### [4.13.0](https://github.com/opencv/opencv/releases/tag/4.13.0) — OpenCV 4.13.0
<sub>2025-12-31 · 11mo ago</sub>

> OpenCV 4.13.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4130).

### [4.12.0](https://github.com/opencv/opencv/releases/tag/4.12.0) — OpenCV 4.12.0
<sub>2025-07-02 · 1y ago</sub>

> OpenCV 4.12.0 has been released.
> :hammer_and_wrench: Change log is [here](https://github.com/opencv/opencv/wiki/OpenCV-Change-Logs#version4120).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Merge pull request #31823 from carlosqwqqwq/fix/rvv-flip-negative-code](https://github.com/opencv/opencv/commit/09e7a0e826dcb6d42f0330dda56091a6e3a38195) | asmorkalov |
| 2026-12-21 | [Merge pull request #31825 from carlosqwqqwq/fix/rvv-adaptive-threshol…](https://github.com/opencv/opencv/commit/f32f6ebf1797f22bd0cb9666da8e35f17551a9c8) | asmorkalov |
| 2026-12-21 | [Merge pull request #31838 from vrabaud/harff](https://github.com/opencv/opencv/commit/4d537199f334fefc90e77715b0c452e5a6625e34) | asmorkalov |
| 2026-12-21 | [Include zlib.h only when HAVE_HARFBUZZ](https://github.com/opencv/opencv/commit/48a6fc93aaa0bccfbfb588e06bb984606b38335d) | vrabaud |
| 2026-12-21 | [add ENGINE_OpenVINO (#31264)](https://github.com/opencv/opencv/commit/97c42d398ae180fdc53d58d79b3dc6b2c061c820) | varun-jaiswal17 |
| 2026-12-21 | [hal/riscv-rvv: return CV_HAL_ERROR_NOT_IMPLEMENTED for in-place adapt…](https://github.com/opencv/opencv/commit/3d9de2cd0bfea70ce56ae6ffb949aee4ac26d7f3) | carlosqwqqwq |
| 2026-12-21 | [hal/riscv-rvv: handle all negative flip codes in in-place middle row](https://github.com/opencv/opencv/commit/25b963aec1cf700c90d0e5163b0125a0012d65c5) | carlosqwqqwq |
| 2026-12-20 | [Merge pull request #31764 from hskad/dnn-onnx-constant-int64](https://github.com/opencv/opencv/commit/d3c691a2abe128d05a0f772501002c83ae0fffec) | abhishek-gola |
| 2026-12-20 | [Merge pull request #31807 from sridhar-git05/fix-adjustroi-int-overfl…](https://github.com/opencv/opencv/commit/7a8f6676696f32d4fca5d0ddb3c3f4a854317adb) | abhishek-gola |
| 2026-12-20 | [imgproc: GaussianBlur and warpAffine on cv::accel HIP devices (#31493)](https://github.com/opencv/opencv/commit/29e996c96df61769f24fa217c42857087ed31aaa) | abhishek-gola |

[See all commits ↗](https://github.com/opencv/opencv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opencv/opencv.git
```
