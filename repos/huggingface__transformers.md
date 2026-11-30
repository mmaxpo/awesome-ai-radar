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
| ⭐ **Stars** | 169.4k |
| 🍴 **Forks** | 35.3k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 568.1 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 6d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

### [v5.24.0](https://github.com/huggingface/transformers/releases/tag/v5.24.0) — Release v5.24.0
<sub>2026-11-21 · 9d ago</sub>

> **Release v5.24.0**
> **New Model additions**
> **Inkling 2 Mini**
> <img width="80%" alt="image" src="https://github.com/user-attachments/assets/beefb5e0-39a9-4205-ab07-0ee707af95f2" />
> Inkling 2 Mini is a multimodal model from Thinking Machines Lab that accepts text and image inputs and generates text outputs. It is a smaller sibling of Inkling 2 Small, added in v5.23.0. It has 24 decoder layers instead of 48, and compensates with a looping mechanism in which layers 6 to 17 run three times. A learned message-passing mechanism mixes the residuals of the previous pass into the attention and mixture-of-experts inputs of each loop layer. The decoder has a hidden size of 2304 and routes each token to 8 of 128 experts. The image encoder, tokenizer and processor are the same as Inkling 2 Small's.
> A research checkpoint ([TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research)) has the same architecture but supports a variable number of loop passes. Fewer passes are faster, and more passes improve quality. Both checkpoints contain NVFP4 and MXFP8 quantized layers, which are dequantized at load time.
> …

### [v5.23.0](https://github.com/huggingface/transformers/releases/tag/v5.23.0) — Release v5.23.0
<sub>2026-11-13 · 17d ago</sub>

> **Release v5.23.0**
> **New Model additions**
> **Inkling2**
> <img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/9115e142-1be3-4f79-a51d-ea0e5c25b152" />
> Inkling 2 Small is a multimodal model from Thinking Machines Lab that accepts text and image inputs and generates text outputs, and it is intended for use in English and other languages and across multiple coding languages. Its language backbone has 48 mixture-of-experts decoder layers, each routing tokens to 8 of 384 experts, for 594B total and 17B active parameters. It keeps the Inkling decoder (learned relative attention, short causal convolutions, mixture-of-experts layers) and adds block attention residuals, gated attention with a learned sink, and dynamic key/value convolutions. Images are encoded by a Perception Encoder-based vision transformer and projected into the language model embeddings, one embedding per 40x40 pixel patch.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/inkling2) | [Blog Post](https://thinkingmachines.ai/news/inkling-2-small/)
> …

### [v5.22.2](https://github.com/huggingface/transformers/releases/tag/v5.22.2) — Patch release v5.22.2
<sub>2026-11-06 · 24d ago</sub>

> **Patch release v5.22.2**
> Some in between patch for security and distributed fixes. See the included commits :hugs:
> - [Distributed] Set device_id only for NCCL (#50281) by @michaelbenayoun  and @3outeille
> - Harden our Jinja sandboxing (#50431) by @Rocketknight1
> **Full Changelog**: https://github.com/huggingface/transformers/compare/v5.22.1...v5.22.2

### [v5.22.1](https://github.com/huggingface/transformers/releases/tag/v5.22.1) — Patch release v5.22.1
<sub>2026-10-30 · 1mo ago</sub>

> **Patch release v5.22.1**
> We just had to fix the documentation!
> ** [Fix] Remove WIP doc for Ml4 (https://github.com/huggingface/transformers/pull/50124) from @remi-or

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Fix tool schemas for bound methods with annotated receivers (#51463)](https://github.com/huggingface/transformers/commit/cda82b4feaa1a94c494eb020cba57971d3349fbd) | gagan-baghel |
| 2026-11-30 | [Speed up assistant-only token masks for long multimodal chats (#51428)](https://github.com/huggingface/transformers/commit/5a4060f462f7d9750ce60d62d794cbfc9df72931) | snygginghani |
| 2026-11-30 | [Add MiniCPM5-15B-A2.5B support (#51218)](https://github.com/huggingface/transformers/commit/e5d511e9d40edde214429a059790bc6256da6a6c) | cyxu0401 |
| 2026-11-30 | [Fix gradient scaling under DeepSpeed sequence parallelism (#51321)](https://github.com/huggingface/transformers/commit/d9eca27b76b1cfb669b1fc2c82b3b7bc6deb18b9) | qgallouedec |
| 2026-11-30 | [Fix mamba & mamba2 updating in-place its recurrent state (#51493)](https://github.com/huggingface/transformers/commit/56ea23dbd2f6b3233b6f49096ea7bd476b02e109) | Cyrilvallez |
| 2026-11-30 | [Fix a kernel registration leak between tests in tests/kernels (#51415)](https://github.com/huggingface/transformers/commit/b898800a98a1467744781585637fe75bd15f5dc0) | ydshieh |
| 2026-11-30 | [[CI] Fix tests after default kernels (#47773) - part 5: flash attenti…](https://github.com/huggingface/transformers/commit/4873e6cb8e38358b57c6fb8c0810391e5d207e31) | ydshieh |
| 2026-11-30 | [[CI] Fix tests after default kernels (#47773) - part 2: flash attenti…](https://github.com/huggingface/transformers/commit/6b3d795144f3c358a3efa22a01cb1fe0e1351af5) | ydshieh |
| 2026-11-30 | [Make whole word masking linear in sequence length (#51394)](https://github.com/huggingface/transformers/commit/07bba3bb9b50caa810f005f9ce2a43a6310fc857) | fruitstash |
| 2026-11-30 | [Fix per-layer SwiGLU clipping in BailingHybrid (#50574)](https://github.com/huggingface/transformers/commit/323aa47fcb55dfe1145e807835c175f57e06a761) | icavan |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
