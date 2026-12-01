# hands-on 百日论文计划｜近一年多模态内容理解技术进展调研

> **调研口径**：截至 2026-12-01；“近一年”指 2025-12-01—2026-12-01。文中 [2026] 表示论文/模型工作在 2026 年公开或发表；[背景] 为窗口外但有助理解脉络的代表作。对尚处预印本的工作标明 arXiv，不把预印本写成顶会录用论文。商业模型能力以厂商模型卡或技术博客为准，视为厂商报告而非独立复现结论。
>
> **面向对象**：短视频、直播、泛图文内容安全审核与内容生态治理团队。重点不是追求通用榜单第一，而是识别细粒度政策风险，使用可复核证据，在低延迟、低误杀、可控成本与持续变化的内容分布中稳定运行。

## 摘要

过去一年，多模态大模型的进步主要体现在从“把若干帧和转写拼进提示词”走向**原生音视频联合建模、长时序证据检索、流式增量处理、按需调用工具、过程可验证推理，以及面向线上预算的 token/KV cache 优化**。对治理业务而言，真正重要的进展并非通用模型替代所有专用分类器，而是形成“专用低延迟检测器 + 多模态模型复核/解释 + 人审兜底 + 持续评估”的分层系统。

2026 年的直接行业证据尤其清晰：ACL Industry Track 收录了《IPS: In-Prompt Process Supervision for Short Video Content Moderation》和社媒 AIGC 检测系统；CVPR 2026 出现视频安全、多模态安全评测与流式压缩工作；ICLR/CVPR 研究则把视频理解推向按需取证、记忆、轨迹级 RL 和动态推理。它们共同指向可部署重点：**策略条件化、时间戳/区域级证据、跨模态冲突识别、按风险分层路由、线上漂移回流**。

## 1. 会议议程与行业入口：按顶会 track 组织阅读

以下不是说每个会议都有正式“多模态内容治理”赛道，而是把其官方 track/topic 映射到团队选题。会议 CFP / topic 是征稿分类，不等于该方向已被会议论文证明有效。

