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
| 🐞 **Open issues + PRs** | [228](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0) — 2026-11-29 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 268.5 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · today</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 8d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 10d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-29 | [fix(ci): separate backend builds by full ref (#13564)](https://github.com/mudler/LocalAI/commit/813b895ac2a0e6ddb560e023ec5af42f5d9c604f) | mudler-agent |
| 2026-11-29 | [chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3…](https://github.com/mudler/LocalAI/commit/a86fec80c2ef99e2aafaf9bd0ba4bdf1682679ad) | localai-update-bot[bot] |
| 2026-11-29 | [chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a…](https://github.com/mudler/LocalAI/commit/d1ab7a4dc4d8df2b3129c70b58d6a4af34183b41) | localai-update-bot[bot] |
| 2026-11-28 | [chore(model-gallery): :arrow_up: update checksum (#13551)](https://github.com/mudler/LocalAI/commit/a4c62209b744e778bd8b1a6632f16e85536ddafd) | localai-update-bot[bot] |
| 2026-11-28 | [chore: :arrow_up: Update mudler/parakeet.cpp to `01abde80dd018570f759…](https://github.com/mudler/LocalAI/commit/11c3b6e90896318a4d3b034a8097970e642a06b8) | localai-update-bot[bot] |
| 2026-11-28 | [feat(swagger): update swagger (#13546)](https://github.com/mudler/LocalAI/commit/6cf0c980d1a3a41fba10e42a433b505df7cc2097) | localai-update-bot[bot] |
| 2026-11-28 | [chore: :arrow_up: Update ikawrakow/ik_llama.cpp to `c9643aeba313e38bf…](https://github.com/mudler/LocalAI/commit/1fc2e5141e75709f3f8150f070f7d66be58fc21a) | localai-update-bot[bot] |
| 2026-11-28 | [chore: :arrow_up: Update CrispStrobe/CrispASR to `f5f0e210227b2fc18c5…](https://github.com/mudler/LocalAI/commit/8fa410215bccf9ec42458f48fce9467762643ec8) | localai-update-bot[bot] |
| 2026-11-28 | [test(studio): record refusals before sending 403](https://github.com/mudler/LocalAI/commit/046ae5fcd9a1686b077d1536148385395a530a55) | mudler |
| 2026-11-28 | [fix(addons): do not stop the start when a recorded add-on PID is now …](https://github.com/mudler/LocalAI/commit/f33dd4743dab9a3b500d78cce0ec284b5f685469) | walcz-de |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
