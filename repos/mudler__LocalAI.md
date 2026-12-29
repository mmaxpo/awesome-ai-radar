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
| 🐞 **Open issues + PRs** | [265](https://github.com/mudler/LocalAI/issues) |
| 💻 **Languages** | Go 72% · JavaScript 17% · C++ 3% · TypeScript 2% · CSS 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llama` `ai` `llm` `stable-diffusion` `api` `tts` `musicgen` `audio-generation` `image-generation` `text-generation` `rerank` `distributed` `libp2p` `decentralized` `object-detection` `mcp` `agents` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2023-03-18 |
| 📦 **Latest release** | [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 315.0 MB |
| 🌐 **Website** | https://localai.io |

## 📦 Recent releases

### [dev-master](https://github.com/mudler/LocalAI/releases/tag/dev-master) — Development build (642b287) _(pre-release)_
<sub>2026-12-15 · 13d ago</sub>

> Commit: 642b287d66f9861789d86814b449c7316f2ca049
> Date: 2026-12-29T10:16:04Z
> Subject: fix(ui): wrap the text of the summary boxes instead of cutting it
> This is an unsupported development build of the master branch. Use a release for anything that matters.

### [v5.3.1](https://github.com/mudler/LocalAI/releases/tag/v5.3.1)
<sub>2026-12-23 · 5d ago</sub>

> LocalAI 5.3.1 is out!
> A patch release for 5.3.0. It fixes high host memory use in the llama.cpp backend and collects fixes for the APIs, gallery installs and several backends.
> **Highlights:**
> - 🧠 llama.cpp leaves room for the prompt cache and checkpoints before it keeps a large table in RAM.
> - ⚡ **Use plain upstream llama.cpp** no longer reads prompts slower than stock llama.cpp on some NVIDIA GPUs.
> - 🪟 The Windows llama.cpp backend builds again.
> …

### [v5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)
<sub>2026-12-18 · 10d ago</sub>

> <p align="center">
>   <em><img width="1600" height="640" alt="header-banner" src="https://github.com/user-attachments/assets/e591078d-9e1c-4100-a206-77d189242242" /></em>
> </p>
> LocalAI 5.3.0 is out!
> llama.cpp reads prompts faster on supported hardware and now drafts in more situations without extra setup. Saved agents can take work from a chat, ask you a question, and wait for your answer, while the new Workers pages show what your machines are doing as they do it.
> **Highlights:**
> …

### [v5.2.0](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
<sub>2026-12-05 · 24d ago</sub>

> <h1 align="center">
>   <br>
> <img width="1920" height="1080" alt="localai-5 2-release-banner (1)" src="https://github.com/user-attachments/assets/13a1eeaf-4f90-4294-a74e-66fee6846128" />
>   <br>
>   <br>
> </h1>
> …

### [v5.1.1](https://github.com/mudler/LocalAI/releases/tag/v5.1.1)
<sub>2026-11-30 · 28d ago</sub>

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
| 2026-12-29 | [fix(ci): retry apt-get update without the lz4 and xz indexes](https://github.com/mudler/LocalAI/commit/a95f93402cea4da85201d105f5feb21df7379878) | mudler |
| 2026-12-29 | [fix(ui): wrap the text of the summary boxes instead of cutting it](https://github.com/mudler/LocalAI/commit/642b287d66f9861789d86814b449c7316f2ca049) | mudler |
| 2026-12-29 | [feat(ui): make Workers the one page for machines (#14339)](https://github.com/mudler/LocalAI/commit/ca3424c9f18197428bcf16ea85dcd1673fd5cf26) | mudler-agent |
| 2026-12-29 | [feat(llama-cpp): keep the in-place convolution with a drafter loaded](https://github.com/mudler/LocalAI/commit/a04e926a4597f80b43772cfc1f3e8bfd9bf48c16) | mudler |
| 2026-12-29 | [fix(llama-cpp): report token usage for streamed plain prompts](https://github.com/mudler/LocalAI/commit/2779b0eb146554f69d5c8704b552e97874ce628d) | mudler |
| 2026-12-29 | [feat(tinyasr): add a CPU speech recognition backend and its models (#…](https://github.com/mudler/LocalAI/commit/0d4d5372ccbde6174e6623985ea570dea0185f06) | mudler-agent |
| 2026-12-29 | [test(ui): hold the online search answer until the loading state is seen](https://github.com/mudler/LocalAI/commit/cc63351e16f9483bfce74b7cb8001bb8d00a9d84) | mudler |
| 2026-12-29 | [test(ui): allow sub-pixel rounding in the phone tap target check](https://github.com/mudler/LocalAI/commit/243f07ef2dac99e1944cfa7ae7971e6d3c0c8f9a) | mudler |
| 2026-12-29 | [fix(ui): restore the original config without a ReferenceError](https://github.com/mudler/LocalAI/commit/0066c999e21ce5969d05d0441ed033b72ec404e3) | mudler |
| 2026-12-29 | [test(addons): drop the duplicate gallery-ui case](https://github.com/mudler/LocalAI/commit/3284cf2b014bd5e88faac0c7a303391d19cb66fc) | mudler |

[See all commits ↗](https://github.com/mudler/LocalAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mudler/LocalAI.git
```