| 会议 | 官方设置与本主题相关入口 | 对团队的阅读建议 |
|---|---|---|
| **NeurIPS 2026** | 主会 topics 明确包含 Computer Vision、Language and Multimodal Language Models、Socio-technical aspects、Human interaction、RL、Data-centric aspects、SysML Infrastructure；另有独立 **Evaluations and Datasets Track** 与 **Position Papers Track**。目前官网材料提供 CFP、track 和日程信息；大会在 2026 年 12 月举行，论文中应区分“录用/线上已公开”和“即将报告”。[官方 CFP](https://neurips.cc/Conferences/2026/CallForPapers)、[E&D Track](https://neurips.cc/Conferences/2026/CallForEvaluationsDatasets)、[Position Track](https://neurips.cc/Conferences/2026/CallForPositionPapers) | 优先盯数据/评测、系统与安全可靠性；把治理政策覆盖、误杀代价、跨模态攻击面作为评测集与 position 议题。大会 expo 的行业议程是观察工程落地的补充入口，不替代论文证据。 |
| **ICLR 2026** | 官方 topic 覆盖 representation learning、vision/audio/speech/language、generative models、RL、safety/privacy/fairness、datasets/benchmarks、infrastructure/hardware；OpenReview 是主会论文和公开讨论入口。[官方 CFP/topic](https://iclr.cc/Conferences/2026/CallForPapers)、[OpenReview](https://openreview.net/group?id=ICLR.cc/2026/Conference) | 适合跟踪多模态表示、视频推理、训练与泛化；结合评审意见看实验是否有真实长视频、跨域和证据定位评估。 |
| **ICML 2026** | topic 包括 evaluation、ML systems、RL、trustworthy ML、application-driven ML，并单独征集 position papers。[官方 CFP](https://icml.cc/Conferences/2026/CallForPapers) | 适合追踪可验证奖励、系统成本与可信评估；应用论文需看问题定义及可复现性，不仅看模型效果。 |
| **CVPR 2026** | CVF Open Access 论文和 workshop 构成视觉/视频、理解生成、安全、流式视觉等主要入口；在本次检索到的直接相关成果中有 Video Safety、long-video memory、streaming compression 和视频 AIGC 检测。[CVPR 2026 Open Access](https://openaccess.thecvf.com/CVPR2026) | 对审核团队最直接：短视频时间定位、视觉伪造痕迹、跨帧攻击与流式推理；workshop 可关注生成式媒体检测和安全议题。 |
| **ACL 2026** | 有独立、正式的 **Industry Track**，接受真实部署或预期落地的 NLP/语音工作；2026 Industry Track 共 532 篇投稿、153 篇录用，热门主题包括 LLM、RAG/Agent、模型优化、评估、安全可信与多模态/语音。[Industry Track CFP](https://2026.aclweb.org/calls/industry_track/)、[Accepted papers](https://2026.aclweb.org/program/industry/)、[Track overview](https://aclanthology.org/2026.acl-industry.1/) | **本报告最值得重点追踪的行业轨道**：直接读短视频审核 IPS、社媒 AIGC 检测、全双工语音预处理论文。留意数据漂移、线上指标、成本与人工复核闭环。 |
| **AAAI 2026** | 主会外有 **Special Track on AI Alignment**、**AI for Social Impact**、**Interactive Industry Sessions**、IAAI、demo 与 workshops。[官方大会入口](https://aaai.org/conference/aaai/aaai-26/)、[Program Overview](https://aaai.org/conference/aaai/aaai-26/program-overview/) | Industry Sessions 是产业实践补充；Alignment/Social Impact 可用于政策、安全、公平与治理方法阅读。注意 IAAI 应用论文与赞助商分享的证据类型不同。 |

**检索结论**：ACL 2026 是六个会议中与本业务结合最直接的正式行业入口；NeurIPS 的 E&D、ICML 的可信 ML/evaluation、AAAI 的 AI Alignment/Social Impact、CVPR 的视频安全/生成式媒体 workshop 则分别补足数据基准、可靠性和视觉威胁面。顶会 session/topic 只能作为研究地图，建议每季度按 track 复盘，不把 track 名称当作技术成果。

## 2. 七个研究方向

### 方向一：原生多模态基础模型与跨模态一致性

**代表工作**

- **[2026] Qwen3.5-Omni Technical Report**，Alibaba Qwen Team，arXiv: [2604.15804](https://arxiv.org/abs/2604.15804)。报告称其面向图像、音频、视频与文本的一体化输入，并覆盖长音频/视频理解和交互。属于技术报告，性能主张需针对团队数据独立验证。
- **[2026] WeMM-Video: Pushing the Frontiers of Open-Source Omni-Modal Video Understanding**，Tencent，arXiv: [2611.26409](https://arxiv.org/abs/2611.26409)。主张面向含音频视频的开源模型系列和多基准评测，适合作为“开源 omni-video”评估对象；目前为预印本。
- **[2026] Gemini 3.1 Pro Model Card**，Google DeepMind，官方模型卡：[链接](https://deepmind.google/models/model-cards/gemini-3-1-pro/)。声明支持文本、音频、图像、视频及长上下文/Agentic 评测；这是厂商模型卡，不等于同条件独立比较。
- **[背景，2025-09，早于窗口] Qwen3-Omni Technical Report**，arXiv: [2509.17765](https://arxiv.org/abs/2509.17765)。作为 Thinker/Talker 与原生音视频架构的窗口外基线。

**关键技术点**：单一或紧耦合骨干统一处理多模态 token；图像帧、音频片段、文字与时间戳交错输入；MoE/专用编码器兼顾吞吐；统一模型减少级联接口的语义损失，但未自动解决模态偏置、静音/低画质、转写错误或风险类别不平衡。

**趋势判断**：从“单一图片 VLM + ASR/抽帧工具”走向可直接消费同步 AV 的模型，但可用模型与 API 能力、开放权重、推理价格、隐私条件差异仍大。对审核而言，音视频联合输入的价值是识别“画面正常但旁白违法”“字幕与语音不一致”等跨模态风险，而非盲目替换现有各模态专家。

**团队启发 / 结合点**：挑选 1 个开源 omni 模型和 1 个闭源 API 做影子评测；构造音轨、字幕、画面冲突样本，按风险类别和语言分层报告 precision/recall、置信度、证据时间戳与单位成本。线上仍以专用模型承担高并发初筛，原生 MLLM 用于疑难复核、复杂上下文与策略解释。

### 方向二：长视频理解、时间定位与持续记忆

**代表工作**

- **[2026] Agentic Very Long Video Understanding (EGAgent)**，arXiv: [2601.18157](https://arxiv.org/abs/2601.18157)。使用实体-场景图、结构搜索、视觉与音频检索，处理日级/周级第一人称流；适合借鉴实体、事件和跨片段关系记忆。
- **[2026] Scaling the Long Video Understanding of MLLMs via Visual Memory Mechanism**，CVPR 2026，[论文页](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_via_Visual_Memory_Mechanism_CVPR_2026_paper.html)。以视觉记忆扩展长视频建模。
- **[2026] VideoITG: Multimodal Video Understanding with Instructed Temporal Grounding**，CVPR 2026，[论文页](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.html)。强调指令驱动的时间定位。
- **[2026] VideoScout: Learning Agentic Active Exploration with Adaptive Reasoning Pacing**，arXiv: [2609.15606](https://arxiv.org/abs/2609.15606)。将长视频定义为顺序证据获取，按需调节观看速度、保留信息、回看不确定片段与停止时机，并以轨迹级 RL 训练。

**关键技术点**：稀疏关键帧不够时按查询主动回看；将片段/实体/事件建索引；保存可检索的跨片段记忆；输出时间戳或片段证据；根据疑点动态提高帧率/分辨率。固定均匀抽帧简单稳定，但容易漏过低频、短时违规动作；密集全帧输入则带来上下文膨胀、延迟和误报传播。

**趋势判断**：长视频能力的核心会从“把更多帧塞进上下文”转为“有策略地找证据并记录来源”。这一点和内容安全的判定天然契合，因为处罚结果需要定位到具体秒、具体说话人/主体和上下文。

**团队启发 / 结合点**：审核输出采用结构化证据单元 `{policy_id, start/end_ms, modality, transcript/frame_ref, confidence}`；对涉黄涉暴/诈骗等类别建立短时片段召回与上下文扩展两阶段机制；验证误判是否来自截断上下文或抽帧漏检。直播可按事件触发保留前后窗口，避免全量高帧率处理。

### 方向三：音频、语音与实时/流式多模态理解

**代表工作**

- **[2026] Speak While Watching: Unleashing TRUE Real-Time Video Understanding Capability of MLLMs**，arXiv: [2601.06843](https://arxiv.org/abs/2601.06843)。提出 Overlapped、Group-Decoupled、Gap-Isolated 等并行流式策略，放松传统位置连续性约束；论文报告某配置最高约 2× 加速，需在直播审核负载上重测。
- **[2026] Sommelier: Scalable Open Multi-turn Audio Pre-processing for Full-duplex Speech Language Models**，ACL 2026 Industry Track，[论文页](https://aclanthology.org/2026.acl-industry.18/)。面向全双工语音数据处理，重点针对重叠说话、回馈语和说话人分离/ASR 质量问题。
- **[2026] Qwen3.5-Omni Technical Report**，arXiv: [2604.15804](https://arxiv.org/abs/2604.15804)，可作为实时音视频统一处理候选。

**关键技术点**：增量音频/视频编码，在线 VAD/ASR/diarization，音视频同步时间线，边到达边推理；语音重叠、背景音乐、口音、隐语/谐音、机器配音和音轨剪辑会给 ASR 与说话人归属带来系统性误差。全双工交互研究的实时能力可以借鉴，但审核需要“只听不回话”的被动监控模式，安全策略与目标函数不同。

**趋势判断**：低延迟推理需要流水线并发而不是单个大模型等完整片段；流式模型应支持可撤销/暂定判断，避免未看完上下文就触发不可逆处置。短视频审核通常更需要快速初筛，直播场景更需要持续监测、迟滞和事件状态机。

**团队启发 / 结合点**：将实时系统拆成音频事件流、视觉事件流、ASR/字幕、融合判定四条异步管线；定义分级 SLA（首个风险信号延迟、最终判定延迟、漏检率）；同一违规事件在跨片段状态中去重；在 ASR 低置信度或模态冲突时升级复核，而非把转写文本当真值。

### 方向四：内容安全、审核基准与跨模态攻击面

**代表工作**

- **[2026] IPS: In-Prompt Process Supervision for Short Video Content Moderation**，ACL 2026 Industry Track，[论文页/PDF](https://aclanthology.org/2026.acl-industry.89/)。把策略拆成辅助问题，在 SFT 期间监督过程，面向仇恨言论、不原创内容、成人裸露/性行为等短视频审核任务。直接说明通用语义理解不等于政策细节理解。
- **[2026] LLaVAShield: Safeguarding Multimodal Multi-Turn Dialogues in Vision-Language Models**，CVPR 2026，[CVF Open Access](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_LLaVAShield_Safeguarding_Multimodal_Multi-Turn_Dialogues_in_Vision-Language_Models_CVPR_2026_paper.pdf)。聚焦多轮视觉语言交互中的安全治理；启示是风险可能跨轮次累积或因上下文切换而改变。
- **[2026] OutSafe-Bench: A Benchmark for Multimodal Offensive Content Detection in LLMs**，CVPR 2026 Findings，[论文页](https://www.computer.org/csdl/proceedings-article/cvprf/2026/475700b965/2kpUw9bkmE8)，覆盖中英文本、图像、音频、视频及多类风险；适合用作测试覆盖检查，不能直接代表短视频平台真实分布。
- **[2026] Breaking Multimodal LLM Safety via Video-Driven Prompting**，CVPR 2026，[论文页](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Breaking_Multimodal_LLM_Safety_via_Video-Driven_Prompting_CVPR_2026_paper.html)。研究视频输入与视觉安全对齐的脆弱性；治理侧应把跨帧、文字叠加、重复/相似帧和时序组合纳入红队测试。此处仅总结防御相关风险，不提供攻击操作流程。
- **[背景，2025-11，早于窗口] OutSafe-Bench 预印本**，arXiv: [2511.10287](https://arxiv.org/abs/2511.10287)。CVPR 2026 发表版见上。
- **[背景，2025] VideoSafetyBench (VSB-77k)**，arXiv: [2505.16643](https://arxiv.org/abs/2505.16643)，说明视频模态可能显著放大安全风险，作为时间窗口外风险基线。

**关键技术点**：政策细粒度拆解、过程监督、复合风险共现、多轮上下文安全、跨模态矛盾与时序攻击评测；人审标签与平台处置结果不能混为一类 ground truth。安全模型需同时报告不同风险的召回、误杀、校准、跨语言/方言、对抗扰动和政策版本变化。

**趋势判断**：安全研究正在从单轮“拒不拒答”扩展到实际审核的“识别什么风险、依据哪条政策、发生在哪里、是否需要进一步处置”。公开 benchmark 数量增长，但真实审核分布、长尾新梗和平台政策版本仍是核心缺口。

**团队启发 / 结合点**：把政策手册转成版本化标签本体与决策树；训练模型对每个政策要素给出证据与缺失信息；将难例、申诉翻案、热点新梗变成带来源与时效的评测切片；基于业务成本做阈值和人工队列配置。公开集只做 sanity check，最终以脱敏、合规、严格权限控制的内部金标集做验收。

### 方向五：多模态推理、RL 与可验证证据

**代表工作**

- **[2026] VideoReasonBench**，ICLR 2026，[OpenReview 论文 PDF](https://openreview.net/pdf?id=1Mblo6U8kp)。长链视频推理基准揭示模型在复杂视频推理上仍显著落后；增强推理模型之间差异大，不能把 CoT 输出长度当作正确性的替代指标。
- **[2026] Thinking With Videos: Multimodal Tool-Augmented Reinforcement Learning for Long Video Reasoning (VITAL)**，CVPR 2026，[论文页](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.html)。模型可按需请求更密集的视频帧并进行多模态工具增强推理。
- **[2026] Reinforce to Learn, Elect to Reason (RLER)**，arXiv: [2604.04379](https://arxiv.org/abs/2604.04379)。用 frame-sensitive、透明性和反重复奖励塑造证据轨迹；推理时对多候选按证据一致性、置信度和非冗余加权选答。
- **[2026] Perception Before Reasoning: Dynamic Latent Reasoning for Video Understanding (DyLaR)**，arXiv: [2608.04124](https://arxiv.org/abs/2608.04124)。先定位相关视觉证据，再按需进入推理；论文报告减少冗长 CoT token 的同时提升视频基准表现。
- **[2026] Wan-R1: Verifiable-Reinforcement Learning for Video Reasoning**，arXiv: [2603.27866](https://arxiv.org/abs/2603.27866)。核心经验是可验证任务奖励更稳定，纯模型打分奖励可能诱发退化；任务对象偏视频生成/规划，其奖励设计思路可迁移，效果不能直接外推审核。

**关键技术点**：过程监督与结果奖励分离；基于时间戳/区域/ASR 片段的证据奖励；工具调用轨迹、停止条件与预算控制；规则或人工验证器优先于自评判模型；RL 优化要防止模型学会“说得像有证据”而非真正看过证据。

**趋势判断**：多模态推理的价值从“讲出很长的理由”转到“检索对证据、做足够推理、返回可核查的结论”。审核任务的奖励可部分程序化（政策标签、时间区间、对象定位），适合优先尝试可验证 RL/偏好优化；纯主观伦理判断则需要人类审校与稳健评估。

**团队启发 / 结合点**：对违规片段设置可执行证据规范，训练/评估检查“判定—条款—证据时段/区域”是否闭合；基于模型错判构建难例训练集，奖励精确召回与恰当弃权；把解释是否支持复核作为质量指标，同时禁止把模型自述理由直接当执法证据。

### 方向六：统一理解与生成、多模态 Agent

**代表工作**

- **[2026] Uni-ViGU: Towards Unified Video Generation and Understanding via a Diffusion-Based Video Generator**，arXiv: [2604.08121](https://arxiv.org/abs/2604.08121)。探索同一扩散视频模型兼顾理解与生成，直接面对生成成本高于理解成本的架构张力。
- **[2026] Vega: Bridging Video Understanding and Generation in a Unified Framework**，arXiv: [2606.31326](https://arxiv.org/abs/2606.31326)。以自回归语义关键帧表示引导扩散模块生成稠密视频。
- **[2026] Archon: A Unified Multimodal Model for Holistic Digital Human Generation**，CVPR 2026，[CVF Open Access](https://openaccess.thecvf.com/content/CVPR2026/papers/Bao_Archon_A_Unified_Multimodal_Model_for_Holistic_Digital_Human_Generation_CVPR_2026_paper.pdf)。统一文本、音频、动作、图像与视频的数字人生成/理解任务。
- **[2026] Online Video Agent Harness for Long Video Understanding (VideoXAgent)**，arXiv: [2609.12818](https://arxiv.org/abs/2609.12818)。在线规划、按需调用 ASR/OCR/VLM/检测等工具、汇总多模态证据，并设置预算和终止机制。

**关键技术点**：理解与生成共享 token/表征，或采用 AR 语义规划 + diffusion 像素生成；Agent harness 将模型与可控工具、记忆、权限、证据记录、预算及停止机制组合。统一生成能力会扩大合成伪造、冒用身份与误导性内容供给面；审核端需要同步建设生成内容检测与来源溯源，而非只关注生成模型本身。

**趋势判断**：统一模型可降低模态切换成本，Agent 可扩展处理复杂内容，但生成/理解共享并不保证一致、安全或可控。对于审核，最先落地的通常是只读分析 Agent：按疑点调工具、生成报告、辅助申诉复核；不应让其直接拥有惩罚、封禁等高影响权限。

**团队启发 / 结合点**：为工具调用建立 allowlist、时限、预算和可审计日志；先用 Agent 做“取证/总结/复核建议”，由确定性策略引擎或人审落最终动作；将生成式内容、数字人、口型/旁白合成加入 AIGC 风险类目。对可疑片段保留模型证据引用而不复制全量敏感内容。

### 方向七：数据工程、推理优化、harness 与 RSI

**代表工作**

- **数据：[2026] All in One: A Unified Synthetic Data Pipeline for Multimodal Video Understanding**，arXiv: [2604.12335](https://arxiv.org/abs/2604.12335)。通过统一合成流水线为计数、VQA、分割产生结构化监督，验证合成数据可辅助视频理解；审核应用需要防模板偏差和合成/真实域差异。
- **线上数据闭环：[2026] Detecting AI-Generated Content on Social Media with Multi-modal Language Models**，ACL 2026 Industry Track，[论文页](https://aclanthology.org/2026.acl-industry.15/)。以持续策展的多模态社媒数据训练小型 VLM，同时输出检测与解释，并报告真实平台部署经验。重点借鉴“持续更新数据 + 紧凑模型 + 下游线上指标”的闭环思路。
- **推理：[2026] StreamingTOM: Streaming Token Compression for Efficient Video Understanding**，CVPR 2026，[论文页](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_StreamingTOM_Streaming_Token_Compression_for_Efficient_Video_Understanding_CVPR_2026_paper.html)。训练免更新流式 token 压缩/在线量化记忆，论文报告明显 KV cache 压缩与首 token 延迟改善；应在目标 GPU、视频帧率、并发与质量约束下复测。
- **推理：[2026] HybridKV: Hybrid KV Cache Compression for Efficient MLLM Inference**，ACL 2026，[论文页](https://aclanthology.org/2026.acl-long.594/)。论文报告最多 7.9× KV cache 节省与 1.52× 解码加速，测试基于 Qwen2.5-VL-7B 等设定；数值不应未经复测写入生产容量规划。
- **Harness：[2026] Online Video Agent Harness for Long Video Understanding**，arXiv: [2609.12818](https://arxiv.org/abs/2609.12818)；以及 Google Developers 的 [Anatomy of Harness Engineering](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/)。两者强调围绕模型设计工具、约束、评测、行为日志与迭代机制；Google 文章偏 coding agent，迁移到审核时应理解为通用工程原则而非审核实证。
- **RSI：[2026，研究前沿/非成熟生产范式] Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops**，arXiv: [2607.07663](https://arxiv.org/abs/2607.07663)；**RSI-Env**，arXiv: [2611.01736](https://arxiv.org/abs/2611.01736)。文献将提示/策略/训练数据/模型/harness 的闭环更新纳入自改进谱系，同时指出评估器可信度、分布坍缩、计算成本和人类设定目标仍是限制。对审核建议只吸收“有界、可回滚、可审计”的评估—修复循环，不采用无人审批的自我改权或自动改政策。

**关键技术点**：

1. **数据工程**：政策本体与标签版本化；去重/来源/授权/隐私检查；高质量难例挖掘；合成数据与真实数据分桶评测；标注员一致性及申诉翻案回流；跨模态时间同步和片段级证据标签。
2. **架构**：专用检测器、音视频编码器、MLLM/Agent 分层组合；不同风险类别按需调用能力；模型与策略解耦，政策变化优先走可审计配置和小规模增量训练。
3. **训练**：阶段式 SFT、过程监督、偏好/可验证奖励、蒸馏；避免仅优化总准确率，应对稀有高危类别和误杀成本使用成本敏感指标与校准。
4. **推理优化**：抽帧/分辨率自适应、视觉 token 压缩、KV cache、量化、批处理、早退/级联、缓存重复内容特征；需同时测质量、P50/P95 延迟、GPU 秒/条和峰值显存。
5. **Harness/RSI**：工具权限、时间预算、终止条件、证据来源、日志、影子流量、离线回放、分阶段发布和自动回滚；自动发现问题可以，修改生产模型/处置规则必须经过独立评估与人工审批。

**趋势判断**：多模态审核系统的竞争壁垒将更多来自高质量私域评测、数据治理、策略执行一致性、流式效率与回流闭环，而非单次换用更大的基础模型。RSI 有效部分在有界系统改进：从线上错误中提出候选修复，经过独立验证再灰度；开放式“自我改进”证据不足且风险高。

**团队启发 / 结合点**：建设一套可复现的治理评测 harness：固定模型/提示/解码/输入预处理版本，保存逐样本证据和成本；按政策、语言、内容类型、直播/短视频、时效性切分；上线采用影子—灰度—双轨评估—回滚；新模型先证明质量/成本 Pareto 改善再替换。将申诉成功案例与新型违规模式纳入人工审校后的数据循环。

## 3. 面向短视频平台的推荐技术路线

### 3.1 参考架构

```text
内容接入
  ├─ 去重/元数据/文本/ASR/OCR/视觉帧/说话人/时间同步
  ├─ 低成本专用模型：高召回多风险初筛 + AIGC/重复内容检测
  ├─ 风险路由器：按类别、置信度、模态冲突、热度和严重度升级
  ├─ MLLM/Agent：按需看片段、取字幕/ASR/OCR/检测器结果，给出证据和政策理由
  ├─ 规则/政策引擎 + 人审：决定处置；高影响动作保持可追溯审批
  └─ 反馈闭环：申诉/翻案/漏检/新梗 → 金标集 → 离线回放 → 灰度
```

### 3.2 评估指标优先级

- **治理效果**：按风险类别、严重度和语言报告 Recall@固定误杀率、PR-AUC、校准误差；单一总体准确率会掩盖长尾漏检。
- **证据质量**：违规时间段 IoU、对象/说话人归属、OCR/ASR 引用准确性、人工复核一致率、不可判定率。
- **生产效率**：P50/P95 首判/终判延迟、每千条 GPU 秒、峰值显存、每个有效拦截成本、升级人审比例。
- **稳健性**：跨模态冲突、剪辑/遮挡/低码率/叠字、ASR 口音、混合语言、实时漂移、对抗/边界案例和政策变更前后回归。
- **治理约束**：最小化敏感数据留存；记录模型版本、政策版本与证据引用；将自动化建议与最终处置分开记录。

### 3.3 建议的 90 天验证顺序

1. **第 1–2 周：基线与标签治理**。盘点政策本体、内部金标/申诉翻案、现有 ASR/OCR/图像/视频模型；确定 10–20 个高损失类别及统一离线回放集。
2. **第 3–5 周：模型影子比较**。比较当前级联、一个开源 omni MLLM、一个商用多模态 API；记录时间戳证据、跨模态一致性、价格和隐私边界，先跑离线与影子流量。
3. **第 6–8 周：策略过程监督**。选一至两个类别（如短视频辱骂/成人内容或诈骗误导），建设辅助问题与证据标注，复现 IPS 类方案；同时测试拒答/弃权和误杀成本。
4. **第 9–10 周：流式性能与长视频**。在直播/长视频场景测动态抽帧、事件窗口、流式 token/KV 优化、时延分位数和漏检回放。
5. **第 11–12 周：受控闭环**。建立候选修复生成、独立离线评估、影子、灰度、回滚机制；不允许自改政策或直接自动化高影响处置。

## 4. 2026 年论文/模型清单（建议优先级）

| 优先级 | 工作 | 时间 / 来源 | 主题 | 链接 |
|---|---|---|---|---|
| P0 | IPS: In-Prompt Process Supervision for Short Video Content Moderation | ACL 2026 Industry Track | 短视频审核 | [ACL Anthology](https://aclanthology.org/2026.acl-industry.89/) |
| P0 | Detecting AI-Generated Content on Social Media with Multi-modal Language Models | ACL 2026 Industry Track | AIGC 社媒检测/线上闭环 | [ACL Anthology](https://aclanthology.org/2026.acl-industry.15/) |
| P0 | OutSafe-Bench | CVPR 2026 Findings | 多模态安全评测 | [IEEE Computer Society](https://www.computer.org/csdl/proceedings-article/cvprf/2026/475700b965/2kpUw9bkmE8) / [arXiv 2511.10287](https://arxiv.org/abs/2511.10287) |
| P0 | Speak While Watching | arXiv:2601.06843 (2026) | 实时视频理解 | [arXiv](https://arxiv.org/abs/2601.06843) |
| P0 | VideoScout | arXiv:2609.15606 (2026) | 长视频 Agent/RL | [arXiv](https://arxiv.org/abs/2609.15606) |
| P0 | VideoXAgent / Online Video Agent Harness | arXiv:2609.12818 (2026) | 长视频 harness、工具取证 | [arXiv](https://arxiv.org/abs/2609.12818) |
| P0 | Thinking With Videos / VITAL | CVPR 2026 | 工具增强长视频推理 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.html) |
| P0 | LLaVAShield | CVPR 2026 | 多轮视觉语言安全 | [CVF PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_LLaVAShield_Safeguarding_Multimodal_Multi-Turn_Dialogues_in_Vision-Language_Models_CVPR_2026_paper.pdf) |
| P1 | VideoReasonBench | ICLR 2026 | 视频推理评测 | [OpenReview PDF](https://openreview.net/pdf?id=1Mblo6U8kp) |
| P1 | VideoITG | CVPR 2026 | 视频时间定位 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.html) |
| P1 | EGAgent | arXiv:2601.18157 (2026) | 超长视频与跨片段记忆 | [arXiv](https://arxiv.org/abs/2601.18157) |
| P1 | RLER | arXiv:2604.04379 (2026) | 证据奖励/候选裁决 | [arXiv](https://arxiv.org/abs/2604.04379) |
| P1 | DyLaR | arXiv:2608.04124 (2026) | 感知先行/动态推理 | [arXiv](https://arxiv.org/abs/2608.04124) |
| P1 | StreamingTOM | CVPR 2026 | 流式 token/KV 压缩 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_StreamingTOM_Streaming_Token_Compression_for_Efficient_Video_Understanding_CVPR_2026_paper.html) |
| P1 | HybridKV | ACL 2026 | 多模态 KV cache | [ACL Anthology](https://aclanthology.org/2026.acl-long.594/) |
| P1 | Sommelier | ACL 2026 Industry Track | 全双工语音数据处理 | [ACL Anthology](https://aclanthology.org/2026.acl-industry.18/) |
| P1 | All in One | arXiv:2604.12335 (2026) | 视频合成数据引擎 | [arXiv](https://arxiv.org/abs/2604.12335) |
| P1 | Qwen3.5-Omni Technical Report | arXiv:2604.15804 (2026) | 原生 omni 模型 | [arXiv](https://arxiv.org/abs/2604.15804) |
| P1 | WeMM-Video | arXiv:2611.26409 (2026) | 开源音视频模型 | [arXiv](https://arxiv.org/abs/2611.26409) |
| P2 | Breaking Multimodal LLM Safety via Video-Driven Prompting | CVPR 2026 | 视频安全红队（仅用于防御测试） | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Breaking_Multimodal_LLM_Safety_via_Video-Driven_Prompting_CVPR_2026_paper.html) |
| P2 | Uni-ViGU | arXiv:2604.08121 (2026) | 视频生成+理解统一 | [arXiv](https://arxiv.org/abs/2604.08121) |
| P2 | Archon | CVPR 2026 | 数字人多模态生成/理解 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/papers/Bao_Archon_A_Unified_Multimodal_Model_for_Holistic_Digital_Human_Generation_CVPR_2026_paper.pdf) |
| P2 | RSI survey | arXiv:2607.07663 (2026) | RSI 分类与证据边界 | [arXiv](https://arxiv.org/abs/2607.07663) |
| P2 | RSI-Env | arXiv:2611.01736 (2026) | Agent/模型-harness 闭环 | [arXiv](https://arxiv.org/abs/2611.01736) |

## 5. hands-on 百日计划：2026 年 12 月工作日阅读安排

**安排说明**：从今天 2026-12-01（周二）开始，12 月工作日共 23 天。每天指定 1 篇主读，部分日附 1 篇选读；如果当天时间有限，先完成主读并写阅读卡。主读组合优先业务直连工作，经典论文用来搭建方法谱系。预印本标明 arXiv，顶会发表版优先引用正式会议页。

| 日期 | 主读（至少一篇） | 选读 / 经典补充 | 当天要回答的问题 |
|---|---|---|---|
| 12/01 周二 | [IPS (ACL Industry 2026)](https://aclanthology.org/2026.acl-industry.89/) | [Filter-And-Refine (ACL Industry 2025)](https://aclanthology.org/2025.acl-industry.62/) | 通用语义能力与政策细节之间的 gap 如何被过程监督弥补？级联系统有哪些质量/成本权衡？ |
| 12/02 周三 | [社媒 AIGC 多模态检测 (ACL Industry 2026)](https://aclanthology.org/2026.acl-industry.15/) | [CLIP (2021)](https://arxiv.org/abs/2103.00020) | 开放集生成器漂移怎样影响检测？跨平台/持续数据策展怎样做？ |
| 12/03 周四 | [OutSafe-Bench (CVPR 2026)](https://www.computer.org/csdl/proceedings-article/cvprf/2026/475700b965/2kpUw9bkmE8) | [VideoSafetyBench (2025)](https://arxiv.org/abs/2505.16643) | benchmark 的覆盖、标注和聚合评测是否能代表生产审核？视频安全为何不同于图像安全？ |
| 12/04 周五 | [LLaVAShield (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_LLaVAShield_Safeguarding_Multimodal_Multi-Turn_Dialogues_in_Vision-Language_Models_CVPR_2026_paper.pdf) | [LLaVA (2023)](https://arxiv.org/abs/2304.08485) | 多轮上下文怎样改变安全判断？模型安全组件应该放在哪里？ |
| 12/07 周一 | [VideoReasonBench (ICLR 2026)](https://openreview.net/pdf?id=1Mblo6U8kp) | [Video-MME (2024)](https://arxiv.org/abs/2405.21075) | 长视频复杂推理的测量维度是什么？指标和任务是否贴近审核证据？ |
| 12/08 周二 | [EGAgent (arXiv 2026)](https://arxiv.org/abs/2601.18157) | [Video-LLaMA (2023)](https://arxiv.org/abs/2306.02858) | 场景图/记忆如何支持跨片段追踪？哪些状态适合在内容审核保留？ |
| 12/09 周三 | [VideoScout (arXiv 2026)](https://arxiv.org/abs/2609.15606) | [Video-LLaVA (2023)](https://arxiv.org/abs/2311.10122) | 主动观看策略怎样减少漏证据？RL 奖励怎样避免鼓励过度观看或臆测？ |
| 12/10 周四 | [VITAL / Thinking With Videos (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Thinking_With_Videos_Multimodal_Tool-Augmented_Reinforcement_Learning_for_Long_Video_CVPR_2026_paper.html) | [VideoAgent (ECCV 2024)](https://arxiv.org/abs/2403.11481) | 多模态工具增强何时优于直接塞入所有帧？如何约束工具调用预算？ |
| 12/11 周五 | [VideoXAgent Harness (arXiv 2026)](https://arxiv.org/abs/2609.12818) | [ReAct (2022)](https://arxiv.org/abs/2210.03629) | Agent 的证据提示、权限、终止和冲突处理怎样工程化？ |
| 12/14 周一 | [Speak While Watching (arXiv 2026)](https://arxiv.org/abs/2601.06843) | [StreamingLLM (2023)](https://arxiv.org/abs/2309.17453) | 视频输入与输出并行后，时延和准确率如何权衡？哪些安全判断应暂缓？ |
| 12/15 周二 | [Sommelier (ACL Industry 2026)](https://aclanthology.org/2026.acl-industry.18/) | [Whisper (2022)](https://arxiv.org/abs/2212.04356) | 说话人分离、重叠语音和 ASR hallucination 怎么污染审核证据？ |
| 12/16 周三 | [Qwen3.5-Omni Report (2026)](https://arxiv.org/abs/2604.15804) | [Qwen3-Omni (2025，背景)](https://arxiv.org/abs/2509.17765) | 原生 omni 模型的骨干/编码器/解码接口是什么？benchmark 结论哪些可迁移？ |
| 12/17 周四 | [WeMM-Video (arXiv 2026)](https://arxiv.org/abs/2611.26409) | [Gemini 3.1 Pro Model Card](https://deepmind.google/models/model-cards/gemini-3-1-pro/) | 开源与闭源在音视频能力、吞吐、透明度和部署成本上如何比较？ |
| 12/18 周五 | [VideoITG (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_VideoITG_Multimodal_Video_Understanding_with_Instructed_Temporal_Grounding_CVPR_2026_paper.html) | [Grounding DINO (2023)](https://arxiv.org/abs/2303.05499) | 时间定位和空间定位如何组成可审计证据？ |
| 12/21 周一 | [RLER (arXiv 2026)](https://arxiv.org/abs/2604.04379) | [GRPO (DeepSeekMath 2024)](https://arxiv.org/abs/2402.03300) | 可验证奖励、候选裁决和 rationale 透明度的边界在哪里？ |
| 12/22 周二 | [DyLaR (arXiv 2026)](https://arxiv.org/abs/2608.04124) | [Chain-of-Thought Prompting (2022)](https://arxiv.org/abs/2201.11903) | 为什么先定位证据、再决定是否推理可能比长 CoT 高效？ |
| 12/23 周三 | [All in One 合成数据管线 (arXiv 2026)](https://arxiv.org/abs/2604.12335) | [LLaVA 数据/指令调优论文 (2023)](https://arxiv.org/abs/2304.08485) | 合成视频监督能补哪些覆盖缺口？如何排查模板化和域偏移？ |
| 12/24 周四 | [StreamingTOM (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_StreamingTOM_Streaming_Token_Compression_for_Efficient_Video_Understanding_CVPR_2026_paper.html) | [LongVU (2024)](https://arxiv.org/abs/2406.16852) | 流式压缩在何处丢信息？怎样把显存收益和召回损失放在同一张图评估？ |
| 12/25 周五 | [HybridKV (ACL 2026)](https://aclanthology.org/2026.acl-long.594/) | [FlashAttention-2 (2023)](https://arxiv.org/abs/2307.08691) | MLLM 的视觉 token cache 与文本 cache 有何差异？哪些线上指标比“倍数”重要？ |
| 12/28 周一 | [Uni-ViGU (arXiv 2026)](https://arxiv.org/abs/2604.08121) | [Show-o (2024)](https://arxiv.org/abs/2408.12528) | 统一理解与生成的训练目标、token 空间及能力冲突是什么？治理端如何准备？ |
| 12/29 周二 | [RSI survey (arXiv 2026)](https://arxiv.org/abs/2607.07663) | [Self-Refine (2023)](https://arxiv.org/abs/2303.17651) | 有界自改进与强 RSI 的定义差异？评估器可信度如何限制闭环？ |
| 12/30 周三 | [RSI-Env (arXiv 2026)](https://arxiv.org/abs/2611.01736) | [SWE-bench (2024)](https://arxiv.org/abs/2310.06770) | Agent/harness 的迭代如何保持可复现、可回滚与独立验证？ |
| 12/31 周四 | [Google Harness Engineering (2026)](https://developers.googleblog.com/en/the-anatomy-of-harness-engineering-how-to-evaluate-iterate-and-guard-ai-coding-agents/) | [ACL 2026 Industry Track Overview](https://aclanthology.org/2026.acl-industry.1/) | 将本月所学汇总为团队系统图：收益证据、失败模式、下一季度实验假设是什么？ |

> **节奏建议**：每篇阅读卡只写 6 项：问题/输入输出；核心方法；数据和标签；关键指标与比较对象；失败案例/适用边界；对审核业务的一个可检验实验。每周五花 20 分钟把卡片落到海报图中，而不是等月末回忆。

## 6. 长版海报式知识框架与周期 Review

建议维护一张横向 A0/A1 长版“多模态内容治理系统地图”，按 **生命周期阶段为横轴，研究方向为纵轴**；每张阅读卡只落到一个主格子，并用交叉引用标记副作用。

| 生命周期阶段 ↓ / 研究方向 → | 表征/模型 | 数据与标注 | 训练/对齐 | 推理/服务 | 评测/治理 |
|---|---|---|---|---|---|
| 原生多模态 | 编码器、融合、MoE、共享表征 | 对齐的音视频文本 | 预训练、SFT、跨模态对齐 | 模态接口、量化 | 模态间能力差异 |
| 视频时序 | 长上下文、记忆、事件图 | 时间戳、片段、主体标签 | 时序/定位监督 | 抽帧、主动回看、缓存 | 时间 IoU、漏帧审计 |
| 音频/流式 | ASR、diarization、在线AV | 重叠语音、方言、音画同步 | 流式/增量训练 | 首判延迟、迟滞、并行流水 | 延迟-召回曲线 |
| 安全审核 | 任务模型、策略模型 | 风险本体、申诉/新梗 | 过程监督、弃权校准 | 级联路由、人审队列 | 误杀、漏检、跨域红队 |
| 多模态推理/RL | Agent、工具、记忆 | 轨迹与独立真值 | 可验证奖励、偏好 | 有预算的证据搜索 | 证据忠实度、停止质量 |
| 生成/Agent | 统一理解生成、AIGC 检测 | 伪造/合成谱系 | 安全对齐/蒸馏 | 沙箱与 allowlist | 溯源、滥用与安全评估 |
| 数据/系统/RSI | 专家模型+MLLM+路由器 | 合规闭环、版本控制 | 蒸馏/增量更新 | token/KV 优化、服务成本 | harness、影子、回滚 |

### 每周与每月 Review 模板

- **每周**：哪些方法在团队业务数据上可能有效？需要何种内部样本？最大的证据缺口是什么？
- **每月**：画一张端到端数据流；选一个真实失败案例标明数据、模型、策略、阈值、人审哪个环节造成；提出一个有对照组的实验。
- **每 25 天**：回看论文卡片，合并重复技术路线；检查观点是否被线上指标推翻；把待验证方向分为“继续读 / 小实验 / 暂缓”。
- **百日结项**：交付知识地图 v1、可复现评测集说明、2–3 个实验结果、模型选型记录和下一阶段路线图。

## 7. 结论

近一年多模态技术进展为内容治理提供了更强的音视频语义理解、长时序取证和按需推理能力，但公开论文仍无法替代本平台政策、数据与线上成本验证。建议把研究重心落在三个闭环：**策略可操作化和过程监督、带时间戳的跨模态证据获取、可审计的分层推理与持续评测**。落地顺序上，先改进离线评测和证据结构，再做影子验证与小流量灰度；高影响处置继续由独立规则/人审决策，Agent/RSI 仅在可回滚、可验证边界内协助。

---

## 参考来源与核验说明

顶会 track 与日程链接以官方会议网站为准；正式论文以 ACL Anthology、CVF Open Access、OpenReview proceedings/论文页为准；arXiv 条目代表预印本版本；技术博客/模型卡仅作为厂商自述。网页索引在 2026 年会议页面上可能滚动更新，使用时应核对最新版、论文状态和具体版本。对于所有报告指标，团队应在相同样本、预处理、模型调用参数和硬件条件下独立复测。
