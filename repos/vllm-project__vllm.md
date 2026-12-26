# vllm-project/vllm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vllm-project/vllm)

> A high-throughput and memory-efficient inference and serving engine for LLMs

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | TCOS |
| **Why it's worth a look** | High-throughput LLM serving engine |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 99.6k |
| 🍴 **Forks** | 26.8k |
| 🐞 **Open issues + PRs** | [14.4k](https://github.com/vllm-project/vllm/issues) |
| 💻 **Languages** | Python 86% · Rust 7% · Cuda 3% · C++ 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gpt` `llm` `pytorch` `model-serving` `transformer` `llm-serving` `inference` `llama` `amd` `cuda` `tpu` `deepseek` `qwen` `blackwell` `deepseek-v3` `gpt-oss` `kimi` `moe` `openai` `qwen3` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2023-02-09 |
| 📦 **Latest release** | [v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 447.3 MB |
| 🌐 **Website** | https://vllm.ai |

## 📦 Recent releases

### [v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)
<sub>2026-12-25 · yesterday</sub>

> **v0.36.0**
> **Highlights**
> This release features 1,055 commits from 427 contributors (107 new)!
> * **New models & multimodal support**: Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU with RedHat NVFP4 and DGX Spark recipes (#71659, #71866, #60650, #74366); Amazon-FMR Ergo on NVIDIA and AMD MI350X/MI355X with Hopper Humming MXFP4xBlockFP8, fused QK-norm/RoPE/KV-insert, and specialized decode (#71117, #71232, #72370, #72928, #72980, #73069); Molmo3 multimodal (#73788); Cohere Transcribe 2.0 and Sirocco-ASR-v1 (#73094, #71707); SigLIP2 NaFlex embeddings (#72034, #74548); Alpamayo 2 Edge (#67585); OmniEVIE-4B (#71616); Kanana-2-v-decide (#68878) and NemotronForDecision (#69723); Inkling 2 Small on ROCm (#67685); and Nemotron 3 Nano Omni on CPU (#74172).
> * **Attention, KV cache & speculative decoding**: Native FP8-KV attention on Hopper SM90 via FlashAttention 4 (#63139); NVFP4 KV cache for full attention paired with FP8 for sliding-window layers (#69031); `--attention-backend CAKE` (FlashInfer Cake FMHA) (#71023); Intel XPU `XPU_ATTN` backend and Extensible KV Cache (#69588, #65280); ZAYA1.5-8B-Diffusion self-speculative decoding (#73426), standalone Cohere DSpark drafts (#73757), hierarchical LM heads (#67300), and Nemotron-3.5-Transcribe ReplaySSM (#65520); plus KV cache sizing warmup writing to the null block (#72725, #75342) and bounded-chunk eager vision tower forward for MiniMax-M3 (#77106).
> * **Major NVIDIA performance wins**: GLM-5.3-Flash full specialized decode on Hopper (+11.8–12.0% E2E throughput, #70003) and grouped CuTeDSL MoE (+4.2% E2E throughput, #73101); Humming WNA16 linear replacing per-forward dequantization (1.1–3.4x E2E throughput, #69020) and replacing legacy `gptq_gemm`/`ExllamaLinearKernel` (#73517); ~3x faster exact Triton top-k/top-p sampler (#66792); Qwen4Exp skinny GEMM and hyperconnection kernels across SM80–SM121 (#71869, #71876, #72187, #73057); Nemotron Shortcut NVFP4 speedups and nonlocal expert skipping (#72056, #73933); Kimi K3 low-latency TP8×DCP8/DCP16 decode (#69998); and Qwen3 DFlash/DSpark fused QK-norm/RoPE/KV writes (#72349).
> …

### [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)
<sub>2026-12-08 · 18d ago</sub>

> **v0.35.0**
> **Highlights**
> This release features 1709 commits from 571 contributors (193 new)!
> * **New models**: Kimi K3.1 Pro is now fully servable across NVIDIA Blackwell and AMD MI355X with specialized decode, DCP, P/D disaggregation, and GQA DSpark drafts (#66037, #66532, #65685, #66027, #68701); Tencent HY4 and HY4 Flash with multimodal support, DFly speculative decoding, and ROCm MI355X enablement (#68296, #68875, #68839, #70300); Thinking Machines Inkling 2 Small (594B-A17B, 1M context, DSpark) and Inkling 2 Mini across Blackwell, Hopper, Ada, Ampere, and Rubin (#67325, #67880, #69028, #69165, #70185); NVIDIA Nemotron Shortcut (text, MTP, vision-language) (#68198) and Nemotron Labs Diffusion 3B/8B (#58387); Liquid AI LFM3-Omni (#65829); MiniCPM5-15B-A2.5B (#69127); IBM Granite Docling (#66581); ShieldGemma 2 for `/classify` (#68447); Base Labs mammoth-1 and elephant-1 (#63114); OmniASR (#69683) and Youtu-LLM (#69689) via the Transformers backend; plus DeepSeek-V4.1 support on A100 (SM80) and H100 (SM90) (#66497).
> * **Python 3.14, CUDA 13.2, and ROCm 10.1**: all release Docker images (CUDA, ROCm, XPU, CPU) move from Python 3.12 to Python 3.14 by default (#68457); the default CUDA build moves from CUDA 13.0 to CUDA 13.2.1 with FlashInfer 0.7.6.post1 (#55387, #70075, #71868); and ROCm release images and wheels upgrade to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4 (#62536, #69442).
> * **Major NVIDIA decode and prefill speedups**: GLM-5.3-Flash enables `latency_specialized` by default on GB300 (+27.0% E2E throughput, #63102, #67099), skips unused MTP post-attention rows (+4.2% E2E throughput, #67104), and enables fused all-reduce + mHC + RMSNorm on Hopper (+8.7% E2E throughput, #69001); MiniMax-M3.1-Flash CuTe DSL specialized decode on GB300 (32-33% faster decode step at concurrency 1, #66324); Hopper SM90 MegaMoE for MXFP4 and block-FP8 via DeepGEMM and FlashInfer MoE-EP (#64061, #62603, #64289, #66812); Qwen4Exp Blackwell FP8 QSA (2.63x decode/verify, 1.37-1.42x prefill, -4.4% median TPOT, #66512, #70187, #69735) and `tcgen05` / CuTe DSL hyperconnection kernels (#70160, #70329, #70750); copy-engine PP transport on by default over NVLink (#65896, #66677); and `flashinfer_nvlink_one_sided` all2all on by default on Blackwell and Rubin (+10.5% on Qwen3.5 397B NVFP4 disaggregated serving, #54268).
> …

### [v0.34.0](https://github.com/vllm-project/vllm/releases/tag/v0.34.0)
<sub>2026-11-16 · 1mo ago</sub>

> **v0.34.0**
> **1,061 commits from 412 contributors (120 new).** Thank you!
> **TL;DR**
> - **10 new models** (Mistral Large 4, MiniMax-M3.1-Flash, Nemotron-3.5-Transcribe, and more!)
> - **Extensible KV cache is on by default:** vLLM sizes the KV cache from memory actually free after warmup, so most models get a bigger cache and more throughput - in most cases you should now **remove `gpu_memory_utilization`** from your configs.
> - **Model Runner V1 is gone.** Model Runner V2 is now the only GPU runner.
> …

### [v0.33.0rc3](https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3) — v0.33.0
<sub>2026-11-02 · 1mo ago</sub>

> **v0.33.0**
> **Highlights**
> This release features 927 commits from 389 contributors (122 new)!
> * **New models**: Reflection Beam-1.0 (501B MoE, 23B active) with its DFlash2 drafter (#62074), Yandex AliceAI-Foundation-80B-A3B (#57963), Recursive Flint (40B MoE, 2.5B active) (#62938), Muse Spark Open (#61879), Step-5 Preview (#61727, #63147), NVIDIA Alpamayo 2 Super (#62957), Nemotron-Labs Dory1.0-4B (#60149), Nemotron Parse 3.5 (#61651), MiniCPM-OCR 1.0 (#63095), Domyn Edge (#62544) and the ColUltraVBERT visual document retriever (#62237).
> * **PyTorch 2.14**: vLLM is upgraded to PyTorch 2.14.0, with torchvision 0.29.0 and Triton 3.8.0 (#52183).
> * **CUDA 12.9 dropped**: release wheels and images are CUDA 13.0 only. The CUDA 12.9 wheels and the `-cu129` / `-cu129-ubuntu2404` images are no longer published (#62575); use the default CUDA 13.0 artifacts instead.
> …

### [v0.32.0](https://github.com/vllm-project/vllm/releases/tag/v0.32.0)
<sub>2026-10-18 · 2mo ago</sub>

> **v0.32.0**
> **Highlights**
> This release features 814 commits from 363 contributors (121 new)!
> * **Structured decisions and generic parsers**: the new `POST /v1/systemone` endpoint answers `choice`, `noul` and `score` questions over a structured state (#59299), is served by default (#60677, #60696), and also runs on `Cloudflare/clef-omni` (#61064), `LiquidAI/d1-3B` (#60676) and DiffusionGemma (#60466). The new `hf` tool and reasoning parser (`--tool-call-parser hf`, `--reasoning-parser hf`) reads the checkpoint's `response_template`, so models that ship it need no model-specific parser (#58604, #58602), in both the Python and Rust frontends (#59005).
> * **Low-precision KV cache everywhere**: NVFP4 KV cache now runs on SM8x and SM12x (#46963), SM90 (#60620) and with XQA decode on SM12x (#60452), and on MiniMax-M3 sparse attention on SM100 (#59300); GLM-5.x defaults to an FP8 KV cache on SM100, halving KV memory per rank with 2.3-5.5% more throughput at a 7-11% TTFT cost in the PR's benchmark (#60140, #60281); `fp8_ds_mla` on SM90 gives GLM-5.3-Flash up to 31% more output throughput (#59246); ROCm gains the 4-bit `ultraquant_4bit` KV cache with about 2x the density of FP8 (#57057).
> * **Model Runner V2**: a GPU n-gram speculator with variable-length drafts (#40704), Elastic EP (#53934), pipeline parallelism with prefill context parallelism for MLA models (#59139), a stock torch.compile mode (#59079), and MRV2 is now the default on ROCm with the model-specific MRV1 exceptions removed (#56360).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [[Core][LoRA] Add lora_version to prefix-cache keys (#77789)](https://github.com/vllm-project/vllm/commit/8215411643d993d06e1fbcc9b0806f58b68cdfef) | jeejeelee |
| 2026-12-26 | [[Spec Decode] Allow platform-provided draft_lm_head_quantization form…](https://github.com/vllm-project/vllm/commit/9d49a78b231fb8d2a278f59806f1d506927d3a46) | zhaomingyu13 |
| 2026-12-26 | [[Bugfix][Multimodal] Clone shared-storage encoder outputs before cach…](https://github.com/vllm-project/vllm/commit/6786b9c974ff095886eeeef97f28dfa667cea14a) | Woolgathererer |
| 2026-12-26 | [[Docs][KV Connector] Add a Mooncake P/D compatibility matrix (#76812)](https://github.com/vllm-project/vllm/commit/3e9433c5c4168e9d7b0772d3d1e7ff9cff3e8a0a) | yiz-liu |
| 2026-12-26 | [[Recipes] GLM-5.3-Flash: add Hygon BW1100 8x channel FP8 W8A8 (#77814)](https://github.com/vllm-project/vllm/commit/9eb61b757553a0823ccc1ddb46b26a1ab7812898) | yiminghub2024 |
| 2026-12-26 | [[Rust Frontend] Avoid cloning decoded images before Rust preprocessin…](https://github.com/vllm-project/vllm/commit/20a55dfe0f4bf30a7a519990d9515922264f5772) | Woolgathererer |
| 2026-12-26 | [[Bugfix][CuMem] Retry the host backup copy in wake_up (#64465)](https://github.com/vllm-project/vllm/commit/89353a379f439ce2ea8daa0c12ed00c741290b37) | fuhefei |
| 2026-12-25 | [[CI][ROCm] Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE…](https://github.com/vllm-project/vllm/commit/0e94d321cae600b177156c72d74fcf8dc887780a) | stefankoncarevic |
| 2026-12-25 | [[HYV4][Cleanup] Remove unreachable HPC iHC ops (#76801)](https://github.com/vllm-project/vllm/commit/a29e776ce1705c3976f375441aec6cb2afed8f1f) | jeejeelee |
| 2026-12-25 | [[Bugfix][KV Offload] Drain remaining FS completions on failed wait an…](https://github.com/vllm-project/vllm/commit/803475050de5cdd7eb517a4882c818f0cdff911d) | theBestCastle97 |

[See all commits ↗](https://github.com/vllm-project/vllm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vllm-project/vllm.git
```
