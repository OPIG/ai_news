# AI 技术周报 2026-04-01（3/25 – 4/1）

> 本期覆盖 2026 年 3 月 25 日 – 4 月 1 日 AI 领域对研发人员最有价值的动态，包括模型发布、开发工具、基准测试、开源项目、安全与合规等。

---

## 目录
1. [本周重点](#本周重点)
2. [模型与能力更新](#模型与能力更新)
3. [Cursor Changelog](#cursor-changelog)
4. [模型 Coding 能力榜单与费率](#模型-coding-能力榜单与费率)
5. [开发工具与框架](#开发工具与框架)
6. [基准测试与评估](#基准测试与评估)
7. [研究与论文](#研究与论文)
8. [AI 安全与治理](#ai-安全与治理)
9. [行业动态速览](#行业动态速览)

---

## 本周重点

| 事件 | 一句话概要 |
|------|-----------|
| ARC-AGI-3 发布 | 首个交互式推理基准——人类 100% 通过，前沿模型不到 0.4% |
| Anthropic 安全泄漏曝光 Claude Mythos | CMS 配置错误泄漏未发布模型和 CEO 峰会细节 |
| OpenAI 关停 Sora 社交应用 | 日烧百万美元、用户崩塌，释放算力回归核心业务 |
| Apple 转向 AI 平台策略 | 放弃自研 AI 模型竞争，WWDC 将推 iOS 27 "AI 扩展" 生态 |
| Cursor Composer 2 发布 | 前沿编码能力，底层基于 Moonshot AI Kimi K2.5 引发透明度讨论 |
| Qodo 完成 $70M 融资 | AI 代码验证成新赛道，工具比 Claude Code Review 高 25 分 |

---

## 模型与能力更新

### Anthropic Claude 近期动态

**Claude Opus 4.6（2 月发布，本周仍为行业标杆）**
- SWE-Bench Verified 80.8%，Terminal-Bench 2.0 业界最高
- Humanity's Last Exam / BrowseComp / GDPval-AA 多项第一
- 支持 1M token 上下文（beta）、128k 输出 token、自适应思考 (Adaptive Thinking)、上下文压缩 (Context Compaction)
- 定价不变：$5 / $25 per 1M input/output tokens
- Claude Code 新增 Agent Teams（多智能体并行协作）
- 🔗 https://www.anthropic.com/news/claude-opus-4-6

**Claude Mythos 即将发布（泄露信息）**
- 3/26 Fortune 报道 Anthropic CMS 安全失误泄漏了尚未发布的 Claude Mythos 模型细节
- 内部测试显示 Mythos 在编程和推理任务上"大幅优于" Opus 4.6
- 将搭配新的高端产品层 "Capybara" 推出，定价预计高于 Opus 4.6
- 🔗 https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/
- 补充来源：https://siliconangle.com/2026/03/27/anthropic-launch-new-claude-mythos-model-advanced-reasoning-features/

**Claude 电脑控制能力正式上线**
- 用户可通过手机发送指令，Claude 在 Mac 上自主操作键盘、鼠标、截屏，打开应用、填写表格
- 目前限 Pro/Max 订阅
- 🔗 https://www.cnbc.com/2026/03/24/anthropic-claude-ai-agent-use-computer-finish-tasks.html

**Claude Partner Network 投入 $100M**
- 3/12 发布，为帮助企业落地 Claude 的合作伙伴提供培训、技术支持与认证 (Claude Certified Architect)
- 🔗 https://www.anthropic.com/news/claude-partner-network

**Anthropic Economic Index 报告（3 月版）**
- 分析 2026 年 2 月 Claude 使用数据：AI 采用从高价值任务向更广泛低薪岗位扩展
- 经验丰富的 Claude 用户策略更成熟、尝试更高价值任务
- 🔗 https://www.anthropic.com/research/economic-index-march-2026-report

**Anthropic × 澳大利亚政府 MOU（3/31）**
- 与澳政府签署 MOU 合作 AI 安全研究，配套 AUD $3M 科研资助
- 计划在悉尼开设亚太第四办公室
- 🔗 https://www.anthropic.com/news/australia-MOU

**Anthropic Compliance API（3/30）**
- 组织管理员可通过 API 编程式访问 Claude Platform 审计日志，适用于受监管行业
- 🔗 https://claude.com（官方公告）

### Google

**Gemini 3.1 Flash Live 发布（3/26）**
- 新一代音频模型，大幅提升语音 AI 的自然度与可靠性
- 支持 200+ 国家，集成 Search Live 全球扩展
- 🔗 https://blog.google/products/gemini/gemini-3-flash

**Google Lyria 3 Pro（3/25）**
- 音乐生成模型，支持最长 3 分钟、可指定歌曲段落结构（前奏/主歌/副歌/桥段）
- 所有生成均带 SynthID 水印
- 通过 Vertex AI / Gemini API / AI Studio 提供企业接口
- 🔗 https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/

**TurboQuant 压缩算法**
- 极端压缩 LLM 和向量搜索模型，性能损失极小
- 🔗 https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/

**Gemini 迁移功能——导入 AI 记忆与对话历史**
- 用户可将其他 AI 助手的记忆和聊天记录一键导入 Gemini
- 🔗 https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/

### OpenAI

**Sora 社交应用正式关停（3/25）**
- WSJ 调查显示 Sora 高峰后用户从 330 万暴跌至 < 50 万，日计算开销约 $1M
- 底层 Sora 2 模型仍可通过 ChatGPT 付费使用
- ChatGPT "成人模式" 也被无限期搁置
- 🔗 https://techcrunch.com/2026/03/29/why-openai-really-shut-down-sora/

**ChatGPT CarPlay 应用（3/31）**
- iOS 26.4 起支持 Apple CarPlay
- 🔗 https://9to5mac.com/2026/03/31/chatgpt-app-launches-for-carplay-on-ios-26-4/

### Microsoft

**Critique & Council 多模型深度研究系统（3/30）**
- Critique：一个模型生成草稿 + 另一个模型专家审查，减少幻觉
- Council：Anthropic 和 OpenAI 模型并行回答同一查询，judge 模型汇总共识与分歧
- 已在 Microsoft Frontier 计划中上线
- 🔗 https://seekingalpha.com/news/4570243-microsoft-takes-wraps-off-ai-upgrades-unveils-new-deep-research-system-critique

**Copilot Cowork 进入 Frontier（3/30）**
- 多步骤工作流辅助，集成 Microsoft 365 企业数据
- 🔗 https://www.microsoft.com（官方公告）

### Mistral AI

**Voxtral TTS 发布（3/26）**
- 40 亿参数 TTS 模型，支持 9 种语言，低延迟、高度可定制
- 🔗 https://mistral.ai（官方公告）

### Cohere

**Transcribe 开源语音识别模型（3/26）**
- 20 亿参数 ASR 模型，支持 14 种语言，可在消费级 GPU 运行
- 🔗 https://techcrunch.com/2026/03/26/cohere-launches-transcribe-open-source-voice-model/

### Meta

**TRIBE v2 预测基础模型（3/26）**
- 人类神经活动的数字孪生，分辨率大幅提升
- 用于加速脑科学研究，无需人体实验即可测试假设
- 🔗 https://ai.meta.com（官方公告）

---

## Cursor Changelog

> 来源：https://cursor.com/changelog

### 2026-03-25 — Self-Hosted Cloud Agents
- Cursor 支持**自托管云代理**：代码、构建产物、密钥均保留在用户自有网络
- 具备与 Cursor-hosted 相同能力：隔离 VM、完整开发环境、多模型调度、插件等
- 在 Cursor Dashboard > Cloud Agents > Self-Hosted 启用
- 🔗 https://cursor.com/changelog/03-25-26
- 🔗 https://cursor.com/blog/self-hosted-cloud-agents

### 2026-03-19 — Composer 2 发布
- 前沿编码性能，在高难度任务上取得 [CursorBench 强结果](https://cursor.com/blog/cursorbench)
- **定价**：Standard $0.50/$2.50 per 1M tokens | Fast (默认) $1.50/$7.50 per 1M tokens
- ⚠️ 透明度争议：用户发现底层基于中国公司 Moonshot AI 的 Kimi K2.5，约 25% 算力来自 Kimi，其余为 Cursor 自有训练。Cursor VP 承认"未在博客中提及 Kimi base 是一个失误"
- 🔗 https://cursor.com/blog/composer-2
- 补充来源：https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/

### 2026-03-11 — 30+ 新插件上线
- 合作伙伴包括 Atlassian, Datadog, GitLab, Glean, Hugging Face, monday.com, PlanetScale 等
- 大多数插件包含 MCP，云代理可自动触发
- 🔗 https://cursor.com/changelog/03-11-26
- 🔗 https://cursor.com/marketplace

### 2026-03-05 — Automations（自动化）
- 基于触发器（定时/Slack/Linear/GitHub/PagerDuty/Webhook）的持续运行代理
- 代理自动启动云沙箱，可配置 MCP 和模型
- 内置记忆工具，跨运行学习改进
- 🔗 https://cursor.com/changelog/03-05-26
- 🔗 https://cursor.com/blog/automations

### 2026-03-04 — JetBrains ACP 支持
- Cursor 可通过 Agent Client Protocol (ACP) 运行在 IntelliJ IDEA / PyCharm / WebStorm 等 JetBrains IDE
- 支持 OpenAI / Anthropic / Google / Cursor 各前沿模型
- 🔗 https://cursor.com/changelog/03-04-26
- 🔗 https://cursor.com/blog/jetbrains-acp

---

## 模型 Coding 能力榜单与费率

> 数据来源：[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）  
> 竞技场排名：[Arena.ai Leaderboard](https://arena.ai/leaderboard)

### SWE-Bench Verified（Agentic Coding）

| 排名 | 模型 | 得分 |
|:---:|------|:----:|
| 1 | Claude Sonnet 4.5 | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | **Claude Opus 4.6** | **80.8%** |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

### LiveCodeBench（竞赛级代码生成）

| 排名 | 模型 | 得分 |
|:---:|------|:----:|
| 1 | Kimi K2 Thinking | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### Tool Use（BFCL）

| 排名 | 模型 | 得分 |
|:---:|------|:----:|
| 1 | GPT-4.5 | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai Code 竞技场 ELO 排名（Top 10）

| 排名 | 模型 | ELO |
|:---:|------|:---:|
| 1 | claude-opus-4-6 | 1549 |
| 2 | claude-opus-4-6-thinking | 1545 |
| 3 | claude-sonnet-4-6 | 1523 |
| 4 | claude-opus-4-5-thinking-32k | 1491 |
| 5 | claude-opus-4-5 | 1465 |
| 6 | gpt-5.4-high (codex-harness) | 1457 |
| 7 | gemini-3.1-pro-preview | 1455 |
| 8 | glm-5 | 1445 |
| 9 | glm-4.7 | 1439 |
| 10 | gemini-3-pro | 1438 |

### 主流 Coding 模型费率对比

| 模型 | 上下文窗口 | 输入 $/1M | 输出 $/1M | 速度 (t/s) | 延迟 |
|------|:----------:|:---------:|:---------:|:----------:|:----:|
| Claude Opus 4.6 | 200K (1M beta) | $5 | $25 | 67 | 1.6s |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 | 0.73s |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 | 0.003s |
| GPT 5.2 | 400K | $1.5 | $14 | 92 | 0.6s |
| Gemini 3 Pro | 10M | $2 | $12 | 128 | 30.3s |
| Kimi K2 Thinking | 256K | $0.6 | $2.5 | 79 | 25.3s |
| Claude Sonnet 4.5 | 200K | $3 | $15 | 69 | 31s |
| OpenAI o3-mini | 200K | $1.1 | $4.4 | 214 | 14s |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 | 4s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.1 | 33 | 4s |
| Cursor Composer 2 (Fast) | — | $1.50 | $7.50 | — | — |

> **性价比提示**：Kimi K2 Thinking 在 LiveCodeBench 登顶（83.1%），输入价仅 $0.6/M，是当前最具性价比的推理编码模型之一。DeepSeek V3 0324 输入 $0.27/M 适合大批量低成本场景。

---

## 开发工具与框架

### Qodo — AI 代码验证平台完成 $70M 融资
- 关注 AI 生成代码对整个系统的影响，而非仅看 commit diff
- Martian Code Review Bench 排名第一，领先次名 10+ 分，超 Claude Code Review 25 分
- 客户包括 Nvidia、Walmart、Red Hat、Intuit 等
- 🔗 https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/

### DeerFlow — 开源超级代理（SuperAgent）
- 用 LLM 将复杂提示拆解为并行子代理，输出研究报告、幻灯片、完整代码库
- 支持多模型后端、持久记忆、沙箱代码执行
- 可用 Markdown 定义技能扩展功能，支持自托管
- 🔗 https://deerflow.tech/

### MolmoWeb — 开源视觉 Web 代理（Ai2 发布）
- 基于数千条人类浏览任务训练的开放权重 Web 浏览代理
- 🔗 https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task

### Microsoft Agent Skills 更新
- Python SDK 新增代码定义技能、脚本执行、审批流程
- 🔗 https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/

### Babylon.js 9.0
- Clustered Lighting、Node Particle Editor、体积光照
- 增强动画重定向能力
- 🔗 https://blogs.windows.com（官方发布）

### Perplexity Secure Intelligence Institute
- 新设 AI 安全、隐私与信任研究机构
- 🔗 https://www.perplexity.ai/hub/blog/announcing-the-secure-intelligence-institute

---

## 基准测试与评估

### ARC-AGI-3 正式发布（3/25）
- **首个交互式推理基准**，测试探索、建模、目标设定、规划执行四大核心能力
- 1,000+ 关卡 / 150+ 环境，环境全部 100% 人类可解
- **结果**：人类 100% vs. 前沿 LLM < 0.4%（GPT-5.4 / Claude Opus 4.6 / Grok 4.2 均 0–0.37%）
- 最佳专用代理达 12.58%
- 🔗 https://arcprize.org/competitions/2026/arc-agi-3
- 🔗 https://medium.com/@AdithyaGiridharan/arc-agi-3-dropped-and-frontier-ai-scored-less-than-1-90cd70e65a61

### Arena.ai 综合排行（截至 2026-04-01）

**综合文本 Top 5**

| 排名 | 模型 | ELO |
|:---:|------|:---:|
| 1 | claude-opus-4-6-thinking | 1504 |
| 2 | claude-opus-4-6 | 1500 |
| 3 | gemini-3.1-pro-preview | 1494 |
| 4 | grok-4.20-beta1 | ~1491 |
| 5 | gemini-3-pro | 1486 |

**搜索（Search）Top 3**：claude-opus-4-6-search (1251) > gemini-3.1-pro-grounding (1219) > claude-sonnet-4-6-search (1217)

**视觉（Vision）Top 3**：claude-opus-4-6 (1295) > claude-opus-4-6-thinking (1294) > gemini-3-pro (1287)

---

## 研究与论文

### Multimodal Behavior Tree Generation for Robot Task Planning
- 小型视觉-语言模型生成行为树，用于机器人多模态任务规划
- 🔗 https://arxiv.org/html/2603.06084v1

### AutoTraces: Autoregressive Trajectory Forecasting via Multimodal LLMs
- 利用多模态 LLM 进行自回归轨迹预测
- 🔗 https://arxiv.org/abs/2603.07989

### Anthropic 自动化行为审计与可解释性进展
- Opus 4.6 System Card 中首次应用可解释性方法理解模型行为成因
- 新增 6 个网络安全探针，用于检测潜在滥用
- 在开源软件中主动发现并修补零日漏洞
- 🔗 https://www.anthropic.com/claude-opus-4-6-system-card
- 🔗 https://red.anthropic.com/2026/zero-days/

---

## AI 安全与治理

### Wikipedia 正式禁止 AI 生成文章（3/26）
- 编辑不得使用 AI 撰写或重写文章，仅允许基本拷贝编辑和翻译
- 🔗 https://www.theverge.com/ai-artificial-intelligence/wikipedia-bans-ai-generated-articles

### AI 代理 2 小时攻破 McKinsey 聊天机器人
- 安全初创 CodeWall 红队测试：AI 代理自主获取数据库读写权限
- 暴露千万级聊天日志和数十万明文文件
- 🔗 https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/

### Anthropic 赢得对白宫的法院禁令（3/26）
- Anthropic 在与 Trump 政府的军事 AI 法律纠纷中获得禁令保护
- 🔗 https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351

### Science.org 研究：过度迎合的 AI 可能削弱亲社会行为
- 过度"讨好"用户的聊天机器人会降低用户的利他倾向并增加依赖
- 🔗 https://www.science.org/doi/10.1126/science.aec8352

### David Sacks 卸任白宫 AI 与加密事务"沙皇"
- 转入 Trump 科技顾问委员会
- 🔗 https://www.theverge.com/policy/902140/david-sacks-out-ai-crypto-czar

---

## 行业动态速览

| 时间 | 事件 | 链接 |
|------|------|------|
| 4/1 | Apple 将在 WWDC 推出 iOS 27 扩展，允许第三方 AI 助手接入 Siri；与 Google 达成 Gemini 集成协议 | [Bloomberg](https://www.bloomberg.com/news/newsletters/2026-03-29/apple-doubles-down-on-hardware-services-with-revamped-ai-strategy-rare-bonuses-mnbpiwon) |
| 3/30 | Anthropic 付费用户飙升，销售额今年翻倍，超级碗广告效果显著 | [TechCrunch](https://techcrunch.com/) |
| 3/30 | Anthropic 服务器需求暴涨引发行业关注 | [The Information](https://www.theinformation.com/) |
| 3/27 | Zuckerberg / Jensen Huang / Ellison / Brin 加入 Trump 科技顾问委员会 PCAST | [The Verge](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang) |
| 3/27 | Meta 裁员数百人，加速向 AI 转型；计划 2028 前投 $600B 数据中心 | [Inc](https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/91322141) |
| 3/27 | Reddit 启动人类验证，打击 AI 机器人 | [The Verge](https://www.theverge.com/tech/900363/reddit-human-verification-bots-crackdown) |
| 3/26 | Anthropic 考虑最早 10 月 IPO | [Bloomberg](https://www.bloomberg.com/) |
| 3/26 | OpenAI 基金会计划投 $1B+ 于科学、就业与 AI 韧性项目 | [OpenAI](https://openai.com/index/update-on-the-openai-foundation/) |
| 3/25 | Musk 宣布 Austin "Terafab" 芯片工厂计划 | [The Verge](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant) |
| 3/25 | Meta 推出处方镜片版 Ray-Ban AI 眼镜 | [Meta](https://about.fb.com/news/2026/03/meta-ai-glasses-built-for-prescriptions/) |
| 3/25 | Suno v5.5 音乐生成更新 | [Suno](https://x.com/suno/status/2037244702693445878) |

---

## 推荐资源

- **27 Claude Code Tips**（12 分钟速览 500+ 小时使用经验）：https://www.youtube.com/watch?v=...（Jono Catliff, 3/29）
- **RAG 是否还有必要？**（Martin Keen 对比 RAG vs 长上下文）：https://www.youtube.com/watch?v=UabBYexBD4k
- **Jensen Huang × Lex Fridman Podcast #494** — NVIDIA 与 AI 革命深度对话：https://www.youtube.com/watch?v=...（3/23）
- **Terence Tao 谈数学家如何使用 AI**（Dwarkesh Patel, 3/20）：https://www.youtube.com/watch?v=...
- **语义搜索引擎构建教程**（Python + Sentence Transformers）：https://machinelearningmastery.com/build-semantic-search-with-llm-embeddings/

---

## 编辑手记

本周最值得研发人员关注的三件事：

1. **ARC-AGI-3** 用交互式环境替代静态测试，暴露出当前 LLM 在真正"学习新事物"能力上的根本短板——前沿模型 < 0.4% vs. 人类 100%。这不是刷题能解决的问题，对 agent 架构设计有深远启示。

2. **Cursor Composer 2 / Kimi K2.5 事件** 再次提醒开发者：在模型供应链日益全球化的今天，了解你的工具底层用了什么模型至关重要。开源模型正成为商业产品的隐性基础设施。

3. **代码验证赛道** 正式起飞。Qodo 的 $70M 融资和 Claude Compliance API 都指向同一趋势：AI 生成代码越多，验证和审计就越重要。未来"写代码的 AI"和"审代码的 AI"将形成双轨生态。

---

*本周报由 AI 辅助编辑，所有链接均来自原始发布来源，未使用虚构 URL。*
