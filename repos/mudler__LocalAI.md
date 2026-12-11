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
| ⭐ **Stars** | 50.8k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [181](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 3% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0) — 2026-12-05 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 292.2 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 6d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 11d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 12d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 21d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 23d ago</sub>

> <p align="center">
>   <em>
> <img width="1920" height="1080" alt="site-release-1920x1080-v3" src="https://github.com/user-attachments/assets/92800193-8455-425c-9972-5955bb6483ae" />
> </em>
> </p>
> Run open models for chat, images, speech and video on your own machines. The API speaks the OpenAI and Anthropic formats. Your team gets chats, files and documents on top, and the assistant can write and run code. 5.0 adds a desktop app, Projects, a Files page, Office documents, a Python sandbox, team sharing and an add-on library, all built on chats that now run on the server.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [ci: read the backend list from .github/backend-index.json (#13807)](https://github.com/mudler/LocalAI/commit/df2b8b66061f64585f1a5676e6253da4115dbfd1) | rapidfix |
| 2026-12-11 | [harden cors-proxy response handling: restrict content types, block do…](https://github.com/mudler/LocalAI/commit/484dfa92d35c51ed33a46fc947819fe3dcb422fe) | rapidfix |
| 2026-12-11 | [fix(llama-cpp): draft on resident mixture-of-experts models while one…](https://github.com/mudler/LocalAI/commit/0ea30d6f36942b4fc3a88c053615eeae3ee0ff59) | mudler |
| 2026-12-11 | [fix(addons): do not keep a lost grant for a waiting agent, regenerate…](https://github.com/mudler/LocalAI/commit/39d9d5ab88148536fb392b415118204b00bc96de) | mudler |
| 2026-12-11 | [fix(ui): accept an oci:// address when adding an add-on library](https://github.com/mudler/LocalAI/commit/35223878ed9c688a8a72dcf2ad72bc08b494f6b7) | mudler |
| 2026-12-11 | [fix(addons): keep an unreviewed agent waiting when another is saved](https://github.com/mudler/LocalAI/commit/5ff1102a9b5f9b57a734baeae93bf7d92afa71ad) | mudler |
| 2026-12-11 | [test(addons): give reminder reports the clock of the specs](https://github.com/mudler/LocalAI/commit/003187294cee6cc6742fc28d98a52bcbbf78becd) | mudler |
| 2026-12-11 | [feat(llama-cpp): run patch 0096 by default on GB10](https://github.com/mudler/LocalAI/commit/86364c9c0329957de9c8d602fd7478725284d742) | mudler |
| 2026-12-11 | [docs(llama-cpp): record that upstream #34348 is not carried](https://github.com/mudler/LocalAI/commit/b61320679922b933e4bef1a9235ca2c823889e41) | mudler |
| 2026-12-11 | [docs(llama-cpp): record the GB10 measurements of patch 0026](https://github.com/mudler/LocalAI/commit/195c83d3df67423f5e7d146c016ff6e3a94c16c9) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
