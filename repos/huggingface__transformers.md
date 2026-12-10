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
| 🍴 **Forks** | 35.5k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 579.4 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 3d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 6d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 8d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 9d ago</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 16d ago</sub>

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
| 2026-12-10 | [Fix MiniCPM-V 4.7 forward with output_router_logits=True (MoE backbon…](https://github.com/huggingface/transformers/commit/4d70fa3c77a95414f62995c0a463c9da6444b54a) | albertvillanova |
| 2026-12-10 | [Exporters: NNCFTorchFXQuantizer requires torchao, so do its tests (#5…](https://github.com/huggingface/transformers/commit/8a5c7dddfd4583a40d016d2e3a76d1e35d86b375) | IlyasMoutawwakil |
| 2026-12-10 | [Fix assisted decoding when the inputs are kept on CPU (#51392)](https://github.com/huggingface/transformers/commit/7e5c923e6edc275013a2bfbddaa8be98776ef820) | Finjineersdev |
| 2026-12-10 | [Fix flex attn test (#51975)](https://github.com/huggingface/transformers/commit/2462561dcf33ba5c234364c7ac79d9d237417a62) | zucchini-nlp |
| 2026-12-10 | [Fix the spurious generation_config deprecation warning in assisted de…](https://github.com/huggingface/transformers/commit/1977a177797c2fca156f7a21c7e684f3ada6280f) | chuenchen309 |
| 2026-12-10 | [Add Phi-3-vision (#51214)](https://github.com/huggingface/transformers/commit/9e98cbb7b5506f04696a0b9a09455f9f7c336964) | lucamotz |
| 2026-12-10 | [[serge] Fix 5 integration tests for model `utils` failing with `other…](https://github.com/huggingface/transformers/commit/cf429ab61c1d1261887d404ee881609f7954f39b) | sergereview[bot] |
| 2026-12-10 | [[serge] Fix 2 integration tests for model `cohere2_vision` failing wi…](https://github.com/huggingface/transformers/commit/4d435fb1f99593740a03a76a8a2f66d22edec7ab) | sergereview[bot] |
| 2026-12-10 | [Fix pad token in beam search (#51973)](https://github.com/huggingface/transformers/commit/afce6bcd7d3fb29c43dbff1e20dfabc171c8f38c) | Cyrilvallez |
| 2026-12-10 | [fix flex attention graph break caused by deprecation warning (#51956)](https://github.com/huggingface/transformers/commit/7278b7e1d0c0736a29b031aac2cfd7c72b92b025) | khushi-411 |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
