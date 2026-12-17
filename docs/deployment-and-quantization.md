# Deployment & Quantization / 部署与量化

> Part of [Awesome AI Models](../README.md). All **44** GitHub repositories below were verified against the GitHub API in **December 2026** (existence, stars, language, license). Star counts are approximate snapshots.
>
> 本文是 [Awesome AI Models](../README.md) 的配套文档。下列 **44** 个 GitHub 仓库均在 **2026 年 12 月**通过 GitHub API 逐一核验（存在性、Star、语言、许可）。Star 数为采集时的近似值。

---

<a name="english"></a>

## English

### 1. Choosing a serving engine

| Engine | Best for | Key idea | Trade-off |
| --- | --- | --- | --- |
| **vLLM** | General production, high concurrency | PagedAttention + continuous batching | GPU-centric; needs HF safetensors |
| **SGLang** | Agents, multi-turn, RAG, long context | RadixAttention prefix-tree KV reuse | More specialized control plane |
| **llama.cpp** | CPU, edge, widest model coverage | GGUF container, many backends | Single-request oriented, lower throughput |
| **Ollama** | Laptop development, quick validation | Wraps llama.cpp with a model-library UX | Weaker concurrency than vLLM/SGLang |
| **Transformers** | Research, prototyping, model definition | Universal model-definition framework | Not a high-throughput server |
| **Diffusers** | Image / video / audio generation | Modular diffusion pipelines | Generation-only workload |

**Typical 2026 pipeline:** `Ollama` (develop) → `llama.cpp` (pre-production / edge) → `vLLM` or `SGLang` (production). Weight formats differ between stages (GGUF for llama.cpp-style runtimes, HF safetensors for GPU engines), so conversion may be needed.

**Additional engines worth knowing:** MLX for Apple Silicon, LMDeploy for multimodal / domestic-model friendliness, TensorRT-LLM for NVIDIA data centers. Hugging Face TGI entered maintenance mode, so new projects should prefer vLLM or SGLang.

### 2. Quantization, precisely

- **Weight precision** drives the checkpoint size; **KV cache and activations** are a separate memory budget. A 4-bit 8B model is not "4 GB total VRAM".
- **QAT (quantization-aware training)** is now a first-class release strategy: checkpoints ship natively in MXFP4 / NVFP4 rather than being compressed after the fact.
- **Format compatibility is engine-specific**: GGUF → llama.cpp / Ollama; AWQ / GPTQ → vLLM / LMDeploy; MXFP4 / NVFP4 → TRT-LLM / vLLM / SGLang.
- **Rough quality ladder:** FP16/BF16 > FP8 ≈ Q8_0 > Q5_K_M > Q4_K_M / AWQ-4bit > 3-bit. Always re-run your own eval after quantization.

### 3. Full repository index (44)

#### Serving & inference engines (14)

