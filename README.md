<div align="center">

<h1>🤖 Awesome AI Models</h1>

<p><b>开源 AI 模型全景、许可与选型文档</b><br/>
<i>A bilingual, curated guide to open AI models, licensing, deployment toolchains and evaluation.</i></p>

<p>
<a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" /></a>
<a href="#contents"><img src="https://img.shields.io/badge/Docs-4-blue.svg" alt="Docs" /></a>
<a href="docs/deployment-and-quantization.md"><img src="https://img.shields.io/badge/Repos-44%2B-green.svg" alt="Repos" /></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
<a href="https://awesome.re"><img src="https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e1a63e154dd8e8829/media/badge.svg" alt="Awesome" /></a>
<a href="https://github.com/heartforestlab/awesome-ai-models/stargazers"><img src="https://img.shields.io/github/stars/heartforestlab/awesome-ai-models?style=social" alt="Stars" /></a>
</p>

<p>⭐ 如果这份文档帮到了你，点个 <b>Star</b> 就是对我最大的鼓励！</p>
<p>⭐ If this guide helps you, a <b>Star</b> is the best thank-you!</p>

<p><a href="#english">English</a> · <a href="#简体中文">简体中文</a></p>

</div>

---

<a name="english"></a>

## English

A **documentation-first** repository about open AI models: what "open" actually means in 2026, which model families matter, how licensing affects commercial use, and which open-source tools turn a checkpoint into a running service.

Every GitHub repository linked here was checked against the GitHub API (existence, stars, language, license) in **December 2026**. Model version details change fast — always confirm against the official model card.

> Star counts are approximate snapshots from December 2026 and change over time.

### Why This Repo

Model lists go stale quickly; the **decision framework** does not. Instead of chasing version numbers, this repo focuses on three durable questions:

1. **Is it really open?** — OSI-approved license, custom "open-weight" license, or community license with usage caps.
2. **Can I ship it?** — Commercial terms, attribution, MaaS/resale clauses, and data/licensing of the training corpus.
3. **How do I run it?** — Serving engine, quantization format, hardware budget, and evaluation method.

### What Counts as "Open"

| Tier | Meaning | Typical licenses | Commercial use |
| --- | --- | --- | --- |
| **1. Truly open** | OSI-approved, no usage caps | Apache 2.0, MIT | Free, including commercial |
| **2. Custom open-weight** | Near-MIT, but adds attribution / revenue thresholds / MaaS clauses | Qwen / Kimi / GLM / Mistral / MiniMax custom licenses | Allowed with conditions — read the fine print |
| **3. Community / open weight** | Weights downloadable, not OSI-approved | Llama Community License, Muse Model License, BFL license | Allowed, with MAU caps or separate commercial terms |

> **Key idea:** "Open weights" ≠ "open source". A downloadable checkpoint under a custom license may still restrict resale, impose attribution, or cap monthly active users. See [docs/model-landscape.md](docs/model-landscape.md).

### Contents

