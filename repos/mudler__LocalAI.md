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
| ⭐ **Stars** | 50.9k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [192](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · TypeScript 2% · C++ 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0) — 2026-12-05 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 295.7 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 8d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 13d ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

### [v5.1.0](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)
<sub>2026-11-29 · 14d ago</sub>

> <img width="1920" height="1080" alt="localai-5 1-release-banner" src="https://github.com/user-attachments/assets/ef59a583-86cf-4bb4-a8c2-aca35141016c" />
> LocalAI 5.1.0 is out!
> Pair your phone with your LocalAI server and use its Web UI from Android. On the server, llama.cpp can keep short chats moving while another request reads a long prompt.
> **Highlights:**
> - 📱 Android client ( experimental ) : Connect the Android client by URL or scan a one-time pairing invite. Models stay on the server.
> - 🌐 p2p: Invite and revoke individual peers instead of sharing one network token across machines.
> …

### [v5.0.1](https://github.com/mudler/LocalAI/releases/tag/v5.0.1)
<sub>2026-11-20 · 23d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat(rocm): build the hipblas images on ROCm 10.1 by default by @walcz-de in https://github.com/mudler/LocalAI/pull/13169
> * feat(ui): call the middle network choice Custom and show its domains by @mudler-agent in https://github.com/mudler/LocalAI/pull/13294
> * feat(launcher): show desktop notifications for the server inbox by @mudler-agent in https://github.com/mudler/LocalAI/pull/13298
> * feat(i18n): add Bangla (bn) translation for React UI and add-ons by @AnythingLinux in https://github.com/mudler/LocalAI/pull/13304
> …

### [v5.0.0](https://github.com/mudler/LocalAI/releases/tag/v5.0.0)
<sub>2026-11-18 · 25d ago</sub>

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
| 2026-12-13 | [fix(backends): build the L4T CUDA 13 ggml Go backends with sm_110 ker…](https://github.com/mudler/LocalAI/commit/077f2948f49dbb8d9f506fdbba3e684d7332f082) | mauro-agent |
| 2026-12-13 | [fix(addons): keep other services responsive during upgrades](https://github.com/mudler/LocalAI/commit/d3663ad865dd36beab314d99eb55c2a200dba469) | mudler |
| 2026-12-13 | [docs: update legacy go-skynet/LocalAI links to mudler/LocalAI (#13840)](https://github.com/mudler/LocalAI/commit/863adc2ac999963385f12aa198d139523c3ec5f4) | qingyang0322-ai |
| 2026-12-13 | [feat(llama-cpp): keep a conversation that another one forks](https://github.com/mudler/LocalAI/commit/386e7ae19903309b86113c2b977732c33c77a1a9) | mudler |
| 2026-12-13 | [chore: :arrow_up: Update ikawrakow/ik_llama.cpp to `791709b2e9d968933…](https://github.com/mudler/LocalAI/commit/0da62115dd42d39f69de1e659445c62bada3a401) | localai-update-bot[bot] |
| 2026-12-13 | [docs(llama-cpp): record llama.cpp#34122 as measured and not carried](https://github.com/mudler/LocalAI/commit/9a6d46fdc9513110c661ad8a90e20cae26a8c0e2) | mudler |
| 2026-12-13 | [test(addons): update the spec inventory](https://github.com/mudler/LocalAI/commit/acce67cfef8e3288900b5352ba3d035d6916cbee) | mudler |
| 2026-12-13 | [docs(llama-cpp): record draft acceptance with patch 0015](https://github.com/mudler/LocalAI/commit/693e87b494d935703d17a966477ecb1ff38018ad) | mudler |
| 2026-12-13 | [docs(sandbox): say that a shared tree is not hidden from root](https://github.com/mudler/LocalAI/commit/394db12c3dbe2161c2062ebc891e33f44acdd44f) | mudler |
| 2026-12-13 | [fix(sandbox): do not turn on sharing for KVM from an earlier choice](https://github.com/mudler/LocalAI/commit/2c1ba5834226e67b9701d9d2aa10d25f86798e24) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
