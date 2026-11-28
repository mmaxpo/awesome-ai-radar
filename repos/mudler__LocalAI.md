# mudler/LocalAI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/mudler/LocalAI)

> LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU required.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Self-hosted OpenAI-compatible engine for LLMs, voice, image |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 50.6k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [230](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1) — 2026-11-20 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 269.0 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 7d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 9d ago</sub>

> <p align="center">
>   <em>
> <img width="1920" height="1080" alt="site-release-1920x1080-v3" src="https://github.com/user-attachments/assets/92800193-8455-425c-9972-5955bb6483ae" />
> </em>
> </p>
> Run open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and Anthropic formats. Your team gets chats, files and documents on top, and the assistant can write and run code. 5.0 adds a desktop app, Projects, a Files page, Office documents, a Python sandbox, team sharing and an add-on library, all built on chats that now run on the server.
> …

### [v4.12.1](https://github.com/mudler/LocalAI/releases/tag/v4.12.1)
<sub>2026-10-23 · 1mo ago</sub>

> Patch release v4.12.1. Security fix only.
> **Security**
> - Hardened the external URL policy for user-supplied URLs (chat vision image/audio/video URLs, image and audio endpoints). Redirect targets are now validated on every hop, 100.64.0.0/10 and 0.0.0.0/8 are treated as non-public, and the connection goes to the address that was validated. See #12853. Credits to @spicysharkco for the discovery.
> **Full Changelog**: https://github.com/mudler/LocalAI/compare/v4.12.0...v4.12.1

### [v4.12.0](https://github.com/mudler/LocalAI/releases/tag/v4.12.0)
<sub>2026-10-22 · 1mo ago</sub>

> **🎉 LocalAI 4.12.0 Release! 🚀**
> <h1 align="center">
>   <br>
>   <img height="300" src="https://raw.githubusercontent.com/mudler/LocalAI/refs/heads/master/core/http/static/logo.png">
>   <br>
>   <br>
> …

### [v4.11.0](https://github.com/mudler/LocalAI/releases/tag/v4.11.0)
<sub>2026-10-02 · 1mo ago</sub>

> **🎉 LocalAI 4.11.0 Release! 🚀**
> <h1 align="center">
>   <br>
>   <img height="300" src="https://raw.githubusercontent.com/mudler/LocalAI/refs/heads/master/core/http/static/logo.png">
>   <br>
>   <br>
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [fix(triggers): count scheduled times per local day for cost estimates](https://github.com/mudler/LocalAI/commit/06e66046150e52878b55d65c7938ac0228aa48ac) | mudler |
| 2026-11-28 | [test(studio): abort canceled fake token responses](https://github.com/mudler/LocalAI/commit/ef892141e54b06296cf376dd759ed662525cca2a) | mudler |
| 2026-11-28 | [ci: run llama.cpp gRPC E2E when its test recipes change](https://github.com/mudler/LocalAI/commit/0e1fc183c2fdb8c40eb8a4d1c5b41a0467c04a3d) | mudler |
| 2026-11-28 | [docs(quickstart): reuse the homepage download picker](https://github.com/mudler/LocalAI/commit/a92271b38d2b4887b4634fe1ef8da4b7cb2a31f4) | mudler |
| 2026-11-28 | [docs(quickstart): put app downloads first](https://github.com/mudler/LocalAI/commit/3ca5cfdbc84db4e6fea411e4fff2d487f29be9d3) | mudler |
| 2026-11-28 | [test(plugins): reset preview tokens and inspections in PostgreSQL fix…](https://github.com/mudler/LocalAI/commit/f026d88a2002522ede68d315f6050da37adb07f8) | mudler |
| 2026-11-28 | [fix(launcher): let Electron find its macOS helpers](https://github.com/mudler/LocalAI/commit/0195f0b36f465c0278d030bc073587b45cdbe44b) | mudler |
| 2026-11-28 | [test(llama-cpp): exercise the prefill budget on the paged probe](https://github.com/mudler/LocalAI/commit/26d153d2f3dc667ca74eefef352b443ecf861640) | mudler |
| 2026-11-28 | [test(content): guard case collisions on case-insensitive volumes](https://github.com/mudler/LocalAI/commit/bfe0c93fd2512ea48c15ecc586bf3685baaa1d5b) | mudler |
| 2026-11-27 | [chore: :arrow_up: Update ggml-org/llama.cpp to `8e23278c7c36f4429fb23…](https://github.com/mudler/LocalAI/commit/8249bb94e7e75834a939f30749cbc26c973e2c6e) | localai-update-bot[bot] |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
