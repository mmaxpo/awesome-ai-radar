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
| ⭐ **Stars** | 169.6k |
| 🍴 **Forks** | 35.4k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 576.4 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · yesterday</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 2d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 3d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 10d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

### [v5.24.0](https://github.com/huggingface/transformers/releases/tag/v5.24.0) — Release v5.24.0
<sub>2026-11-21 · 14d ago</sub>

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
| 2026-12-04 | [Fix flaky `test_generate_continue_from_inputs_embeds` (MuseSpark): do…](https://github.com/huggingface/transformers/commit/08641c5b43aff7e606734299c606e3a62171bc5f) | ydshieh |
| 2026-12-04 | [Fix liquid_codec kernels tests (causal_conv1d width 7 needs half prec…](https://github.com/huggingface/transformers/commit/3a6f3b3fbbbf43be4052c3729a08b187cdf808b7) | eustlb |
| 2026-12-04 | [Fix the default frame count for V-JEPA 2 video classification (#51644)](https://github.com/huggingface/transformers/commit/7fe16161aaa32c98a241313a046ae17d85178b26) | LE0-Lin |
| 2026-12-04 | [[vLLM CI] Run the vLLM CI jobs on GPU (A10G) too (#51694)](https://github.com/huggingface/transformers/commit/6259c23d4d4c291977077f232114937ed6652a32) | ydshieh |
| 2026-12-04 | [Fix table-question-answering pipeline crashing with batch_size > 1 (#…](https://github.com/huggingface/transformers/commit/057c9b44d4400ed4e54ab868482c785e033b787d) | chriselli-dev |
| 2026-12-04 | [Fix for broken diffusers doc-builder (#51588)](https://github.com/huggingface/transformers/commit/d9d535ffb1c3add80ca98fc9be046c8367a6f30d) | stevhliu |
| 2026-12-04 | [move mic to 0.1.5 (#51731)](https://github.com/huggingface/transformers/commit/491b8a2dd2674ea4720797da57ee7e2f592087a0) | tarekziade |
| 2026-12-04 | [Move WeatherNext 2 channel layout (#51728)](https://github.com/huggingface/transformers/commit/5851118fecbd61de76032e0b50c5e8dd4ba4b16e) | kashif |
| 2026-12-04 | [fix mtp mellum (#51713)](https://github.com/huggingface/transformers/commit/58ce8a787d82f3713681921ccd7af29cf2c1d038) | ArthurZucker |
| 2026-12-04 | [vLLM CI: import vLLM's CPU torch shim for test_transformers, update s…](https://github.com/huggingface/transformers/commit/a190db5d34ade1d6c52fbd6dbfa975f5e461b67e) | ydshieh |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
