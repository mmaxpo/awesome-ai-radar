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
| ⭐ **Stars** | 170.2k |
| 🍴 **Forks** | 35.6k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 585.0 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — Patch release v5.27.1
<sub>2026-12-11 · 11d ago</sub>

> **Patch release v5.27.1**
> This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:
> - Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec
> - Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif
> - Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec
> - Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 15d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 19d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 20d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 21d ago</sub>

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
| 2026-12-23 | [Update zonos3-small (#52324)](https://github.com/huggingface/transformers/commit/fe275240f1d891e3411c1d688cfeb14dab5f3a6e) | eustlb |
| 2026-12-22 | [fix(fp8): support partial blocks and non-divisible scale grids in Fp8…](https://github.com/huggingface/transformers/commit/4e8ef1340c02b58cb706b748da08c19b20f3d08b) | AbhijeetShk |
| 2026-12-22 | [[CB] Do not switch models with heads above 256 to flash attention (#5…](https://github.com/huggingface/transformers/commit/22a44c7aec9f62e79f2d8c259dc4507acb762ccb) | qgallouedec |
| 2026-12-22 | [Forward optimizer_cls_and_kwargs in Seq2SeqTrainer (#51327)](https://github.com/huggingface/transformers/commit/e991a6579a58e80c45d00d6ef9b9bd0730c3bf75) | shupandee |
| 2026-12-22 | [Avoid NumPy 2.0 `__array__` copy-keyword deprecation in the GLM-4V an…](https://github.com/huggingface/transformers/commit/89689b21a16861bbd882ecca963f0111020ddd13) | albertvillanova |
| 2026-12-22 | [🚨 Fix HY-V4-VL video timestamps, frame delimiters, and M-RoPE positio…](https://github.com/huggingface/transformers/commit/d21dedb0b9e270a24da1f0df4cc169510b54dd8d) | ManaEstras |
| 2026-12-21 | [[serve] Fix sampling not enabled for positive temperature (#49732)](https://github.com/huggingface/transformers/commit/0012fdd57534259b2415c32ae0b7430bdf6bc4ea) | AbhilakshSinghReen |
| 2026-12-21 | [Fix `generation_config` in hyperparameter search with `Seq2SeqTrainer…](https://github.com/huggingface/transformers/commit/efa01b6f742084e262ffa1ddd5452e4a767a03ca) | jedrzejpolaczek |
| 2026-12-21 | [Add Qwen3 to the GGUF loading path (#51173)](https://github.com/huggingface/transformers/commit/aac47011a3a89f8ab6e69b77fefb534512e210b4) | sankhyanreyansh |
| 2026-12-21 | [HF Buckets integration to Trainer (#46386)](https://github.com/huggingface/transformers/commit/e4a15d19b8a6f957390020b8e00b3df49bc73642) | SunMarc |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
