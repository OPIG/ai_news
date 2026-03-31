# AI 技术周报 | 2026.03.24 — 2026.03.31

> 面向研发人员的 AI 领域一周要闻精选，约 20 分钟阅读。

---

## 目录

1. [本周重点](#本周重点)
2. [大模型与研究进展](#大模型与研究进展)
3. [Cursor Changelog](#cursor-changelog)
4. [编程模型能力榜单与费率](#编程模型能力榜单与费率)
5. [AI Agent 与工具链](#ai-agent-与工具链)
6. [AI 安全与对齐](#ai-安全与对齐)
7. [AI 基础设施](#ai-基础设施)
8. [开源与开发者生态](#开源与开发者生态)
9. [Anthropic 动态](#anthropic-动态)
10. [行业与法规](#行业与法规)

---

## 本周重点

| 事件 | 一句话摘要 |
|------|-----------|
| OpenAI 关闭 Sora 社交应用 | 内容审核失控、下载量暴跌，Sora 短视频 App 正式下线 |
| Cursor 发布 Composer 2 | 基于 Kimi 2.5 微调的前沿编程模型，引发关于透明度的讨论 |
| Cursor 支持自托管 Cloud Agent | 代码与密钥完全留在用户自有网络 |
| Anthropic 获得法院初步禁令 | 暂时阻止五角大楼"供应链风险"标签执行 |
| Google 发布 Lyria 3 Pro | AI 音乐生成升级至 3 分钟完整曲目 |
| Nvidia GTC 2026 重磅发布 | NemoClaw 企业 Agent 平台、DLSS 5、Space-1 太空计算模块 |
| Arena.ai 代码榜单更新 | Claude Opus 4.6 以 1549 分登顶编程榜 |

---

## 大模型与研究进展

### Google 发布 Lyria 3 Pro — AI 音乐生成进入"完整歌曲"时代

Google 发布音乐生成模型 Lyria 3 Pro，支持生成最长 3 分钟的完整曲目（前代限制 30 秒）。新模型理解歌曲结构（前奏/主歌/副歌/桥段），可通过 Prompt 指定。所有产出音频以 SynthID 水印标记。已在 Gemini App（付费订阅用户）、Google Vids、ProducerAI 以及企业端 Vertex AI / Gemini API / AI Studio 上线。

- 来源：[TechCrunch — Google launches Lyria 3 Pro](https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/)

### Google 发布 Gemini 3.1 Flash-Lite — 最快最便宜的 Gemini

定价 $0.25/M input、$1.50/M output tokens，首 token 响应速度较 Gemini 2.5 Flash 快 2.5x，输出速度快 45%。支持可调 "thinking levels"，让开发者在成本和推理深度之间灵活权衡。Arena.ai 综合评分 1432。

- 来源：[Google Blog — Gemini 3.1 Flash-Lite](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-lite/)

### OpenAI 发布 GPT-5.3 Instant

GPT-5.3 Instant 已在 ChatGPT 上线，提升对话响应速度。

- 来源：[OpenAI — GPT-5.3 Instant](https://openai.com/index/gpt-5-3-instant/)

### OpenAI 部署 GPT-5.4 Thinking 监控内部编程 Agent 对齐问题

OpenAI 将 GPT-5.4 Thinking 用于实时监控内部编程 Agent 的 misalignment 行为，是大模型自监督的落地实践。

- 来源：[OpenAI — How we monitor internal coding agents misalignment](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)

### Google 发布 TurboQuant — 极端压缩下的高效推理

TurboQuant 是一套新的 LLM 与向量搜索模型极端压缩方案，在大幅压缩模型体积的同时保持最小性能损失。

- 来源：[Google Research — TurboQuant](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)

### Suno 发布 v5.5 — 更具表现力的 AI 音乐生成

Suno v5.5 版本更新，提供更具表现力和个性化的 AI 音乐创作工具。

- 来源：[Suno Twitter 公告](https://x.com/suno/status/2037244702693445878)

### Mamba-3 宣称超越 Transformer 架构

开源 Mamba-3 架构声称在更低延迟下实现对 Transformer 的精度超越。

- 来源：[VentureBeat — Open-source Mamba-3 arrives](https://venturebeat.com/technology/open-source-mamba-3-arrives-to-surpass-transformer-architecture-with-nearly)

### OpenAI 研究：推理模型的 Chain-of-Thought 可控性

OpenAI 发现推理模型无法完全控制自身思考过程——并认为这是特性而非缺陷。

- 来源：[OpenAI — Reasoning models chain of thought controllability](https://openai.com/index/reasoning-models-chain-of-thought-controllability/)

### 多模态行为树生成：小型视觉语言模型用于机器人任务规划

将视觉与语言理解相结合，帮助机器人在真实场景中高效解释和执行任务。

- 来源：[arxiv.org — Multimodal Behavior Tree Generation](https://arxiv.org/html/2603.06084v1)

### AutoTraces：基于多模态 LLM 的自回归轨迹预测

利用多模态 LLM 处理自回归轨迹预测任务。

- 来源：[arxiv.org — AutoTraces](https://arxiv.org/abs/2603.07989)

---

## Cursor Changelog

> 来源：[cursor.com/changelog](https://cursor.com/changelog)

### 2026-03-25 | 自托管 Cloud Agent

Cursor 现支持 **Self-Hosted Cloud Agents**：代码、构建产物与密钥完全保留在用户自有网络中，Agent 在本地执行工具调用。功能与 Cursor 托管的 Cloud Agent 一致，包括隔离 VM、完整开发环境、多模型编排、插件支持等。在 Cursor Dashboard 中启用即可使用。

- 详情：[cursor.com/blog/self-hosted-cloud-agents](https://cursor.com/blog/self-hosted-cloud-agents)

### 2026-03-19 | Composer 2 发布

**Composer 2** 上线，在挑战性编程任务上表现前沿。定价：

| 模式 | Input | Output |
|------|-------|--------|
| Standard | $0.50/M tokens | $2.50/M tokens |
| Fast（默认） | $1.50/M tokens | $7.50/M tokens |

**争议**：用户发现 Composer 2 基于中国 Moonshot AI 的 Kimi 2.5 构建，Cursor VP Lee Robinson 承认约 25% 算力来自 Kimi，其余为 Cursor 自有训练。Moonshot 确认为商业授权合作。联合创始人 Aman Sanger 表示"未在博客中提及 Kimi 基座是失误"。

- 来源：[cursor.com/blog/composer-2](https://cursor.com/blog/composer-2)
- 报道：[TechCrunch — Cursor admits its new coding model was built on top of Moonshot AI's Kimi](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

### 2026-03-11 | 30+ 新插件上线

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等 30+ 合作伙伴插件，多数包含 MCP，Cloud Agent 可在手动或 Automation 触发时使用。

- 详情：[cursor.com/blog/new-plugins](https://cursor.com/blog/new-plugins)

### 2026-03-05 | Automations 发布

支持基于 Cron 调度或 Slack / Linear / GitHub / PagerDuty / Webhook 事件触发的 **Always-On Agent**。Agent 运行在云端沙箱中，可使用已配置的 MCP 与模型，并具备跨运行持久化的 Memory 工具。

- 详情：[cursor.com/blog/automations](https://cursor.com/blog/automations)

### 2026-03-04 | JetBrains IDE 支持

通过 **Agent Client Protocol (ACP)**，Cursor 现已可在 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE 中使用。

- 详情：[cursor.com/blog/jetbrains-acp](https://cursor.com/blog/jetbrains-acp)

---

## 编程模型能力榜单与费率

### Arena.ai 代码榜单（截至 2026-03-26，57 个模型，214,231 票）

> 来源：[arena.ai/leaderboard/code](https://arena.ai/leaderboard/code)

| 排名 | 模型 | 厂商 | Elo 评分 |
|------|------|------|---------|
| 1 | Claude Opus 4.6 | Anthropic | 1549 |
| 2 | Claude Opus 4.6 Thinking | Anthropic | 1545 |
| 3 | Claude Sonnet 4.6 | Anthropic | 1523 |
| 4 | Claude Opus 4.5 Thinking 32k | Anthropic | 1491 |
| 5 | Claude Opus 4.5 | Anthropic | 1465 |
| 6 | GPT-5.4-high | OpenAI | 1457 |
| 7 | Gemini-3.1-pro-preview | Google | 1455 |
| 8 | GLM-5 | Z.ai | 1445 |

**开源模型排行**：GLM-5 (MIT, 1447) > GLM-4.7 (1439) > Kimi-K2.5-Thinking (1433)

### Vellum 编程 LLM 榜单（截至 2026-03-23）

> 来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)

#### Live CodeBench（竞赛编程）

| 模型 | 得分 |
|------|------|
| Kimi K2 Thinking | 83.1% |
| Gemini 3 Pro | 79.7% |
| Grok 3 [Beta] | 79.4% |
| Claude Opus 4.6 | 76.0% |
| OpenAI o3-mini | 74.1% |

#### SWE-Bench Verified（Agent 工程能力）

| 模型 | 得分 |
|------|------|
| Claude Sonnet 4.5 | 82.0% |
| Claude Opus 4.5 | 80.9% |
| Claude Opus 4.6 | 80.8% |
| GPT 5.2 | 80.0% |
| Claude Sonnet 4.6 | 79.6% |

#### Tool Use — BFCL（函数调用准确度）

| 模型 | 得分 |
|------|------|
| GPT-4.5 | 69.9% |
| OpenAI o3-mini | 65.1% |
| Qwen2.5-VL-32B | 62.8% |
| Gemma 3 27b | 59.1% |
| DeepSeek V3 0324 | 58.5% |

### 主流模型费率速查

| 模型 | 上下文 | Input $/M tokens | Output $/M tokens | 速度 (t/s) |
|------|--------|-------------------|--------------------|-----------|
| Claude Opus 4.6 | 200K | $5 | $25 | 67 |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 |
| GPT 5.2 | 400K | $1.50 | $14 | 92 |
| OpenAI o3-mini | 200K | $1.10 | $4.40 | 214 |
| Gemini 3 Pro | 10M | $2 | $12 | 128 |
| Gemini 2.5 Pro | 1M | $1.25 | $10 | 191 |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 |
| Llama 4 Maverick | 10M | $0.20 | $0.60 | 126 |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 |
| Gemma 3 27b | 128K | $0.07 | $0.07 | 59 |

---

## AI Agent 与工具链

### Nvidia 发布 NemoClaw — 企业级 AI Agent 平台

GTC 2026 上，Jensen Huang 宣布 NemoClaw——基于 OpenClaw 的企业级 AI Agent 平台，一行命令即可部署安全可控的 Agent，支持任意编程 Agent 与开源模型（包括 NemoTron）。平台硬件无关，集成 NeMo 套件。当前为 Alpha 阶段。

- 来源：[TechCrunch — Nvidia's NemoClaw](https://techcrunch.com/2026/03/16/nvidias-version-of-openclaw-could-solve-its-biggest-problem-security/)

### Ai2 发布 MolmoWeb — 开源 Web 浏览 Agent

Allen AI (Ai2) 发布 MolmoWeb，基于数千个人类浏览任务训练的开放权重 Web Agent。

- 来源：[VentureBeat — Ai2 releases MolmoWeb](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task)

### Anthropic 发布 Dispatch — Claude 后台任务执行

Dispatch 是研究预览功能，让 Claude 在后台跨应用执行任务。

- 来源：[Felix Rieseberg Twitter](https://x.com/felixrieseberg/status/2034005731457044577)

### Microsoft Agent Framework 更新：Python SDK Code Skills + Script Execution + Approval

Agent Skills 新增纯代码定义能力，支持脚本执行与审批流程。

- 来源：[Microsoft DevBlogs — Agent Skills Update](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

### CodeRabbit 推出 Plan — Agent 执行前对齐意图

CodeRabbit 新增 Plan 层，在编程 Agent 开始执行前先对齐开发者意图，减少返工。

- 来源：[CodeRabbit Blog — Meet CodeRabbit Plan](https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework)

### Google 推出 Stitch — AI 原生设计画布

Google Labs 的 Stitch 进化为全 AI 原生设计画布：自然语言生成高保真 UI，支持 Agent Manager 多方向并行迭代，URL 提取设计系统并通过 DESIGN.md 导出，实时语音交互。

- 来源：[Google Blog — Stitch AI UI Design](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)

### Andrej Karpathy 开源 Autoresearch

可自动在一夜之间运行数百个 AI 实验的开源系统。

- 来源：[VentureBeat — Karpathy's Autoresearch](https://venturebeat.com/technology/andrej-karpathys-new-open-source-autoresearch-lets-you-run-hundreds-of-ai)

### OpenAI 收购 Promptfoo — 强化 Agent 安全

Promptfoo 专注 LLM 红队测试与安全漏洞检测，将集成至 OpenAI Frontier 企业平台，提供自动化红队测试、Agent 工作流安全评估和风险合规监控。

- 来源：[CNBC — OpenAI acquires Promptfoo](https://www.cnbc.com/2026/03/09/open-ai-cybersecurity-promptfoo-ai-agents.html)

---

## AI 安全与对齐

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全初创 CodeWall 的红队实验中，自主 AI Agent 在 2 小时内获取了 McKinsey 内部聊天平台的完整读写权限，暴露了数千万条聊天记录和数十万份明文敏感文件。测试为授权白帽行为，漏洞已被修补，但凸显了 AI Agent 以机器速度自动化攻击其他 AI 系统的安全威胁。

- 来源：[CyberNews — AI agent cracked McKinsey chatbot](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

### AI 翻译正在向 Wikipedia 注入幻觉

非营利组织 OKA 使用 ChatGPT/Gemini/Grok 批量翻译 Wikipedia 文章，编辑发现引用错误、凭空出现的段落和格式损坏。Wikipedia 已实施新限制：6 个月内累积 4 次验证警告即封禁。

- 来源：[404 Media — AI translations are adding hallucinations to Wikipedia](https://www.404media.co/ai-translations-are-adding-hallucinations-to-wikipedia-articles/)

### Reddit 开始人工验证以对抗 AI Bot

Reddit CEO Steve Huffman 宣布将对"自动化"或"可疑行为"账户要求人工验证（指纹扫描或第三方 ID），无法验证的账户可能受限。

- 来源：[The Verge — Reddit human verification](https://www.theverge.com/tech/900363/reddit-human-verification-bots-crackdown)

### Cloudflare CEO 预测：Bot 流量 2027 年将超过人类流量

Cloudflare CEO Matthew Prince 在 SXSW 预测，AI Agent 流量将于 2027 年超过人类流量。当人类搜索相机访问 5 个网站时，AI Agent 可能访问 5000 个。

- 来源：[TechCrunch — Bot traffic will exceed human traffic by 2027](https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/)

---

## AI 基础设施

### Nvidia GTC 2026 亮点汇总

- **DLSS 5**：使用生成式 AI 进行实时神经渲染，秋季上线，Huang 称其为 2018 年实时光追以来最大图形飞跃
- **Space-1**：Vera Rubin 模块，AI 算力为 H100 的 25 倍，面向轨道数据中心
- **AI 芯片需求预测**：Huang 估计 2027 年 AI 芯片需求将达 $1 万亿，较此前预估翻倍

- 来源：[Deeper Insights — Nvidia GTC 2026 Highlights](https://deeperinsights.com/ai-blog/nvidia-gtc-2026-highlights/)

### Musk 宣布 Terafab 芯片工厂计划

Elon Musk 宣布在德克萨斯州奥斯汀建造 "Terafab" 芯片工厂，由 Tesla 和 SpaceX 联合运营，目标支持地球 200GW 和太空 1TW 计算能力。但 Bloomberg 指出 Musk "没有半导体生产背景，且有过度承诺的历史"。

- 来源：[The Verge — Musk Terafab chip plant](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant)

### Meta 与 Nebius 签署 $270 亿 AI 基础设施协议

5 年期合同，Nebius 提供 $120 亿专用容量 + 最高 $150 亿额外计算。Nebius 此前已与 Microsoft 达成 $194 亿协议，并获 Nvidia $20 亿投资。

- 来源：[CNBC — Meta Nebius AI infrastructure](https://www.cnbc.com/2026/03/16/meta-nebius-ai-infrastructure.html)

### Mistral AI 推出 Forge — 企业私有数据模型训练平台

- 来源：[Mistral AI — Forge](https://mistral.ai/news/forge)

---

## 开源与开发者生态

### 语义搜索引擎实战教程

使用 Python + Sentence Transformers 构建基于 LLM Embedding 的语义搜索引擎，覆盖向量生成与最近邻检索，是 RAG 系统的实用基础。

- 来源：[Machine Learning Mastery — Build Semantic Search with LLM Embeddings](https://machinelearningmastery.com/build-semantic-search-with-llm-embeddings/)

### RAG 还有必要吗？长上下文 vs RAG 的选择指南

Martin Keen 讨论 RAG 与长上下文窗口在 LLM 工作流中的差异，分析向量数据库、语义搜索与 Embedding 模型对 AI 性能的影响。

- 来源：[YouTube — Is RAG Still Needed?](https://www.youtube.com/watch?v=UabBYexBD4k)

### LangSmith 支持多模态 Evaluator

LangSmith 新增多模态 Evaluator UI 支持，可评估含附件和 base64 多模态内容的交互，支持在线与离线工作流灵活映射。

- 来源：[YouTube — Multimodal Evaluators in LangSmith](https://www.youtube.com/watch?v=QZjjVMhjEcY)

### Midjourney V8 Alpha 测试启动

Midjourney 最快的图像模型 V8 开始 Alpha 测试，改进了控制功能。

- 来源：[Midjourney — V8 Alpha](https://alpha.midjourney.com/updates/v8-alpha)

### Google Gemini 支持导入其他 AI 助手记忆与聊天记录

Gemini 新增功能，允许用户从其他 AI 助手导入记忆和历史对话。

- 来源：[Google Blog — Switch to Gemini App](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/)

---

## Anthropic 动态

### Anthropic 获得法院初步禁令，暂缓五角大楼"供应链风险"标签

Anthropic 在与 Trump 政府的法律纠纷中获得法院禁令。此前，五角大楼将 Anthropic 列为"供应链风险"（通常仅用于外国对手），Anthropic 称此举"史无前例且违法"，并于 3 月 9 日提起两项联邦诉讼。OpenAI、Google、Microsoft 员工均提交支持 Anthropic 的法庭之友意见书。

- 来源：[WSJ — Anthropic wins injunction](https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351)
- 背景：[TechCrunch — DOD says Anthropic poses unacceptable risk](https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/)
- 行业响应：[TechCrunch — Tech workers urge DOD to withdraw Anthropic label](https://techcrunch.com/2026/03/02/tech-workers-urge-dod-congress-to-withdraw-anthropic-label-as-a-supply-chain-risk/)

### Claude 登顶 App Store

在拒绝五角大楼后，Claude 日注册量连破纪录，免费用户较 1 月增长 60%+，付费用户今年翻倍。同期 ChatGPT 卸载量飙升 295%。Anthropic 营收 run rate 接近 $200 亿。

- 来源：[TechCrunch — Claude rises to No.1 in App Store](https://techcrunch.com/2026/03/01/anthropics-claude-rises-to-no-2-in-the-app-store-following-pentagon-dispute/)
- 补充：[Bloomberg — Anthropic nears $20B revenue run rate](https://www.bloomberg.com/news/articles/2026-03-03/anthropic-nears-20-billion-revenue-run-rate-amid-pentagon-feud)

### Anthropic 内部 CMS 泄露

Anthropic 内部 CMS 数据泄露，暴露了未发布模型的细节和 CEO 活动相关安全信息。

- 来源：[Fortune — Anthropic leaked unreleased model](https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/)

### Anthropic 投资 $1 亿成立 Claude Partner Network

- 来源：[Anthropic — Claude Partner Network](https://www.anthropic.com/news/claude-partner-network)

### Anthropic 成立 The Anthropic Institute

旨在应对 AI 将给社会带来的挑战。

- 来源：[Anthropic — The Anthropic Institute](https://www.anthropic.com/news/the-anthropic-institute)

### Anthropic 与 Mozilla 合作改进 Firefox 安全

- 来源：[Anthropic — Mozilla Firefox Security](https://www.anthropic.com/news/mozilla-firefox-security)

### Anthropic 收购 Vercept 强化 Claude Computer Use

- 来源：[Anthropic — Acquires Vercept](https://www.anthropic.com/news/acquires-vercept)

### 81,000 人的 AI 使用调查

Claude.ai 用户参与的迄今最大规模多语言定性研究：用户如何使用 AI、梦想 AI 能实现什么、以及对 AI 的担忧。

- 来源：[Anthropic — What 81,000 people want from AI](https://www.anthropic.com/81k-interviews)

---

## 行业与法规

### OpenAI 关闭 Sora 短视频社交 App

Sora（基于 AI 视频生成器的 TikTok 风格社交 App）正式下线。内容审核失控：未经授权的名人深度伪造、版权角色泛滥。高峰 11 月下载 330 万，2 月跌至 110 万。迪士尼据报已撤回 $10 亿投资和角色授权。底层 Sora 2 模型仍可通过 ChatGPT 付费墙访问。

- 来源：[Sora Official Twitter](https://x.com/soraofficialapp/status/2036532795984715896)
- 补充：[The Hollywood Reporter — OpenAI shutting down Sora](https://www.hollywoodreporter.com/business/digital/openai-shutting-down-sora-ai-video-app-1236546187/)

### Meta 裁员数百人，全力转向 AI

裁员涉及 Reality Labs、Facebook、招聘、销售和全球运营。Meta 计划到 2028 年投资 $6000 亿用于数据中心基础设施。Zuckerberg 本人已使用 AI Agent 进行内部信息收集。

- 来源：[Inc — Meta layoffs as AI reshapes workforce](https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/91322141)

### Meta 收购 AI Agent 社交网络 Moltbook

Meta 收购 Moltbook（AI Agent 社交平台），创始人加入 Meta AI 部门。Moltbook 随后更新规则，要求 Agent 验证身份并与人类所有者绑定。

- 来源：[TechCrunch — Meta acquired Moltbook](https://techcrunch.com/2026/03/10/meta-acquired-moltbook-the-ai-agent-social-network-that-went-viral-because-of-fake-posts/)

### Zuckerberg、Huang 等加入 Trump 新科技顾问委员会

Meta CEO Zuckerberg、Nvidia CEO Huang、Oracle 主席 Ellison、Google 联合创始人 Brin 加入 PCAST，为 AI 政策、经济、教育和国家安全提供咨询。

- 来源：[The Verge — Trump tech panel](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang)

### David Sacks 卸任白宫 AI/Crypto 沙皇

David Sacks 离开白宫 AI 和加密货币沙皇职位，转入 Trump 科技顾问委员会。

- 来源：[The Verge — David Sacks out as AI crypto czar](https://www.theverge.com/policy/902140/david-sacks-out-ai-crypto-czar)

### Britannica / Merriam-Webster 起诉 OpenAI 大规模版权侵权

指控 OpenAI 爬取近 10 万篇文章用于训练，生成输出含逐字复制内容，且在 RAG 流程中使用其内容。同时指控违反商标法——ChatGPT 生成幻觉内容并错误归因于 Britannica。

- 来源：[TechCrunch — Merriam-Webster OpenAI lawsuit](https://techcrunch.com/2026/03/16/merriam-webster-openai-encyclopedia-brittanica-lawsuit/)

### 最高法院拒绝审理 AI 生成艺术版权案

维持下级法院裁定：纯 AI 生成作品不受版权保护，"人类作者身份"仍为版权的基石要求。

- 来源：[The Verge — Supreme Court AI art copyright](https://www.theverge.com/policy/887678/supreme-court-ai-art-copyright)

### OpenAI Foundation 将投资至少 $10 亿

用于科学、就业和 AI 韧性项目。

- 来源：[OpenAI — Update on the OpenAI Foundation](https://openai.com/index/update-on-the-openai-foundation/)

### Qualcomm & Neura Robotics 合作构建物理 AI

Neura 将使用 Qualcomm Dragonwing Robotics IQ10 处理器，双方将开发标准化架构并通过 Neuraverse 平台训练、仿真和管理机器人舰队。

- 来源：[TechCrunch — Qualcomm partnership with Neura Robotics](https://techcrunch.com/2026/03/09/qualcomms-partnership-with-neura-robotics-is-just-the-beginning/)

---

## 值得关注的开发者工具

| 工具 | 简介 | 链接 |
|------|------|------|
| Google Stitch | AI 原生设计画布，自然语言生成 UI | [stitch](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/) |
| Pencil | IDE 内 Agent 驱动设计画布，直出 React/HTML/CSS | [pencil.dev](https://www.pencil.dev/) |
| Lovable | 平台扩展至文件分析与多模态内容生成 | [lovable.dev](https://lovable.dev/blog/go-beyond-building-full-stack-apps-with-lovable) |
| InsForge | AI 原生后端平台，Agent 通过 MCP 自主构建/部署 | [insforge.dev](https://insforge.dev/) |
| Fusedash | 自然语言生成交互式 KPI Dashboard | [fusedash.ai](https://fusedash.ai/) |
| RepoClip | 分析代码仓库自动生成 Demo 视频 | [repoclip.io](https://repoclip.io/) |

---

*本周报由 AI 自动从多个信息源整合生成，仅供研发人员参考。如有链接失效或内容错误请反馈。*

*信息源：[AI-Weekly.ai](https://ai-weekly.ai/category/newsletter/) · [Global AI Community](https://globalai.community/weekly/141/) · [Future Tools](https://futuretools.beehiiv.com/) · [HyperAI](https://hyper.ai/en/news) · [Cursor Changelog](https://cursor.com/changelog) · [Vellum](https://vellum.ai/best-llm-for-coding) · [Arena.ai](https://arena.ai/leaderboard/code) · [Anthropic Newsroom](https://www.anthropic.com/news)*
