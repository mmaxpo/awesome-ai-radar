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
| 🐞 **Open issues + PRs** | [234](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 270.4 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · today</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · yesterday</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 9d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 11d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [feat(gallery): add Inkling 2 Mini APEX tiers (#13584)](https://github.com/mudler/LocalAI/commit/cd087078284be57eab60b2fe5c7901d6ea2c133d) | mudler-agent |
| 2026-11-30 | [chore: :arrow_up: Update leejet/stable-diffusion.cpp to `b3319c02f7a7…](https://github.com/mudler/LocalAI/commit/6ef1322f9cb229b07ddf2111f54acb263d6a123d) | localai-update-bot[bot] |
| 2026-11-30 | [chore(website): refresh the counters (#13583)](https://github.com/mudler/LocalAI/commit/884ac4bbaeaee43e21d9602108cb6ea60bd3103a) | localai-update-bot[bot] |
| 2026-11-29 | [fix(chat): do not append the evidence source line to an empty answer …](https://github.com/mudler/LocalAI/commit/faea9c73049c4f851cbd8971aeb883dc2e8a9b7f) | walcz-de |
| 2026-11-29 | [feat(swagger): update swagger (#13570)](https://github.com/mudler/LocalAI/commit/b06f2f99a42aab069d8ccbb10a069180683a1edf) | localai-update-bot[bot] |
| 2026-11-29 | [chore(model-gallery): :arrow_up: update checksum (#13578)](https://github.com/mudler/LocalAI/commit/8452f973675c7dc01c11d6f8570ffd9208245dd4) | localai-update-bot[bot] |
| 2026-11-29 | [chore: :arrow_up: Update ggml-org/llama.cpp to `f6d944f6d5d3fd08e2141…](https://github.com/mudler/LocalAI/commit/490c19f91a19808335090f62ad20ea4695127ab7) | localai-update-bot[bot] |
| 2026-11-29 | [chore: :arrow_up: Update 0xShug0/audio.cpp to `1cffad9909ca6fe81472d2…](https://github.com/mudler/LocalAI/commit/5a4b8a6919546a23d97332c7d6163bd813956381) | localai-update-bot[bot] |
| 2026-11-29 | [fix(ui): restore search and scrolling in All chats (#13576)](https://github.com/mudler/LocalAI/commit/cd9e38b4c6229f00f811660a9cc5044112c59c1e) | mudler-agent |
| 2026-11-29 | [fix(launcher): allow add-on grants on loopback (#13575)](https://github.com/mudler/LocalAI/commit/62873a082e0feb7c00e4b4b3187998770ce7adac) | mudler-agent |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
