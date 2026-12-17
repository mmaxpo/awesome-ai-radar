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
| ⭐ **Stars** | 169.9k |
| 🍴 **Forks** | 35.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 586.7 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.27.1](https://github.com/huggingface/transformers/releases/tag/v5.27.1) — Patch release v5.27.1
<sub>2026-12-11 · 5d ago</sub>

> **Patch release v5.27.1**
> This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:
> - Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec
> - Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif
> - Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec
> - Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10

### [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) — Release v5.27.0
<sub>2026-12-07 · 9d ago</sub>

> **Release v5.27.0**
> **New Model additions**
> **Cohere ASR v2**
> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />
> Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
> …

### [v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) — Release v5.26.0
<sub>2026-12-04 · 13d ago</sub>

> **New Model additions**
> **Qwen4**
> <img width="4096" height="2731" alt="image" src="https://github.com/user-attachments/assets/a8d39373-304f-42be-aa6e-bf883798e5e3" />
> Qwen4 is a model that combines Gated DeltaNet and Qwen Sparse Attention with GatedResidual connections and a dense SwiGLU feed-forward network. In Hugging Face Transformers, `Qwen4ForCausalLM` handles text generation, and `Qwen4ForConditionalGeneration` handles image and video inputs. The documentation shows usage with the `Qwen/Qwen4-27B` checkpoint.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4)
> * Add qwen4 (#51678) by @vasqu in [#51678](https://github.com/huggingface/transformers/pull/51678)
> …

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · 14d ago</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · 15d ago</sub>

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
| 2026-12-17 | [Fix activation-checkpointing leak of shared KV states (#51260)](https://github.com/huggingface/transformers/commit/65c6e7878dcb134785d0df73ff9aad12236590d2) | haoxu0 |
| 2026-12-17 | [Install hooks early for csm with generate (#51953)](https://github.com/huggingface/transformers/commit/200faa6b24586b38d3884a57744983d4c148d090) | jiqing-feng |
| 2026-12-17 | [Fix the static ring buffer under a second compile and in OpenVINO exp…](https://github.com/huggingface/transformers/commit/9aa379702219a1041c426d11b7fefda5a750564e) | IlyasMoutawwakil |
| 2026-12-17 | [Fix device alignment in the Qwen3-ASR audio encoder when `device_map=…](https://github.com/huggingface/transformers/commit/6426e34ef5d9b9e31cc349a0c57b8b94699df651) | sywangyi |
| 2026-12-17 | [OpenVINO exporter: drop unused `_patch_fftn` and `_patch_ifftn` (#51960)](https://github.com/huggingface/transformers/commit/a1aa7def60bd76dd9f272a73d583ed8af6a84f1a) | vishwakt |
| 2026-12-17 | [[CB] Yield queued results when the manager stops and terminate the do…](https://github.com/huggingface/transformers/commit/0d589c3e5aab96f44d93a4712c453b3967dac433) | wooseok-shin |
| 2026-12-17 | [Continuous batching: switch only the language model of a multimodal m…](https://github.com/huggingface/transformers/commit/3e06ed6d5c1a05d2424c0c9b43c2d078ec3f8d83) | qgallouedec |
| 2026-12-17 | [Get unset add_bos_token / add_eos_token from the tokenizer.json post-…](https://github.com/huggingface/transformers/commit/28477b081466cdd4ddc1748e1c1c1ab5abc8ef36) | itazap |
| 2026-12-17 | [🚨 [PR2.2] follow up on modular cleanup pr 2, *Norm canonicals (#51500)](https://github.com/huggingface/transformers/commit/6829bfa6a398c5c0cfab26a4f652586c2a2641c2) | itazap |
| 2026-12-17 | [Use 32-row flex attention blocks for head_dim > 256 (#49444)](https://github.com/huggingface/transformers/commit/5175b6a740f930bbd9680d3a4918649d8a4f321b) | qgallouedec |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
