# Model Landscape & Licensing / 模型全景与许可

> Part of [Awesome AI Models](../README.md). Snapshot: **December 2026**. Version numbers and license terms change fast — always verify against the official model card and LICENSE file.
>
> 本文是 [Awesome AI Models](../README.md) 的配套文档，信息快照为 **2026 年 12 月**。版本与许可变化很快，请以官方模型卡与 LICENSE 为准。

---

<a name="english"></a>

## English

### 1. Licensing in depth

"Open" is not a binary property. Three dimensions decide what you may actually do:

| Dimension | Question | Common answers |
| --- | --- | --- |
| **License family** | Is it OSI-approved? | Apache 2.0 / MIT → yes; custom / community → no |
| **Usage caps** | Are there thresholds? | Monthly active users, company revenue, MaaS resale |
| **Obligations** | What must you do? | Attribution, copyright notice, notice of use, safety review |

Typical added clauses in 2026 custom licenses:

- **Attribution / notice**: required above a certain MAU or revenue threshold.
- **MaaS carve-out**: reselling the model as an API service needs a separate agreement above a revenue threshold.
- **MAU cap**: community licenses may cap monthly active users (e.g. the Llama 4 license).
- **Safety review**: very large MaaS providers may need to pass a review before commercial deployment (e.g. the GLM-5.3 license).
- **Acceptable use policy**: even Apache 2.0 weights can be accompanied by an AUP for the hosted API — the weights and the API are governed by different terms.

> **Practical rule:** read (1) the LICENSE / model card on the checkpoint page, (2) the API terms of service if you call a hosted endpoint, and (3) the acceptable use policy. These are three different documents.

### 2. Capability directions

| Direction | What to look for | Representative families |
| --- | --- | --- |
| General text & reasoning | Dense vs MoE, thinking modes, context length | DeepSeek, Qwen, Kimi, GLM, Mistral, gpt-oss, OLMo |
| Code & agentic coding | SWE-bench / Terminal-Bench style evals, tool use | Qwen-Coder, DeepSeek, GLM, Kimi, Mistral Large, MiniMax |
| Native multimodal (vision/video) | Early-fusion vision encoder, video & document understanding | Gemma, Qwen-VL, Kimi, Hy4, MiMo, Phi-vision |
| Speech & omni | ASR/TTS, real-time voice, full-duplex interaction | Qwen-Omni / Qwen-ASR, Voxtral, FunASR, MiniCPM-o |
| Image generation & editing | Flow-matching / DiT / AR hybrids, reference images | FLUX, Stable Diffusion, Qwen-Image, Z-Image, HunyuanImage |
| Embedding & reranking | Retrieval quality, multilingual, dimension | Qwen3-VL-Embedding/Reranker, Clipstral, dedicated embed models |
| Small / on-device | 1B–14B, quantization-friendly, edge runtimes | Gemma E2B/E4B, Phi, Ministral, Qwen small, MiniCPM |

### 3. Family notes

