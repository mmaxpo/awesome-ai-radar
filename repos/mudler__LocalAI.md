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
| ⭐ **Stars** | 51.2k |
| 🍴 **Forks** | 4.8k |
| 🐞 **Open issues + PRs** | [316](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 315.0 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (f5cfe4a) _(pre-release)_
<sub>2026-12-15 · 15d ago</sub>

> Commit: f5cfe4a85c3730f0aba35a28e9b0156479cbd444
> Date: 2026-12-31T12:30:53Z
> Subject: perf(llama-cpp): draft at every step with one DFlash stream
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 7d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 12d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 26d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 1mo ago</sub>

> **What's Changed**
> **Other Changes**
> * chore: :arrow_up: Update ggml-org/llama.cpp to `115deee8ecfbbacb1ab8a6137b62aac1f2f0724d` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13557
> * chore: :arrow_up: Update 0xShug0/audio.cpp to `4404062fdd5ba6adaac2a3c54d527c35dc974533` by @localai-update-bot[bot] in https://github.com/mudler/LocalAI/pull/13547
> * fix(ci): separate backend builds by full ref by @mudler-agent in https://github.com/mudler/LocalAI/pull/13564
> * feat(trl): add a ROCm 10.1 build of the fine-tuning backend by @walcz-de in https://github.com/mudler/LocalAI/pull/13566
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [perf(llama-cpp): draft at every step with one DFlash stream](https://github.com/mudler/LocalAI/commit/f5cfe4a85c3730f0aba35a28e9b0156479cbd444) | mudler |
| 2026-12-31 | [perf(llama-cpp): use the 4096 prompt chunk on a default load, with th…](https://github.com/mudler/LocalAI/commit/cc068fbcff08d8eb195884640ba06613556306ce) | mudler |
| 2026-12-31 | [fix(ui): style the gallery simulator and move it next to model import…](https://github.com/mudler/LocalAI/commit/3ea6904c40a96266d27b4e3967b70a02b6f17c5c) | mudler-agent |
| 2026-12-31 | [feat: MiniCPM-o 5.5 any-to-any (chat audio output, tools, realtime) o…](https://github.com/mudler/LocalAI/commit/0e8a4dc942a744da4b01a97d0f6231bff6013acd) | mudler-agent |
| 2026-12-31 | [feat(llama-cpp): add the act_type option for --act-type (#14417)](https://github.com/mudler/LocalAI/commit/324a3405341b1684661ada97c667bf5f90ff5189) | rapidfix |
| 2026-12-31 | [fix(ci): Qwen-Image 2.1 Turbo in the model library, host independent …](https://github.com/mudler/LocalAI/commit/e1b33169916b196aa156816d65ef95a4687cd632) | rapidfix |
| 2026-12-31 | [fix(ui): list localai_verify_ids once in the GB10 runtime fixture](https://github.com/mudler/LocalAI/commit/84ca080c3cd0967df1a49fceee0ee27145f39409) | mudler |
| 2026-12-31 | [feat(llama-cpp): pick the tokens of the verify rows on the GPU](https://github.com/mudler/LocalAI/commit/89e4b6859e3ed549d370090ff4ee401233f51e85) | mudler |
| 2026-12-31 | [perf(llama-cpp): use the 4096 prompt chunk with one slot on shared-me…](https://github.com/mudler/LocalAI/commit/4512a944bcf93c88179e0a4af850c4c384f6dc87) | mudler |
| 2026-12-31 | [perf(llama-cpp): run the attention gate fusion on GB10 again (0366)](https://github.com/mudler/LocalAI/commit/5bd8cc39c9eb435d13a300e06fde206aa2c2cd32) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