- [Model Families at a Glance](#model-families-at-a-glance)
- [Deployment Toolchain](#deployment-toolchain)
- [Quantization Formats](#quantization-formats)
- [Evaluation & Community](#evaluation--community)
- [Quick Picks](#quick-picks)
- [Documentation Set](#documentation-set)
- [⭐ Support This Project / 支持一下](#-support-this-project--支持一下)

---

### Model Families at a Glance

Official hubs are stable entry points; specific checkpoints change frequently.

| Family | Official hub | Typical license tier | Known for |
| --- | --- | --- | --- |
| [Qwen](https://huggingface.co/Qwen) | HF `Qwen` | Tier 1 (Apache 2.0) + custom on flagships | Dense & MoE, native multimodal, coding, Omni / ASR / VL / Image |
| [DeepSeek](https://huggingface.co/deepseek-ai) | HF `deepseek-ai` | Tier 1 (MIT) | MoE reasoning, long context, coding, MIT-licensed weights |
| [Llama / Muse](https://huggingface.co/meta-llama) | HF `meta-llama` | Tier 3 (community license) | Largest fine-tuning ecosystem; 2026 releases use the Muse name |
| [Mistral](https://huggingface.co/mistralai) | HF `mistralai` | Tier 1 + Tier 2 | Efficient dense/MoE, coding, OCR & speech models |
| [Gemma](https://huggingface.co/google) | HF `google` | Tier 1 (Apache 2.0 since Gemma 4) | Multimodal small-to-mid sizes, on-device, 140+ languages |
| [GLM](https://huggingface.co/zai-org) | HF `zai-org` | Tier 2 / MIT on some releases | Agentic coding, long-horizon tasks, Chinese |
| [Kimi](https://huggingface.co/moonshotai) | HF `moonshotai` | Tier 2 | Trillion-scale MoE, long context, agentic work |
| [Phi](https://huggingface.co/microsoft) | HF `microsoft` | Tier 1 (MIT) | Small language models, reasoning & multimodal variants |
| [OLMo / Molmo](https://huggingface.co/allenai) | HF `allenai` | Tier 1 (Apache 2.0) | Fully open: weights, data, code, checkpoints, docs |
| [gpt-oss](https://huggingface.co/openai) | HF `openai` | Tier 1 (Apache 2.0) | MoE open-weight models from OpenAI, MXFP4-native |
| [Hunyuan](https://huggingface.co/tencent) | HF `tencent` | Tier 1 (Apache 2.0) | MoE, multimodal, Computer Use, image generation |
| [MiniMax](https://huggingface.co/MiniMaxAI) | HF `MiniMaxAI` | Tier 2 | Agent-friendly, long context, quantization-aware training |
| [FLUX](https://huggingface.co/black-forest-labs) | HF `black-forest-labs` | Tier 3 / Apache 2.0 on some | Image generation & editing, flow-matching transformers |
| [Stable Diffusion](https://huggingface.co/stabilityai) | HF `stabilityai` | Tier 3 (community license) | Deepest image-generation ecosystem and tooling |

> A dated version snapshot (with the "verify against official model card" caveat) lives in [docs/model-landscape.md](docs/model-landscape.md).

### Deployment Toolchain

The 2026 "core four": **vLLM** for production throughput, **SGLang** for agent/multi-turn prefix-heavy loads, **llama.cpp** for CPU/edge, **Ollama** for local development.

- **[ollama/ollama](https://github.com/ollama/ollama)** `Go` ⭐ 190.4k — One-command local models; best developer UX.
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** `C++` ⭐ 139.5k — C/C++ inference, GGUF-native, CPU/Metal/Vulkan/CUDA backends.
- **[huggingface/transformers](https://github.com/huggingface/transformers)** `Python` ⭐ 169.9k — The model-definition framework; the default entry point for most checkpoints.
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** `Python` ⭐ 99.0k — High-throughput serving: PagedAttention, continuous batching, prefix caching.
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** `Python` ⭐ 84.4k — Run and fine-tune LLMs & diffusion models locally.
- **[sgl-project/sglang](https://github.com/sgl-project/sglang)** `Python` ⭐ 39.9k — RadixAttention KV reuse, structured output, agent workloads.
- **[huggingface/diffusers](https://github.com/huggingface/diffusers)** `Python` ⭐ 35.1k — State-of-the-art diffusion pipelines for image/video/audio.
- **[huggingface/peft](https://github.com/huggingface/peft)** `Python` ⭐ 22.0k — Parameter-efficient fine-tuning (LoRA & friends).
- **[huggingface/trl](https://github.com/huggingface/trl)** `Python` ⭐ 20.0k — RL-based post-training (SFT/DPO/GRPO).
- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** `Python` ⭐ 14.7k — Few-shot evaluation framework, the standard harness.

Full 44-repo index (inference, training, quantization, evaluation, community lists) → [docs/deployment-and-quantization.md](docs/deployment-and-quantization.md).

### Quantization Formats

Weight precision determines the hardware budget; KV cache and activations are a **separate** budget.

| Format | Rough bits | Sweet spot | Typical engines |
| --- | --- | --- | --- |
| BF16 / FP16 | 16 | Baseline quality, official release | All GPU engines |
| FP8 | 8 | Near-lossless on Hopper/Ada/Blackwell | vLLM, SGLang, TRT-LLM |
| AWQ / GPTQ | 4 | Data-center 4-bit production | vLLM, LMDeploy |
| GGUF (K-quants) | 3–8 | CPU / edge, single-file distribution | llama.cpp, Ollama, LM Studio |
| MXFP4 / MXFP8 | ~4 / 8 | Micro-scaling FP4, QAT-native checkpoints | vLLM, TRT-LLM, llama.cpp |
| NVFP4 | ~4.5 | Blackwell-native Tensor Core | TRT-LLM, vLLM, SGLang |
| NF4 / bitsandbytes | 4 | QLoRA fine-tuning | Transformers, PEFT |

> 2026 trend: **quantization-aware training (QAT)** makes low-precision weights a first-class release artifact rather than a post-hoc compression. 4-bit weights do **not** mean 4 GB total VRAM.

### Evaluation & Community

- **[Hugging Face Models](https://huggingface.co/models)** — Primary model hub; checkpoints, model cards, licenses and trending lists.
- **[ModelScope 魔搭](https://modelscope.cn/models)** — Second hub for Chinese models, with domestic mirrors and tooling.
- **[Ollama Library](https://ollama.com/library)** — Curated, ready-to-pull local model catalog.
- **[Artificial Analysis](https://artificialanalysis.ai/)** — Independent intelligence, coding and cost-efficiency indexes.
- **[LMArena](https://lmarena.ai/)** — Human-preference leaderboards (text, WebDev, Agent Arena).
- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** — Reproducible local benchmark runs.
- **[huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook)** — Practical & theoretical notes on LLM evaluation.

> Vendor-reported scores often use a self-chosen harness; independent re-runs can differ substantially. Always check the evaluation configuration, not just the headline number.

### Quick Picks

| Goal | Start with |
| --- | --- |
| Understand the license before shipping | [What Counts as "Open"](#what-counts-as-open) + [docs/model-landscape.md](docs/model-landscape.md) |
| Local model on a laptop | `ollama/ollama` → `ggml-org/llama.cpp` with a GGUF Q4_K_M build |
| High-concurrency production API | `vllm-project/vllm` |
| Agent / multi-turn / RAG workload | `sgl-project/sglang` |
| Fine-tune on one GPU | `unslothai/unsloth` + `huggingface/peft` |
| Image / video generation | `huggingface/diffusers` + `black-forest-labs` or `stabilityai` checkpoints |
| Reproducible benchmark numbers | `EleutherAI/lm-evaluation-harness` |
| Find a model family or Chinese-model mirror | [Hugging Face](https://huggingface.co/models) · [ModelScope](https://modelscope.cn/models) |

### Documentation Set

| Document | What it covers |
| --- | --- |
| [docs/model-landscape.md](docs/model-landscape.md) | Model families, licensing tiers, capability directions, dated version snapshot |
| [docs/deployment-and-quantization.md](docs/deployment-and-quantization.md) | Serving engines, quantization, training & toolchain — full 44-repo index |
| [docs/learning-resources.md](docs/learning-resources.md) | Benchmarks, communities, awesome lists, learning paths, glossary |

---

<a name="简体中文"></a>

## 简体中文

一份**以文档为主**的开源仓库：讲清楚 2026 年「开源」到底指什么、有哪些主流模型家族、许可能不能商用，以及用哪些开源工具把权重跑成服务。

文中所有 GitHub 仓库链接均在 **2026 年 12 月**通过 GitHub API 逐一核验（存在性、Star、语言、许可证）。模型版本迭代很快，具体参数请以官方模型卡为准。

> Star 数量为 2026 年 12 月采集的近似值，会随时间变化。

### 为什么有这个仓库

模型清单很快过时，**判断框架**不会。所以这里不追版本号，而是回答三个长期有效的问题：

1. **是不是真开源？** — OSI 认可的宽松许可、自定义开放权重许可、还是带使用上限的社区许可。
2. **能不能商用？** — 商用条款、署名要求、MaaS 转售限制、训练数据的授权与合规。
3. **怎么跑起来？** — 推理引擎、量化格式、硬件预算与评测方法。

### 「开源」的三层含义

| 层级 | 含义 | 典型许可 | 商用 |
| --- | --- | --- | --- |
| **1. 真开源** | OSI 认可，无使用上限 | Apache 2.0、MIT | 自由商用 |
| **2. 自定义开放权重** | 接近 MIT，但附加署名 / 营收门槛 / MaaS 条款 | Qwen / Kimi / GLM / Mistral / MiniMax 自定义许可 | 有条件允许，需细读条款 |
| **3. 社区 / 开放权重** | 权重可下载，但非 OSI 开源 | Llama Community License、Muse Model License、BFL 许可 | 允许，但可能有 MAU 上限或需单独商用授权 |

> **核心结论**：「开放权重」不等于「开源」。能下载的权重，仍可能限制转售、要求署名或限制月活。详见 [docs/model-landscape.md](docs/model-landscape.md)。

### 目录

- [模型家族速览](#模型家族速览)
- [部署工具链](#部署工具链)
- [量化格式](#量化格式)
- [评测与社区](#评测与社区)
- [快速选型](#快速选型)
- [文档集](#文档集)
- [⭐ 支持一下](#-support-this-project--支持一下)

---

### 模型家族速览

官方组织页是稳定入口，具体 checkpoint 变化频繁。

| 家族 | 官方入口 | 许可层级 | 特点 |
| --- | --- | --- | --- |
| [Qwen](https://huggingface.co/Qwen) | HF `Qwen` | 层级 1（Apache 2.0）+ 旗舰自定义 | 稠密与 MoE、原生多模态、代码、Omni / ASR / VL / Image 全线 |
| [DeepSeek](https://huggingface.co/deepseek-ai) | HF `deepseek-ai` | 层级 1（MIT） | MoE 推理、长上下文、代码，权重 MIT |
| [Llama / Muse](https://huggingface.co/meta-llama) | HF `meta-llama` | 层级 3（社区许可） | 微调生态最大；2026 年新开放权重改用 Muse 命名 |
| [Mistral](https://huggingface.co/mistralai) | HF `mistralai` | 层级 1 + 层级 2 | 高效稠密/MoE、代码、OCR 与语音模型 |
| [Gemma](https://huggingface.co/google) | HF `google` | 层级 1（Gemma 4 起 Apache 2.0） | 多模态小中尺寸、端侧、140+ 语言 |
| [GLM](https://huggingface.co/zai-org) | HF `zai-org` | 层级 2 / 部分 MIT | 智能体编程、长程任务、中文 |
| [Kimi](https://huggingface.co/moonshotai) | HF `moonshotai` | 层级 2 | 万亿级 MoE、长上下文、Agent |
| [Phi](https://huggingface.co/microsoft) | HF `microsoft` | 层级 1（MIT） | 小语言模型、推理与多模态变体 |
| [OLMo / Molmo](https://huggingface.co/allenai) | HF `allenai` | 层级 1（Apache 2.0） | 完全开放：权重、数据、代码、检查点、文档 |
| [gpt-oss](https://huggingface.co/openai) | HF `openai` | 层级 1（Apache 2.0） | OpenAI 开放权重 MoE，原生 MXFP4 |
| [Hunyuan 混元](https://huggingface.co/tencent) | HF `tencent` | 层级 1（Apache 2.0） | MoE、多模态、Computer Use、图像生成 |
| [MiniMax](https://huggingface.co/MiniMaxAI) | HF `MiniMaxAI` | 层级 2 | Agent 友好、长上下文、量化感知训练 |
| [FLUX](https://huggingface.co/black-forest-labs) | HF `black-forest-labs` | 层级 3 / 部分 Apache 2.0 | 图像生成与编辑、流匹配 Transformer |
| [Stable Diffusion](https://huggingface.co/stabilityai) | HF `stabilityai` | 层级 3（社区许可） | 图像生成生态与工具链最深 |

> 带日期的版本快照（附「以官方模型卡为准」提示）放在 [docs/model-landscape.md](docs/model-landscape.md)。

### 部署工具链

2026 年「四大件」：**vLLM** 管生产吞吐、**SGLang** 管 Agent/多轮前缀密集负载、**llama.cpp** 管 CPU/边缘、**Ollama** 管本地开发。

- **[ollama/ollama](https://github.com/ollama/ollama)** `Go` ⭐ 190.4k — 一条命令跑本地模型，开发者体验最好。
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** `C++` ⭐ 139.5k — C/C++ 推理，GGUF 原生，CPU/Metal/Vulkan/CUDA 后端。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** `Python` ⭐ 169.9k — 模型定义框架，绝大多数权重的默认入口。
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** `Python` ⭐ 99.0k — 高吞吐服务：PagedAttention、连续批处理、前缀缓存。
- **[unslothai/unsloth](https://github.com/unslothai/unsloth)** `Python` ⭐ 84.4k — 本地运行与微调 LLM / 扩散模型。
- **[sgl-project/sglang](https://github.com/sgl-project/sglang)** `Python` ⭐ 39.9k — RadixAttention KV 复用、结构化输出、Agent 负载。
- **[huggingface/diffusers](https://github.com/huggingface/diffusers)** `Python` ⭐ 35.1k — 图像/视频/音频扩散模型管线。
- **[huggingface/peft](https://github.com/huggingface/peft)** `Python` ⭐ 22.0k — 参数高效微调（LoRA 等）。
- **[huggingface/trl](https://github.com/huggingface/trl)** `Python` ⭐ 20.0k — 强化学习后训练（SFT/DPO/GRPO）。
- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** `Python` ⭐ 14.7k — 标准 few-shot 评测框架。

44 个仓库的完整索引（推理 / 训练 / 量化 / 评测 / 社区清单）→ [docs/deployment-and-quantization.md](docs/deployment-and-quantization.md)。

### 量化格式

权重精度决定硬件预算；**KV cache 与激活值是另一笔账**。

| 格式 | 大致位宽 | 适用场景 | 常见引擎 |
| --- | --- | --- | --- |
| BF16 / FP16 | 16 | 基准质量、官方原始发布 | 所有 GPU 引擎 |
| FP8 | 8 | Hopper/Ada/Blackwell 近无损 | vLLM、SGLang、TRT-LLM |
| AWQ / GPTQ | 4 | 数据中心 4-bit 生产 | vLLM、LMDeploy |
| GGUF（K-quants） | 3–8 | CPU / 边缘、单文件分发 | llama.cpp、Ollama、LM Studio |
| MXFP4 / MXFP8 | ~4 / 8 | 微缩放浮点、QAT 原生权重 | vLLM、TRT-LLM、llama.cpp |
| NVFP4 | ~4.5 | Blackwell 原生 Tensor Core | TRT-LLM、vLLM、SGLang |
| NF4 / bitsandbytes | 4 | QLoRA 微调 | Transformers、PEFT |

> 2026 趋势：**量化感知训练（QAT）** 让低精度权重成为正式发布物，而不只是事后压缩。4-bit 权重 ≠ 总共只要 4GB 显存。

### 评测与社区

- **[Hugging Face Models](https://huggingface.co/models)** — 主模型枢纽：权重、模型卡、许可与趋势榜。
- **[ModelScope 魔搭](https://modelscope.cn/models)** — 国内模型第二枢纽，含镜像与配套工具。
- **[Ollama Library](https://ollama.com/library)** — 可直接拉取的本地模型目录。
- **[Artificial Analysis](https://artificialanalysis.ai/)** — 独立的智能指数、编程与成本效率评测。
- **[LMArena](https://lmarena.ai/)** — 人类偏好榜单（文本、WebDev、Agent Arena）。
- **[EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)** — 可复现的本地跑分。
- **[huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook)** — 关于 LLM 评测的实践与理论笔记。

> 厂商自报分数多用自选 harness，独立复测可能差距明显。看评测配置，别只看标题数字。

### 快速选型

| 目标 | 优先看 |
| --- | --- |
| 商用前搞清许可 | [「开源」的三层含义](#开源的三层含义) + [docs/model-landscape.md](docs/model-landscape.md) |
| 笔记本上跑本地模型 | `ollama/ollama` → `ggml-org/llama.cpp` + GGUF Q4_K_M |
| 高并发生产 API | `vllm-project/vllm` |
| Agent / 多轮 / RAG | `sgl-project/sglang` |
| 单卡微调 | `unslothai/unsloth` + `huggingface/peft` |
| 图像 / 视频生成 | `huggingface/diffusers` + `black-forest-labs` / `stabilityai` 权重 |
| 可复现跑分 | `EleutherAI/lm-evaluation-harness` |
| 找模型家族或国内镜像 | [Hugging Face](https://huggingface.co/models) · [ModelScope](https://modelscope.cn/models) |

### 文档集

| 文档 | 内容 |
| --- | --- |
| [docs/model-landscape.md](docs/model-landscape.md) | 模型家族、许可分层、能力方向、带日期的版本快照 |
| [docs/deployment-and-quantization.md](docs/deployment-and-quantization.md) | 推理引擎、量化、训练工具链 —— 44 个仓库完整索引 |
| [docs/learning-resources.md](docs/learning-resources.md) | 评测榜单、社区、Awesome 清单、学习路径、术语表 |

---

## ⭐ Support This Project / 支持一下

<p align="center">
  <b>这份文档完全免费、持续更新。如果它帮你少翻了几小时资料，点个 Star 就是最大的鼓励，请我喝杯咖啡则是对我更新的直接支持。🙌</b><br/>
  <i>This guide is free and continuously updated. If it saved you time, a Star means the world — and a coffee directly fuels future updates.</i>
</p>

<p align="center">
  ⭐ <b>点个 Star</b>，让更多开发者发现它 —— 右上角那颗小星星，是我继续维护的动力。<br/>
  ⭐ <b>Star</b> it so more developers can find it — that little star in the top-right corner keeps me going.
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <b>微信支付 / WeChat Pay</b><br/>
      <img src="assets/wechat-pay.jpg" width="260" alt="微信收款码"/><br/>
      <sub>打开微信扫一扫</sub>
    </td>
    <td align="center" width="50%">
      <b>支付宝 / Alipay</b><br/>
      <img src="assets/alipay.jpg" width="260" alt="支付宝收款码"/><br/>
      <sub>打开支付宝扫一扫</sub>
    </td>
  </tr>
</table>

<p align="center">
  ☕ 感谢每一份支持 —— 每一笔打赏都会变成更多优质资料的整理与分享。<br/>
  ☕ Thanks for every bit of support — every coffee turns into more curated documentation.
</p>

---

## Disclaimer / 免责声明

- 本仓库为**文档与索引**，不托管任何模型权重；各模型的版权、商标与许可归其各自作者所有，收录不代表背书。
- 模型版本、参数规模、榜单分数与许可条款变化频繁，文中数据与 Star 数均为 **2026 年 12 月**快照；商用前请以官方模型卡、LICENSE 与服务商条款为准，必要时咨询法务。
- 使用第三方模型与数据集时，请遵守所在地法律法规、出口管制要求、平台服务条款与数据合规要求。
- This repo is documentation and an index; it hosts no model weights. Verify licenses and model cards before any commercial use.

## Contributing / 贡献

欢迎补充模型家族、修正失效链接、改进文档与翻译，请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。  
Contributions are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md).

贡献者留名（感谢每一位让开源更美好的人 🙏）：

<a href="https://github.com/heartforestlab/awesome-ai-models/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=heartforestlab/awesome-ai-models" alt="contributors" />
</a>

## License / 许可证

[ MIT © heartforestlab ](LICENSE)

---

<div align="center">

<p><b>如果觉得有用，别忘了点个 ⭐ Star，让更多人看到！</b></p>

<p>Made with ❤️ by <a href="https://github.com/heartforestlab">heartforestlab</a></p>

</div>