- **[Qwen](https://huggingface.co/Qwen)** — Broadest full-stack family: dense + MoE, native multimodal, coding, Omni/ASR, VL embedding/reranking, and image generation. Most releases Apache 2.0; flagship checkpoints use a custom license.
- **[DeepSeek](https://huggingface.co/deepseek-ai)** — MoE reasoning models with long context; weights under MIT, which is unusually permissive for frontier-scale models.
- **[Llama / Muse](https://huggingface.co/meta-llama)** — Llama 4 Scout/Maverick remains the last generation under the Llama name; 2026 open-weight releases use the Muse name. The community license caps MAU, but the fine-tuning ecosystem is the largest.
- **[Mistral](https://huggingface.co/mistralai)** — Efficient dense and MoE models, plus OCR, speech (Voxtral), embedding (Clipstral) and time-series (Timestral) specialists; mixed Apache 2.0 and custom ecosystem license.
- **[Gemma](https://huggingface.co/google)** — Moved to Apache 2.0 with Gemma 4; dense and MoE sizes from on-device to workstation, native image/audio support on smaller variants, 140+ languages. [Official model card](https://ai.google.dev/gemma/docs/core/model_card_4).
- **[GLM](https://huggingface.co/zai-org)** — Strong in agentic coding and long-horizon tasks; some releases MIT, the flagship uses a custom license with a large-MaaS-provider review clause.
- **[Kimi](https://huggingface.co/moonshotai)** — Trillion-parameter MoE with ~1M context and quantization-aware training; custom license with MaaS/attribution clauses.
- **[Phi](https://huggingface.co/microsoft)** — Small language models, MIT-licensed, with reasoning and multimodal variants; strong fit for edge/ONNX.
- **[OLMo / Molmo](https://huggingface.co/allenai)** — The "fully open" reference: weights, training data (Dolma), post-training data (Dolci), code and checkpoints under Apache 2.0.
- **[gpt-oss](https://huggingface.co/openai)** — Apache 2.0 MoE open-weight models, MXFP4-native, sized for single-GPU and workstation deployments.
- **[Hunyuan](https://huggingface.co/tencent)** — MoE with vision and Computer Use; Apache 2.0 for main releases; separate image-generation line.
- **[MiniMax](https://huggingface.co/MiniMaxAI)** — Agent-oriented, long-context, quantization-aware training; community license with attribution/notification and revenue-threshold clauses.
- **[FLUX](https://huggingface.co/black-forest-labs)** — Flow-matching image generation/editing; some checkpoints Apache 2.0, others under BFL commercial terms.
- **[Stable Diffusion](https://huggingface.co/stabilityai)** — Deepest image-generation ecosystem: LoRAs, ControlNet, pipelines, community tooling; community license.

### 4. Version snapshot (December 2026)

A dated orientation only — **not** a substitute for the official model card. Sizes and licenses are as reported by vendor model cards, official announcements and public reporting.

| Family | Representative 2026 open-weight releases | Reported scale | License tier |
| --- | --- | --- | --- |
| Qwen | Qwen4-35B-A3B (Dec), Qwen3.8-27B (Aug), Qwen3.8-Max | 35B/3B; 27B dense; 2.4T/95B | Apache 2.0 + custom on flagship |
| DeepSeek | DeepSeek-V4-Pro, V4.1-Flash | 1.6T/49B; ~552B | MIT |
| Meta | Muse Spark Open, Muse Glimmer 30B (Llama 4 remains last "Llama") | 816B/42B; 30B | Muse Model License / Apache 2.0 |
| Mistral | Mistral Large 4, Medium 3.5, Small 4, Ministral 3 | ~1.05T/49B down to 3B | Ecosystem license + Apache 2.0 |
| Gemma | Gemma 4 (E2B, E4B, 12B, 26B A4B, 31B) | 2B–31B effective | Apache 2.0 |
| GLM | GLM-5.3, GLM-5.3-Flash | 744B/40B; 320B/18B | Custom / MIT |
| Kimi | K3, K3.1 Pro | 2.8T/104B | Custom (K3/K3.1 Pro License) |
| MiMo | MiMo-V2.6-Pro, V2.6-Flash | 1.02T/42B; 309B/15B | MIT |
| Hunyuan | Hy4, Hy4 flash | 770B/49B; 224B/12B | Apache 2.0 |
| MiniMax | M3.1 Flash | 428B/23B | Community license |
| gpt-oss | gpt-oss-120b / 20b | 117B/5.1B; 21B/3.6B | Apache 2.0 |
| Phi | Phi-4-reasoning-vision-15B, Phi-4 family | 3.8B–15B | MIT |
| OLMo | Olmo 3 / 3.1 (7B, 32B) | 7B–32B | Apache 2.0 |

Trends worth remembering: **trillion-scale MoE**, **native multimodality**, **~1M context**, **quantization-aware training**, and **tiered licensing** are the defining features of the 2026 open-model landscape.

### 5. Checklist before commercial use

1. Read the LICENSE on the exact checkpoint page (not just the family README).
2. Check whether an attribution, notice or revenue/MAU threshold applies to you.
3. If you offer model-as-a-service, check the MaaS carve-out separately.
4. Check the AUP and the hosted-API terms if you mix self-hosted weights with an API.
5. Verify the training-data provenance and any dataset license for fine-tuning work.
6. Re-check at every model upgrade — licenses can change between generations.

---

<a name="简体中文"></a>

## 简体中文

### 1. 许可深入解读

「开源」不是非黑即白。三个维度决定你实际能做什么：

| 维度 | 要问的问题 | 常见答案 |
| --- | --- | --- |
| **许可类型** | 是否 OSI 认可？ | Apache 2.0 / MIT → 是；自定义 / 社区许可 → 否 |
| **使用上限** | 有没有门槛？ | 月活用户、公司营收、MaaS 转售 |
| **附加义务** | 必须做什么？ | 署名、保留版权声明、使用通知、安全审查 |

2026 年自定义许可里常见的附加条款：

- **署名 / 通知**：超过一定 MAU 或营收后必须署名或告知。
- **MaaS 例外条款**：把模型作为 API 服务转售，超过营收门槛需另行签约。
- **MAU 上限**：社区许可可能限制月活（如 Llama 4 许可）。
- **安全审查**：超大型 MaaS 服务商商用前需通过审查（如 GLM-5.3 许可）。
- **可接受使用政策（AUP）**：即便权重是 Apache 2.0，托管 API 仍可能另有 AUP —— 权重与 API 受不同条款约束。

> **实操原则**：分别读 ①checkpoint 页面的 LICENSE / 模型卡、②调用托管端点时的 API 服务条款、③AUP。这是三份不同文件。

### 2. 能力方向

| 方向 | 关注点 | 代表家族 |
| --- | --- | --- |
| 通用文本与推理 | 稠密 vs MoE、思考模式、上下文长度 | DeepSeek、Qwen、Kimi、GLM、Mistral、gpt-oss、OLMo |
| 代码与智能体编程 | SWE-bench / Terminal-Bench 类评测、工具调用 | Qwen-Coder、DeepSeek、GLM、Kimi、Mistral Large、MiniMax |
| 原生多模态（视觉/视频） | 早期融合视觉编码器、视频与文档理解 | Gemma、Qwen-VL、Kimi、Hy4、MiMo、Phi-vision |
| 语音与全模态 | ASR/TTS、实时语音、全双工交互 | Qwen-Omni / Qwen-ASR、Voxtral、FunASR、MiniCPM-o |
| 图像生成与编辑 | 流匹配 / DiT / AR 混合、多图参考 | FLUX、Stable Diffusion、Qwen-Image、Z-Image、HunyuanImage |
| 嵌入与重排 | 检索质量、多语言、向量维度 | Qwen3-VL-Embedding/Reranker、Clipstral、专用嵌入模型 |
| 小模型 / 端侧 | 1B–14B、量化友好、边缘运行时 | Gemma E2B/E4B、Phi、Ministral、Qwen 小尺寸、MiniCPM |

### 3. 家族速记

- **[Qwen](https://huggingface.co/Qwen)** — 全线最全：稠密 + MoE、原生多模态、代码、Omni/ASR、VL 嵌入重排、图像生成；多数 Apache 2.0，旗舰用自定义许可。
- **[DeepSeek](https://huggingface.co/deepseek-ai)** — MoE 推理 + 长上下文，权重 MIT，在前沿规模里属异常宽松。
- **[Llama / Muse](https://huggingface.co/meta-llama)** — Llama 4 Scout/Maverick 是最后一代 Llama 命名；2026 年开放权重改用 Muse。社区许可有 MAU 上限，但微调生态最大。
- **[Mistral](https://huggingface.co/mistralai)** — 高效稠密/MoE，另有 OCR、语音(Voxtral)、嵌入(Clipstral)、时序(Timestral)专用模型；Apache 2.0 与自定义生态许可混合。
- **[Gemma](https://huggingface.co/google)** — Gemma 4 起改用 Apache 2.0；端侧到工作站的稠密/MoE 多档，小尺寸原生音频，140+ 语言。[官方模型卡](https://ai.google.dev/gemma/docs/core/model_card_4)。
- **[GLM](https://huggingface.co/zai-org)** — 智能体编程与长程任务强；部分 MIT，旗舰自定义许可含大型 MaaS 审查条款。
- **[Kimi](https://huggingface.co/moonshotai)** — 万亿参数 MoE、约 1M 上下文、量化感知训练；自定义许可含 MaaS 与署名条款。
- **[Phi](https://huggingface.co/microsoft)** — MIT 小语言模型，含推理与多模态变体，适合边缘 / ONNX。
- **[OLMo / Molmo](https://huggingface.co/allenai)** — 「完全开放」标杆：权重、训练数据(Dolma)、后训练数据(Dolci)、代码、检查点全 Apache 2.0。
- **[gpt-oss](https://huggingface.co/openai)** — Apache 2.0 开放权重 MoE，原生 MXFP4，面向单卡 / 工作站。
- **[Hunyuan 混元](https://huggingface.co/tencent)** — MoE + 视觉 + Computer Use，主线 Apache 2.0；另有图像生成线。
- **[MiniMax](https://huggingface.co/MiniMaxAI)** — Agent 友好、长上下文、量化感知训练；社区许可含署名/通知与营收门槛。
- **[FLUX](https://huggingface.co/black-forest-labs)** — 流匹配图像生成/编辑；部分 Apache 2.0，部分 BFL 商用条款。
- **[Stable Diffusion](https://huggingface.co/stabilityai)** — 图像生成生态最深：LoRA、ControlNet、管线、社区工具齐全；社区许可。

### 4. 版本快照（2026 年 12 月）

仅作带日期的定位参考，**不能替代官方模型卡**。规模与许可来自厂商模型卡、官方公告与公开报道。

| 家族 | 2026 年代表开放权重版本 | 报道规模 | 许可层级 |
| --- | --- | --- | --- |
| Qwen | Qwen4-35B-A3B(12月)、Qwen3.8-27B(8月)、Qwen3.8-Max | 35B/3B；27B 稠密；2.4T/95B | Apache 2.0 + 旗舰自定义 |
| DeepSeek | DeepSeek-V4-Pro、V4.1-Flash | 1.6T/49B；约 552B | MIT |
| Meta | Muse Spark Open、Muse Glimmer 30B（Llama 4 为最后一代 Llama） | 816B/42B；30B | Muse Model License / Apache 2.0 |
| Mistral | Mistral Large 4、Medium 3.5、Small 4、Ministral 3 | 约 1.05T/49B 至 3B | 生态许可 + Apache 2.0 |
| Gemma | Gemma 4（E2B、E4B、12B、26B A4B、31B） | 有效 2B–31B | Apache 2.0 |
| GLM | GLM-5.3、GLM-5.3-Flash | 744B/40B；320B/18B | 自定义 / MIT |
| Kimi | K3、K3.1 Pro | 2.8T/104B | 自定义（K3/K3.1 Pro License） |
| MiMo | MiMo-V2.6-Pro、V2.6-Flash | 1.02T/42B；309B/15B | MIT |
| Hunyuan | Hy4、Hy4 flash | 770B/49B；224B/12B | Apache 2.0 |
| MiniMax | M3.1 Flash | 428B/23B | 社区许可 |
| gpt-oss | gpt-oss-120b / 20b | 117B/5.1B；21B/3.6B | Apache 2.0 |
| Phi | Phi-4-reasoning-vision-15B、Phi-4 系列 | 3.8B–15B | MIT |
| OLMo | Olmo 3 / 3.1（7B、32B） | 7B–32B | Apache 2.0 |

值得记住的趋势：**万亿级 MoE**、**原生多模态**、**约 1M 上下文**、**量化感知训练**、**分层许可**。

### 5. 商用前检查清单

1. 读该 checkpoint 页面上的 LICENSE（不只是家族 README）。
2. 确认是否触发署名、通知或营收/MAU 门槛。
3. 若提供 MaaS，单独核对 MaaS 例外条款。
4. 混用自托管权重与 API 时，核对 AUP 与托管 API 条款。
5. 微调前确认训练数据来源与数据集许可。
6. 每次模型升级都重查 —— 许可可能换代即变。

---

[← 返回主文档 / Back to README](../README.md) · [下一篇：部署与量化 / Next: Deployment & Quantization](deployment-and-quantization.md)
