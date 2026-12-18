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
| ⭐ **Stars** | 170.0k |
| 🍴 **Forks** | 35.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 587.8 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — Patch release v5.27.1
<sub>2026-12-11 · 6d ago</sub>

> **Patch release v5.27.1**
> This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:
> - Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec
> - Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif
> - Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec
> - Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 10d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 14d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 15d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 16d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [test(cache): run the sliding-window cache tests on TPU (#52215)](https://github.com/huggingface/transformers/commit/f62e7b07f51f560cf0dd38dddec03cb2133aa30a) | tengomucho |
| 2026-12-18 | [Fix the modular converter crash on a curried call assigned in an inhe…](https://github.com/huggingface/transformers/commit/9797f47271ff32ca824ee49d2d121ef5b7b90feb) | eustlb |
| 2026-12-18 | [make run-mic: use the fleet's main with the values HEAD contains; dro…](https://github.com/huggingface/transformers/commit/abed722f71af28c837b6b5ec64b51193d13dbe41) | tarekziade |
| 2026-12-18 | [Cast the unquantized weights Fp8Dequantize passes through to the mode…](https://github.com/huggingface/transformers/commit/53215b5c29817fd1e0deaf75f2d8a708f47901dc) | qgallouedec |
| 2026-12-18 | [Revert "Revert weight conversions one tensor at a time with `revert_w…](https://github.com/huggingface/transformers/commit/fc945e06a00589f84c22317cddf80a24f152c85f) | ydshieh |
| 2026-12-18 | [Revert weight conversions one tensor at a time with `revert_weight_co…](https://github.com/huggingface/transformers/commit/13ef5001e245046e749a942a888bfc43d11ab820) | qgallouedec |
| 2026-12-18 | [Fix Qwen3ASR feature extraction test for numpy 2.4 (#52237)](https://github.com/huggingface/transformers/commit/be11e566b25152efb49a0abf3817e4d275451cd2) | ydshieh |
| 2026-12-18 | [Fix malformed file URI for the test image in mistral_common tests (#5…](https://github.com/huggingface/transformers/commit/9329b29ca143ff1dcb6a28a13fb82a20a3f23464) | ydshieh |
| 2026-12-18 | [Fix flaky Ergo FSDP2 mixed-dtype training test (#52134)](https://github.com/huggingface/transformers/commit/123372edf85b624e952e3720df1d5ea2a502fce9) | 3outeille |
| 2026-12-17 | [SGLang CI: allow SGLang's `DeepseekVLV2Config` registration (#52212)](https://github.com/huggingface/transformers/commit/bf24d72bac06bfc853f12117e27c45e99627cec6) | ydshieh |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
