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
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/huggingface/transformers/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `nlp` `natural-language-processing` `pytorch` `pytorch-transformers` `transformer` `model-hub` `pretrained-models` `speech-recognition` `hacktoberfest` `python` `machine-learning` `deep-learning` `audio` `deepseek` `gemma` `glm` `llm` `qwen` `vlm` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2018-10-29 |
| 📦 **Latest release** | [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 573.7 MB |
| 🌐 **Website** | https://huggingface.co/transformers |

## 📦 Recent releases

### [v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) — Patch release v5.25.1
<sub>2026-12-02 · today</sub>

> **Patch release v5.25.1**
> A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:
> - Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
> - Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
> - Fix activate_past_recording default value (#51640) by @Cyrilvallez
> - [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif
> …

### [v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) — Release v5.25.0
<sub>2026-12-01 · yesterday</sub>

> **Release v5.25.0**
> **New Model additions**
> **Ergo**
> <img width="1436" height="772" alt="image" src="https://github.com/user-attachments/assets/54729412-44ef-48f6-8ea1-4b8d3d5c88bc" />
> Amazon Ergo is a frontier open-weights model for software engineering and agentic workflows. Ergo is designed to tackle complex, long-running tasks while being fast and cost efficient. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) | [Model weights](https://huggingface.co/Amazon-FMR/Ergo) | [Official Post](https://www.aboutamazon.com/amazon-ergo)
> …

### [v5.24.1](https://github.com/huggingface/transformers/releases/tag/v5.24.1) — Patch release v5.24.1
<sub>2026-11-24 · 8d ago</sub>

> **Patch release v5.24.1**
> A patch to fix a bunch of stuff for vLLM, a few distributed issues, and some model fixes (llama4, dory); see the full list
> **vLLM related**
> - Fix backward compatibility of the cache rename for remote code (#51085) by @hmellor
> - Restore modeling_attn_mask_utils for remote code (one-off to unblock vLLM) (#51124) by @hmellor
> - Expose past_key_values in MBartDecoderLayer.forward signature for remote code (#51177) by @hmellor
> …

### [v5.24.0](https://github.com/huggingface/transformers/releases/tag/v5.24.0) — Release v5.24.0
<sub>2026-11-21 · 11d ago</sub>

> **Release v5.24.0**
> **New Model additions**
> **Inkling 2 Mini**
> <img width="80%" alt="image" src="https://github.com/user-attachments/assets/beefb5e0-39a9-4205-ab07-0ee707af95f2" />
> Inkling 2 Mini is a multimodal model from Thinking Machines Lab that accepts text and image inputs and generates text outputs. It is a smaller sibling of Inkling 2 Small, added in v5.23.0. It has 24 decoder layers instead of 48, and compensates with a looping mechanism in which layers 6 to 17 run three times. A learned message-passing mechanism mixes the residuals of the previous pass into the attention and mixture-of-experts inputs of each loop layer. The decoder has a hidden size of 2304 and routes each token to 8 of 128 experts. The image encoder, tokenizer and processor are the same as Inkling 2 Small's.
> A research checkpoint ([TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research)) has the same architecture but supports a variable number of loop passes. Fewer passes are faster, and more passes improve quality. Both checkpoints contain NVFP4 and MXFP8 quantized layers, which are dequantized at load time.
> …

### [v5.23.0](https://github.com/huggingface/transformers/releases/tag/v5.23.0) — Release v5.23.0
<sub>2026-11-13 · 19d ago</sub>

> **Release v5.23.0**
> **New Model additions**
> **Inkling2**
> <img width="1200" height="675" alt="image" src="https://github.com/user-attachments/assets/9115e142-1be3-4f79-a51d-ea0e5c25b152" />
> Inkling 2 Small is a multimodal model from Thinking Machines Lab that accepts text and image inputs and generates text outputs, and it is intended for use in English and other languages and across multiple coding languages. Its language backbone has 48 mixture-of-experts decoder layers, each routing tokens to 8 of 384 experts, for 594B total and 17B active parameters. It keeps the Inkling decoder (learned relative attention, short causal convolutions, mixture-of-experts layers) and adds block attention residuals, gated attention with a learned sink, and dynamic key/value convolutions. Images are encoded by a Perception Encoder-based vision transformer and projected into the language model embeddings, one embedding per 40x40 pixel patch.
> **Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/inkling2) | [Blog Post](https://thinkingmachines.ai/news/inkling-2-small/)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [Add Liquid Codec (#50987)](https://github.com/huggingface/transformers/commit/ce585bcca5668ab1f2adfa4ead7de6458e8e6819) | eustlb |
| 2026-12-02 | [[ALM] allow inputs_embeds + input_features (#51492)](https://github.com/huggingface/transformers/commit/95496659e844b1a75eac7f334b8462151ce98bd4) | eustlb |
| 2026-12-02 | [Flash attention: keep every query in non-causal cross-attention with …](https://github.com/huggingface/transformers/commit/d779f6c1308e271b06e620f9c16d78514c281f64) | arywk40-hue |
| 2026-12-02 | [Fix the Mistral 3 batched inference examples (#51591)](https://github.com/huggingface/transformers/commit/18311a8bf11263d07e477c729ec6cce1872dc38e) | AyhamJo7 |
| 2026-12-02 | [[docs] Fix undefined names in the task guide code blocks (#51582)](https://github.com/huggingface/transformers/commit/b60dcca5235f72bb8609802a79d4637287f009b4) | AlexxRussell |
| 2026-12-02 | [[`kernels`] fix sonicmoe revision/version (#51647)](https://github.com/huggingface/transformers/commit/f59525f7826c13db125b7cb3a8dd58a78aaefa4a) | vasqu |
| 2026-12-02 | [[generate] Defer the stop check on CUDA for compiled generation (−15%…](https://github.com/huggingface/transformers/commit/be00f81ff8314de0a17a52402d42b7667e3e04da) | tarekziade |
| 2026-12-02 | [[`Kernels`] Adjust kernels compat (#51621)](https://github.com/huggingface/transformers/commit/d1ef0a3fc039c818ed3528843bb03ecb111e042f) | vasqu |
| 2026-12-02 | [Honor tokenizer-configured control-token sanitization in chat templat…](https://github.com/huggingface/transformers/commit/a348be4d23dd62cb235ae2e7b02268a89fa7a0d3) | younggyoseo |
| 2026-12-02 | [Fix activate_past_recording default value (#51640)](https://github.com/huggingface/transformers/commit/e5a90ec8e25a935589e9c448588604d976e16f56) | Cyrilvallez |

[See all commits ↗](https://github.com/huggingface/transformers/commits)

## ⬇️ Get it

```bash
git clone https://github.com/huggingface/transformers.git
```
