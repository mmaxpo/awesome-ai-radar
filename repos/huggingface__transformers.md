# huggingface/transformers

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/huggingface/transformers)

> 🤗 Transformers: the model-definition framework for state-of-the-art machine learning models in text, vision, audio, and multimodal models, for both inference and training. 

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | The model-definition library behind most open models |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 169.8k |
| 🍴 **Forks** | 35.4k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 578.4 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · today</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 4d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 5d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 6d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 14d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Pad variable image crops in pipeline batching (#51497)](https://github.com/huggingface/transformers/commit/792ede79eb2321ebc15150ff5774f340d6525848) | BlazeSR10hawk |
| 2026-12-08 | [[Pipelines] Reject multi-sequence zero-shot inputs passed as one item…](https://github.com/huggingface/transformers/commit/a7791499514205a595b2ca7748d0704ab9cf37b3) | jipeng6036-del |
| 2026-12-08 | [Let Gemma 4 Unified run text-only inputs with Flash Attention on its …](https://github.com/huggingface/transformers/commit/c11c14b5dd7e4039130322889e67c1ff69da7473) | albertvillanova |
| 2026-12-08 | [Respect Mamba2 time-step limits during cached decoding (#50939)](https://github.com/huggingface/transformers/commit/9623b2cc25c97dc0f04241553af9a03c231b1a4b) | taking-lying-flat |
| 2026-12-08 | [Restore the CI dashboard badge when a PR description edit removes it …](https://github.com/huggingface/transformers/commit/ed2cd1f4febbf842ab523a646d592fc749d51143) | tarekziade |
| 2026-12-08 | [Part 1 - split tests into smaller classes (#51825)](https://github.com/huggingface/transformers/commit/eb51461bd0f9510663fb2e7a0bc73dbd29222d7e) | zucchini-nlp |
| 2026-12-08 | [Add config-only support for Ling 2 (BailingMoeV2) (#51868)](https://github.com/huggingface/transformers/commit/6c7aef871207a562732bb00aa378781e964956de) | hmellor |
| 2026-12-08 | [Update MIC fleet pin: left padding for batched generate() (#51864)](https://github.com/huggingface/transformers/commit/38519f376522603eb669eec633e5de8ac6b050ba) | tarekziade |
| 2026-12-08 | [[CI] Fix tests after default kernels (#47773) - part 6: distributed t…](https://github.com/huggingface/transformers/commit/4001bfd0a7a2bb1412308739784b617d325b798e) | ydshieh |
| 2026-12-08 | [Fix Ergo FSDP2 wrapping for mixed FP32/BF16 parameters (#51602)](https://github.com/huggingface/transformers/commit/5c741e5558569b9059500f36d03ac7d8af90c415) | hai-meh-cs |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
