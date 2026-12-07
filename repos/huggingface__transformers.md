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
| ⭐ **Stars** | 169.7k |
| 🍴 **Forks** | 35.4k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 578.1 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 3d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 4d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 5d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 13d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

### [v5.24.0](https://github.com/huggingface/transformers/releases/tag/v5.24.0) — Release v5.24.0
<sub>2026-11-21 · 16d ago</sub>

> **Release v5.24.0**
> **New Model additions**
> **Inkling 2 Mini**
> <img width="80%" alt="image" src="https://github.com/user-attachments/assets/beefb5e0-39a9-4205-ab07-0ee707af95f2" />
> Inkling 2 Mini is a multimodal model from Thinking Machines Lab that accepts text and image inputs and generates text outputs. It is a smaller sibling of Inkling 2 Small, added in v5.23.0. It has 24 decoder layers instead of 48, and compensates with a looping mechanism in which layers 6 to 17 run three times. A learned message-passing mechanism mixes the residuals of the previous pass into the attention and mixture-of-experts inputs of each loop layer. The decoder has a hidden size of 2304 and routes each token to 8 of 128 experts. The image encoder, tokenizer and processor are the same as Inkling 2 Small's.
> A research checkpoint ([TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research)) has the same architecture but supports a variable number of loop passes. Fewer passes are faster, and more passes improve quality. Both checkpoints contain NVFP4 and MXFP8 quantized layers, which are dequantized at load time.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [[Cohere transcribe v2] Skip test_flash_attn_2_fp32_ln (#51838)](https://github.com/huggingface/transformers/commit/39bae62e69e3d9414f6bbe397c6c7feddd8efeb7) | ebezzam |
| 2026-12-07 | [[Indexers] Pass the forward's kwargs to the indexers' and compressors…](https://github.com/huggingface/transformers/commit/99072df78023800debf516bf7f37b92ba39ebfeb) | albertvillanova |
| 2026-12-07 | [perf(deepseek_v4): avoid redundant transposes in attention and indexe…](https://github.com/huggingface/transformers/commit/b11ef225d51d27a4638f58061ba2c5a26b0a43d2) | emailcannotbeblank |
| 2026-12-07 | [:rotating_light: Granite docling v2 naming (#51383)](https://github.com/huggingface/transformers/commit/6c61289f4406a3a8292da5d7273bd07419a19fd3) | nassarofficial |
| 2026-12-07 | [🚨 Raise when Flash Attention would silently drop a mask overlay (#51564)](https://github.com/huggingface/transformers/commit/15d244ae6ae760b6f8c7b426c65a9e06eacd5cfe) | albertvillanova |
| 2026-12-07 | [Fix default model entry for any-to-any pipeline (#51705)](https://github.com/huggingface/transformers/commit/cc004a643439eb5d1e7d271aae8d92af4c16699f) | JeremyL691 |
| 2026-12-07 | [Restore MegaBlocks MoE kernel for MXFP4 GPT-OSS on CPU and XPU (#51614)](https://github.com/huggingface/transformers/commit/ca4581c4421db872b9d94e3bcbde7a08def16718) | jiqing-feng |
| 2026-12-07 | [Update CONTRIBUTING.md (#51741)](https://github.com/huggingface/transformers/commit/32de685d0d2aaaea6b0220b85dcad959bacc5434) | Rocketknight1 |
| 2026-12-07 | [Shard the Qwen3-VL, Emu3, LFM2 and LFM3 decoders under tensor paralle…](https://github.com/huggingface/transformers/commit/1fe189c0a71497891ec86fcd2a3d16d6756e0cb4) | dacorvo |
| 2026-12-07 | [Copy the CI docker images to the Hugging Face registry (cr.hf.co) (#5…](https://github.com/huggingface/transformers/commit/9a31dce105385cb8eb615983f624a14ac4933c59) | ydshieh |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
