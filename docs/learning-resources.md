# Learning Resources & Glossary / 学习资源与术语表

> Part of [Awesome AI Models](../README.md). Links to repositories were verified in **December 2026**; leaderboards and benchmark sites change frequently.
>
> 本文是 [Awesome AI Models](../README.md) 的配套文档。仓库链接于 **2026 年 12 月**核验；榜单与评测站点变化频繁。

---

<a name="english"></a>

## English

### 1. Benchmarks & leaderboards

| Resource | What it measures | Note |
| --- | --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/) | Intelligence index, coding index, cost & speed | Independent; good for cost/quality trade-offs |
| [LMArena](https://lmarena.ai/) | Human preference (text, WebDev, Agent Arena) | Crowd-voted Elo; may block automated requests |
| [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | Reproducible few-shot task evals | Run locally for your own numbers |
| [huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook) | How to design an evaluation | Methodology rather than a scoreboard |
| [vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard) | Hallucination rate in summarization | Narrow but well-defined metric |

Common benchmark families you will meet in model cards: **MMLU-Pro / GPQA Diamond** (knowledge & science), **AIME / HLE** (hard reasoning), **SWE-bench Verified / LiveCodeBench / Terminal-Bench / DeepSWE** (coding & agents), **BrowseComp / MRCR** (long-context retrieval), **CyberGym / ExploitBench** (security).

> **Caveat:** vendor-reported scores usually use a self-chosen harness; independent re-runs with a different configuration can differ a lot. Compare the *evaluation setup* alongside the number. See the [evaluation notes](../README.md#evaluation--community) in the README.

### 2. Communities & model hubs

- **[Hugging Face Models](https://huggingface.co/models)** — Primary hub: checkpoints, model cards, licenses, trending, Spaces.
- **[ModelScope 魔搭](https://modelscope.cn/models)** — Second hub for Chinese models, with domestic mirrors and tooling.
- **[Ollama Library](https://ollama.com/library)** — Ready-to-pull local model catalog with quantized defaults.
- **[Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)** — Community-run standardized evaluations.
- **[Apple / Google / Mistral / DeepSeek official docs](https://ai.google.dev/gemma/docs/core/model_card_4)** — Example: the [Gemma 4 model card](https://ai.google.dev/gemma/docs/core/model_card_4) and [Mistral's open-weight announcement](https://mistral.ai/news/mistral-large-4-oss) are the primary sources — prefer them over second-hand summaries.

### 3. Curated lists (quick navigation)

The full 44-repo index is in [deployment-and-quantization.md](deployment-and-quantization.md). These are the most useful general-purpose lists:

- **[Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** — Classic, broad LLM resource list.
- **[AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM)** — Chinese models, fine-tunes, datasets, tutorials.
- **[WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)** — Wide bilingual coverage (multimodal, agents, coding, MCP, small LMs).
- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** — Practical agent / RAG applications.
- **[mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis)** — Free LLM API endpoints.
- **[onejune2018/Awesome-LLM-Eval](https://github.com/onejune2018/Awesome-LLM-Eval)** — Evaluation tools and benchmarks.

### 4. Three learning paths

**Path A — Use models well (no GPU needed)**
`Ollama` → try a few family sizes → understand context, thinking modes and prompt structure → read one model card end to end → compare two checkpoints on your own task set.

**Path B — Deploy & optimize (1 GPU)**
`transformers` basics → `vLLM` for an OpenAI-compatible endpoint → `SGLang` for multi-turn / RAG → quantization with `llm-compressor` / `AutoAWQ` → measure tokens/s, latency and VRAM → re-evaluate quality after quantization with `lm-evaluation-harness`.

**Path C — Fine-tune & research**
`peft` / `QLoRA` → `trl` for SFT/DPO/GRPO → `ms-swift` for broad model support → datasets & licensing check → build a repeatable eval → document the license obligations of your derivative model.

### 5. Glossary

| Term | Meaning |
| --- | --- |
| **Dense / MoE** | Dense activates all parameters per token; Mixture-of-Experts activates a small subset (total params ≠ active params) |
| **Active params** | Parameters used for one token — determines inference compute, unlike total params which determine checkpoint size |
| **QAT** | Quantization-aware training: low precision is baked into training, not applied afterwards |
| **GGUF** | Single-file container format used by llama.cpp / Ollama; K-quants like Q4_K_M are common |
| **AWQ / GPTQ** | 4-bit weight quantization methods widely supported by GPU serving engines |
| **MXFP4 / NVFP4** | Micro-scaling FP4 formats; NVFP4 targets NVIDIA Blackwell Tensor Cores |
| **KV cache** | Stored attention keys/values for previous tokens — a memory budget separate from weights |
| **PagedAttention** | vLLM's paged KV-cache management, enabling high-concurrency batching |
| **RadixAttention** | SGLang's prefix-tree KV reuse for multi-turn / shared-prefix workloads |
| **LoRA / QLoRA** | Parameter-efficient fine-tuning by low-rank adapters; QLoRA adds 4-bit base weights |
| **SFT / DPO / GRPO** | Supervised fine-tuning, preference optimization, and RL-based post-training |
| **SWE-bench / Terminal-Bench** | Benchmarks for real-world coding and terminal-based agent tasks |
| **MaaS** | Model-as-a-Service: reselling model capability via API — often singled out in custom licenses |
| **Open weights** | Downloadable checkpoint, not necessarily OSI-approved open source |
| **AUP** | Acceptable Use Policy; may govern the hosted API even when weights are Apache 2.0 |

---

<a name="简体中文"></a>

## 简体中文

### 1. 评测与榜单

| 资源 | 衡量什么 | 备注 |
| --- | --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/) | 智能指数、编程指数、成本与速度 | 独立评测，适合看性价比 |
| [LMArena](https://lmarena.ai/) | 人类偏好（文本、WebDev、Agent Arena） | 众投 Elo，可能拦截自动化请求 |
| [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | 可复现的 few-shot 任务评测 | 本地跑自己的数字 |
| [huggingface/evaluation-guidebook](https://github.com/huggingface/evaluation-guidebook) | 如何设计评测 | 讲方法论，不是排行榜 |
| [vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard) | 摘要任务幻觉率 | 指标窄但定义清晰 |

模型卡里常遇到的基准族：**MMLU-Pro / GPQA Diamond**（知识与科学）、**AIME / HLE**（高难推理）、**SWE-bench Verified / LiveCodeBench / Terminal-Bench / DeepSWE**（代码与 Agent）、**BrowseComp / MRCR**（长上下文检索）、**CyberGym / ExploitBench**（安全）。

> **注意**：厂商自报分数多用自选 harness，独立复测换配置后差距可能很大。看数字的同时要看**评测配置**。参见 [README 的评测说明](../README.md#评测与社区)。

### 2. 社区与模型枢纽

- **[Hugging Face Models](https://huggingface.co/models)** — 主枢纽：权重、模型卡、许可、趋势榜、Spaces。
- **[ModelScope 魔搭](https://modelscope.cn/models)** — 国内模型第二枢纽，含镜像与配套工具。
- **[Ollama Library](https://ollama.com/library)** — 可直接拉取的本地模型目录，自带量化默认配置。
- **[Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)** — 社区标准化评测。
- **官方一手资料**：如 [Gemma 4 模型卡](https://ai.google.dev/gemma/docs/core/model_card_4)、[Mistral 开放权重公告](https://mistral.ai/news/mistral-large-4-oss)。优先读官方，少看二手转述。

### 3. 精选清单导航

44 个仓库的完整索引在 [deployment-and-quantization.md](deployment-and-quantization.md)。以下是最通用的几份清单：

- **[Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM)** — 经典、覆盖广的 LLM 资源清单。
- **[AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM)** — 中文大模型、微调、数据集与教程。
- **[WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources)** — 中英双语、覆盖面很广（多模态、Agent、编程、MCP、小模型）。
- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** — 实用的 Agent / RAG 应用。
- **[mnfst/awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis)** — 免费 LLM API 端点。
- **[onejune2018/Awesome-LLM-Eval](https://github.com/onejune2018/Awesome-LLM-Eval)** — 评测工具与基准清单。

### 4. 三条学习路径

**路径 A — 用好模型（不需要 GPU）**
`Ollama` → 试几个家族的不同尺寸 → 理解上下文、思考模式与提示结构 → 完整读一份模型卡 → 用自己的任务集对比两个 checkpoint。

**路径 B — 部署与优化（单卡）**
`transformers` 基础 → `vLLM` 起 OpenAI 兼容端点 → `SGLang` 处理多轮 / RAG → 用 `llm-compressor` / `AutoAWQ` 量化 → 测吞吐、延迟与显存 → 量化后用 `lm-evaluation-harness` 复测质量。

**路径 C — 微调与研究**
`peft` / `QLoRA` → `trl` 做 SFT/DPO/GRPO → `ms-swift` 支持更多模型 → 数据集与许可核查 → 建立可复现评测 → 记录衍生模型的许可义务。

### 5. 术语表

| 术语 | 含义 |
| --- | --- |
| **稠密 / MoE** | 稠密模型每个 token 激活全部参数；混合专家只激活一小部分（总参数 ≠ 激活参数） |
| **激活参数** | 单个 token 实际用到的参数，决定推理算力；总参数决定 checkpoint 体积 |
| **QAT** | 量化感知训练，低精度在训练阶段就确定，而非事后压缩 |
| **GGUF** | llama.cpp / Ollama 使用的单文件容器格式，常见 Q4_K_M 等 K-quants |
| **AWQ / GPTQ** | GPU 推理引擎广泛支持的 4-bit 权重量化方法 |
| **MXFP4 / NVFP4** | 微缩放 FP4 格式；NVFP4 面向 NVIDIA Blackwell Tensor Core |
| **KV cache** | 已生成 token 的注意力键/值缓存，是与权重独立的显存开销 |
| **PagedAttention** | vLLM 的分页 KV 缓存管理，支撑高并发批处理 |
| **RadixAttention** | SGLang 的前缀树 KV 复用，适合多轮 / 共享前缀负载 |
| **LoRA / QLoRA** | 低秩适配器参数高效微调；QLoRA 叠加 4-bit 底座权重 |
| **SFT / DPO / GRPO** | 监督微调、偏好优化、强化学习式后训练 |
| **SWE-bench / Terminal-Bench** | 真实代码修复与终端 Agent 任务基准 |
| **MaaS** | 模型即服务：以 API 转售模型能力，常被自定义许可单独限制 |
| **开放权重** | checkpoint 可下载，但不一定是 OSI 认可的开源 |
| **AUP** | 可接受使用政策；即便权重是 Apache 2.0，托管 API 仍可能另受约束 |

---

[← 部署与量化 / Deployment & Quantization](deployment-and-quantization.md) · [返回主文档 / Back to README](../README.md)