- **[ollama/ollama](https://github.com/ollama/ollama)** `Go` · MIT · ⭐ 190.4k — Local model runner with the best developer UX.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** `C++` · MIT · ⭐ 139.5k — C/C++ inference, GGUF-native, CPU/Metal/Vulkan/CUDA/ROCm.
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** `Python` · Apache-2.0 · ⭐ 99.0k — High-throughput, memory-efficient serving engine.
- **[sgl-project/sglang](https://github.com/sgl-project/sglang)** `Python` · Apache-2.0 · ⭐ 39.9k — High-performance serving for LLM & multimodal agent workloads.
- **[GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm)** `Python` · MIT · ⭐ 16.9k — A minimal, readable vLLM implementation for learning.
- **[abetlen/llama-cpp-python](https://github.com/abetlen/llama-cpp-python)** `Python` · MIT · ⭐ 10.7k — Python bindings for llama.cpp.
- **[ollama/ollama-python](https://github.com/ollama/ollama-python)** `Python` · MIT · ⭐ 10.8k — Official Ollama Python library.
- **[vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)** `Python` · Apache-2.0 · ⭐ 8.4k — Efficient inference for omni-modality models.
- **[vllm-project/semantic-router](https://github.com/vllm-project/semantic-router)** `Go` · Apache-2.0 · ⭐ 6.7k — Programmable decision layer for models and compute.
- **[sgl-project/mini-sglang](https://github.com/sgl-project/mini-sglang)** `Python` · MIT · ⭐ 5.8k — Compact SGLang implementation to demystify serving.
- **[vllm-project/aibrix](https://github.com/vllm-project/aibrix)** `Go` · Apache-2.0 · ⭐ 5.3k — Pluggable, cost-efficient GenAI inference infrastructure.
- **[ollama/ollama-js](https://github.com/ollama/ollama-js)** `TypeScript` · MIT · ⭐ 4.4k — Official Ollama JavaScript library.
- **[datawhalechina/zero-to-sglang](https://github.com/datawhalechina/zero-to-sglang)** `Python` · ⭐ 2.6k — Official SGLang × Datawhale inference course.
- **[withcatai/node-llama-cpp](https://github.com/withcatai/node-llama-cpp)** `TypeScript` · MIT · ⭐ 2.2k — Node.js bindings with JSON-schema-constrained output.

#### Model framework, training & fine-tuning (11)

- **[huggingface/transformers](https://github.com/huggingface/transformers)** `Python` · Apache-2.0 · ⭐ 169.9k — Model-definition framework for state-of-the-art ML.
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** `Python` · Apache-2.0 · ⭐ 84.4k — Run and train LLMs & diffusion models locally.
- **[huggingface/diffusers](https://github.com/huggingface/diffusers)** `Python` · Apache-2.0 · ⭐ 35.1k — Diffusion pipelines for image, video and audio.
- **[huggingface/datasets](https://github.com/huggingface/datasets)** `Python` · Apache-2.0 · ⭐ 22.3k — Ready-to-use datasets hub with fast loading.
- **[huggingface/peft](https://github.com/huggingface/peft)** `Python` · Apache-2.0 · ⭐ 22.0k — Parameter-efficient fine-tuning (LoRA & friends).
- **[huggingface/trl](https://github.com/huggingface/trl)** `Python` · Apache-2.0 · ⭐ 20.0k — Train transformer LMs with reinforcement learning.
- **[huggingface/transformers.js](https://github.com/huggingface/transformers.js)** `JavaScript` · Apache-2.0 · ⭐ 16.5k — Run Transformers directly in the browser / JS runtimes.
- **[modelscope/ms-swift](https://github.com/modelscope/ms-swift)** `Python` · Apache-2.0 · ⭐ 16.3k — CPT/SFT/DPO/GRPO for 600+ LLMs and multimodal models.
- **[modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)** `Python` · Apache-2.0 · ⭐ 13.5k — Diffusion model engines and tooling.
- **[artidoro/qlora](https://github.com/artidoro/qlora)** `Jupyter` · MIT · ⭐ 11.1k — QLoRA: efficient fine-tuning of quantized LLMs.
- **[modelscope/modelscope](https://github.com/modelscope/modelscope)** `Python` · Apache-2.0 · ⭐ 9.3k — Model-as-a-Service framework and model hub SDK.

#### Quantization & compression (7)

- **[ggml-org/ggml](https://github.com/ggml-org/ggml)** `C++` · MIT · ⭐ 16.4k — Tensor library underpinning llama.cpp / GGUF.
- **[NVIDIA/Model-Optimizer](https://github.com/NVIDIA/Model-Optimizer)** `Python` · Apache-2.0 · ⭐ 5.8k — Unified quantization, distillation, pruning and sparsity.
- **[AutoGPTQ/AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ)** `Python` · MIT · ⭐ 5.1k — Easy-to-use GPTQ quantization package.
- **[vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor)** `Python` · Apache-2.0 · ⭐ 4.0k — Production compression built for vLLM inference.
- **[mit-han-lab/llm-awq](https://github.com/mit-han-lab/llm-awq)** `Python` · MIT · ⭐ 3.7k — AWQ: activation-aware weight quantization (MLSys 2024 best paper).
- **[intel/neural-compressor](https://github.com/intel/neural-compressor)** `Python` · Apache-2.0 · ⭐ 2.7k — Low-bit quantization INT8/FP8/MXFP8/INT4/MXFP4/NVFP4 & sparsity.
- **[casper-hansen/AutoAWQ](https://github.com/casper-hansen/AutoAWQ)** `Python` · MIT · ⭐ 2.3k — AWQ 4-bit quantization with inference speedups.

#### Speech & multimodal tooling (2)

- **[modelscope/FunASR](https://github.com/modelscope/FunASR)** `Python` · MIT · ⭐ 21.3k — Speech recognition toolkit: training, inference, streaming ASR, VAD.
- **[modelscope/FunClip](https://github.com/modelscope/FunClip)** `Python` · MIT · ⭐ 6.7k — FunASR-powered transcription, subtitles and LLM-assisted clipping.

#### Evaluation (4)

- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** `Python` · MIT · ⭐ 14.7k — Standard framework for few-shot evaluation.
- **[vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard)** `Python` · Apache-2.0 · ⭐ 3.3k — Leaderboard for hallucination rates in summarization.
- **[huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook)** `Jupyter` · ⭐ 2.2k — Practical and theoretical notes on LLM evaluation.
- **[onejune2018/Awesome-LLM-Eval](https://github.com/onejune2018/Awesome-LLM-Eval)** · MIT · ⭐ 664 — Curated list of eval tools, benchmarks, leaderboards and papers.

#### Community lists & learning (6)

- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** `Python` · Apache-2.0 · ⭐ 148.3k — 100+ AI agents, agent skills and RAG apps.
- **[Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** · CC0-1.0 · ⭐ 27.6k — Classic curated list of LLM papers, tools and resources.
- **[AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM)** · ⭐ 22.8k — Chinese LLMs, vertical fine-tunes, datasets and tutorials.
- **[mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis)** `JavaScript` · CC0-1.0 · ⭐ 15.4k — List of permanently free LLM APIs.
- **[WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)** · Apache-2.0 · ⭐ 9.2k — Broad bilingual LLM resource collection.
- **[hijkzzz/Awesome-LLM-Strawberry](https://github.com/hijkzzz/Awesome-LLM-Strawberry)** · Apache-2.0 · ⭐ 6.9k — Papers, blogs and projects focused on reasoning models.

---

<a name="简体中文"></a>

## 简体中文

### 1. 推理引擎怎么选

| 引擎 | 适合场景 | 核心机制 | 取舍 |
| --- | --- | --- | --- |
| **vLLM** | 通用生产、高并发 | PagedAttention + 连续批处理 | 以 GPU 为中心，需 HF safetensors |
| **SGLang** | Agent、多轮、RAG、长上下文 | RadixAttention 前缀树 KV 复用 | 控制面更专门 |
| **llama.cpp** | CPU、边缘、模型覆盖最广 | GGUF 容器 + 多后端 | 偏单请求，吞吐较低 |
| **Ollama** | 笔记本开发、快速验证 | 封装 llama.cpp + 模型库体验 | 高并发弱于 vLLM/SGLang |
| **Transformers** | 研究、原型、模型定义 | 通用模型定义框架 | 不是高吞吐服务 |
| **Diffusers** | 图像 / 视频 / 音频生成 | 模块化扩散管线 | 仅生成类负载 |

**2026 典型流水线**：`Ollama`（开发）→ `llama.cpp`（预发 / 边缘）→ `vLLM` 或 `SGLang`（生产）。各阶段权重格式不同（llama.cpp 系用 GGUF，GPU 引擎用 HF safetensors），阶段间可能需要转换。

**补充引擎**：MLX（Apple Silicon）、LMDeploy（多模态 / 国产模型友好）、TensorRT-LLM（NVIDIA 数据中心）。Hugging Face TGI 已进入维护模式，新项目建议直接用 vLLM 或 SGLang。

### 2. 量化的几个精确认识

- **权重精度**决定 checkpoint 体积；**KV cache 与激活值是另一笔显存预算**。4-bit 的 8B 模型 ≠ 总共 4GB 显存。
- **QAT（量化感知训练）** 已成为正式发布策略：权重原生以 MXFP4 / NVFP4 发布，而不是事后压缩。
- **格式与引擎绑定**：GGUF → llama.cpp / Ollama；AWQ / GPTQ → vLLM / LMDeploy；MXFP4 / NVFP4 → TRT-LLM / vLLM / SGLang。
- **粗略质量阶梯**：FP16/BF16 > FP8 ≈ Q8_0 > Q5_K_M > Q4_K_M / AWQ-4bit > 3-bit。量化后务必用自己的评测集复跑。

### 3. 完整仓库索引（44 个）

#### 推理与服务引擎（14）

- **[ollama/ollama](https://github.com/ollama/ollama)** `Go` · MIT · ⭐ 190.4k — 本地模型运行器，开发者体验最好。
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** `C++` · MIT · ⭐ 139.5k — C/C++ 推理，GGUF 原生，CPU/Metal/Vulkan/CUDA/ROCm 后端。
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** `Python` · Apache-2.0 · ⭐ 99.0k — 高吞吐、省显存的推理服务引擎。
- **[sgl-project/sglang](https://github.com/sgl-project/sglang)** `Python` · Apache-2.0 · ⭐ 39.9k — 面向 LLM 与多模态 Agent 负载的高性能服务框架。
- **[GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm)** `Python` · MIT · ⭐ 16.9k — 极简可读的 vLLM 实现，适合学习原理。
- **[ollama/ollama-python](https://github.com/ollama/ollama-python)** `Python` · MIT · ⭐ 10.8k — Ollama 官方 Python 库。
- **[abetlen/llama-cpp-python](https://github.com/abetlen/llama-cpp-python)** `Python` · MIT · ⭐ 10.7k — llama.cpp 的 Python 绑定。
- **[vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni)** `Python` · Apache-2.0 · ⭐ 8.4k — 全模态模型高效推理框架。
- **[vllm-project/semantic-router](https://github.com/vllm-project/semantic-router)** `Go` · Apache-2.0 · ⭐ 6.7k — 面向模型与算力的可编程决策层。
- **[sgl-project/mini-sglang](https://github.com/sgl-project/mini-sglang)** `Python` · MIT · ⭐ 5.8k — 精简版 SGLang，拆解服务框架原理。
- **[vllm-project/aibrix](https://github.com/vllm-project/aibrix)** `Go` · Apache-2.0 · ⭐ 5.3k — 可插拔、低成本的 GenAI 推理基础设施。
- **[ollama/ollama-js](https://github.com/ollama/ollama-js)** `TypeScript` · MIT · ⭐ 4.4k — Ollama 官方 JavaScript 库。
- **[datawhalechina/zero-to-sglang](https://github.com/datawhalechina/zero-to-sglang)** `Python` · ⭐ 2.6k — SGLang × Datawhale 官方推理课程。
- **[withcatai/node-llama-cpp](https://github.com/withcatai/node-llama-cpp)** `TypeScript` · MIT · ⭐ 2.2k — Node.js 绑定，支持 JSON Schema 约束输出。

#### 模型框架、训练与微调（11）

- **[huggingface/transformers](https://github.com/huggingface/transformers)** `Python` · Apache-2.0 · ⭐ 169.9k — 主流模型定义框架。
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** `Python` · Apache-2.0 · ⭐ 84.4k — 本地运行与训练 LLM / 扩散模型。
- **[huggingface/diffusers](https://github.com/huggingface/diffusers)** `Python` · Apache-2.0 · ⭐ 35.1k — 图像 / 视频 / 音频扩散管线。
- **[huggingface/datasets](https://github.com/huggingface/datasets)** `Python` · Apache-2.0 · ⭐ 22.3k — 开箱即用的数据集枢纽。
- **[huggingface/peft](https://github.com/huggingface/peft)** `Python` · Apache-2.0 · ⭐ 22.0k — 参数高效微调（LoRA 等）。
- **[huggingface/trl](https://github.com/huggingface/trl)** `Python` · Apache-2.0 · ⭐ 20.0k — 用强化学习训练 Transformer 语言模型。
- **[huggingface/transformers.js](https://github.com/huggingface/transformers.js)** `JavaScript` · Apache-2.0 · ⭐ 16.5k — 在浏览器 / JS 运行时直接跑 Transformers。
- **[modelscope/ms-swift](https://github.com/modelscope/ms-swift)** `Python` · Apache-2.0 · ⭐ 16.3k — 600+ LLM 与多模态模型的 CPT/SFT/DPO/GRPO。
- **[modelscope/DiffSynth-Studio](https://github.com/modelscope/DiffSynth-Studio)** `Python` · Apache-2.0 · ⭐ 13.5k — 扩散模型引擎与工具集。
- **[artidoro/qlora](https://github.com/artidoro/qlora)** `Jupyter` · MIT · ⭐ 11.1k — QLoRA：量化 LLM 的高效微调。
- **[modelscope/modelscope](https://github.com/modelscope/modelscope)** `Python` · Apache-2.0 · ⭐ 9.3k — Model-as-a-Service 框架与模型枢纽 SDK。

#### 量化与压缩（7）

- **[ggml-org/ggml](https://github.com/ggml-org/ggml)** `C++` · MIT · ⭐ 16.4k — 支撑 llama.cpp / GGUF 的张量库。
- **[NVIDIA/Model-Optimizer](https://github.com/NVIDIA/Model-Optimizer)** `Python` · Apache-2.0 · ⭐ 5.8k — 统一的量化、蒸馏、剪枝与稀疏化。
- **[AutoGPTQ/AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ)** `Python` · MIT · ⭐ 5.1k — 易用的 GPTQ 量化包。
- **[vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor)** `Python` · Apache-2.0 · ⭐ 4.0k — 面向 vLLM 生产推理的压缩工具。
- **[mit-han-lab/llm-awq](https://github.com/mit-han-lab/llm-awq)** `Python` · MIT · ⭐ 3.7k — AWQ 激活感知权重量化（MLSys 2024 最佳论文）。
- **[intel/neural-compressor](https://github.com/intel/neural-compressor)** `Python` · Apache-2.0 · ⭐ 2.7k — INT8/FP8/MXFP8/INT4/MXFP4/NVFP4 低比特量化与稀疏。
- **[casper-hansen/AutoAWQ](https://github.com/casper-hansen/AutoAWQ)** `Python` · MIT · ⭐ 2.3k — AWQ 4-bit 量化并带来推理加速。

#### 语音与多模态工具（2）

- **[modelscope/FunASR](https://github.com/modelscope/FunASR)** `Python` · MIT · ⭐ 21.3k — 语音识别工具箱：训练、推理、流式 ASR、VAD。
- **[modelscope/FunClip](https://github.com/modelscope/FunClip)** `Python` · MIT · ⭐ 6.7k — 基于 FunASR 的转写、字幕与 LLM 辅助剪辑。

#### 评测（4）

- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** `Python` · MIT · ⭐ 14.7k — 标准 few-shot 评测框架。
- **[vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard)** `Python` · Apache-2.0 · ⭐ 3.3k — 摘要任务幻觉率榜单。
- **[huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook)** `Jupyter` · ⭐ 2.2k — LLM 评测的实践与理论笔记。
- **[onejune2018/Awesome-LLM-Eval](https://github.com/onejune2018/Awesome-LLM-Eval)** · MIT · ⭐ 664 — 评测工具、基准、榜单与论文精选清单。

#### 社区清单与学习资源（6）

- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** `Python` · Apache-2.0 · ⭐ 148.3k — 100+ AI Agent、Agent Skills 与 RAG 应用。
- **[Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** · CC0-1.0 · ⭐ 27.6k — 经典 LLM 论文、工具与资源清单。
- **[AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM)** · ⭐ 22.8k — 中文大模型、垂直微调、数据集与教程。
- **[mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis)** `JavaScript` · CC0-1.0 · ⭐ 15.4k — 长期免费 LLM API 清单。
- **[WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)** · Apache-2.0 · ⭐ 9.2k — 覆盖面很广的中英双语 LLM 资料合集。
- **[hijkzzz/Awesome-LLM-Strawberry](https://github.com/hijkzzz/Awesome-LLM-Strawberry)** · Apache-2.0 · ⭐ 6.9k — 聚焦推理模型的论文、博客与项目。

---

[← 模型全景 / Model Landscape](model-landscape.md) · [返回主文档 / Back to README](../README.md) · [下一篇：学习资源 / Next: Learning Resources](learning-resources.md)
