# AI 技术周报 · 2026-04-14

> 本期覆盖 2026 年 4 月 7 日 – 4 月 14 日 AI 领域对研发人员有价值的重要动态。预计阅读 20 分钟。
>
> 信息源：AI-Weekly、Global AI Community、Future Tools、HyperAI、Cursor Changelog、Vellum、Arena.ai、Anthropic 官网等

---

## 目录

- [一、本周焦点](#一本周焦点)
- [二、大模型与基础设施](#二大模型与基础设施)
- [三、开发工具与编程](#三开发工具与编程)
- [四、AI 安全与治理](#四ai-安全与治理)
- [五、研究与开源](#五研究与开源)
- [六、Cursor Changelog](#六cursor-changelog)
- [七、模型 Coding 能力榜单与费率](#七模型-coding-能力榜单与费率)

---

## 一、本周焦点

### 1. Anthropic 发布 Project Glasswing —— 用未发布前沿模型 Claude Mythos Preview 守护全球关键软件

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等 12 家巨头，发起 Project Glasswing 计划，利用一个未公开发布的前沿模型 **Claude Mythos Preview** 来主动发现并修补全球关键基础设施中的安全漏洞。

**核心能力亮点：**
- Mythos Preview 已自主发现**数千个高危零日漏洞**，覆盖所有主流操作系统和浏览器
- 发现 OpenBSD 一个存在 **27 年**的远程崩溃漏洞
- 发现 FFmpeg 一个存在 **16 年**的漏洞——该行代码此前被自动化测试工具命中过 500 万次但从未触发
- 在 Linux 内核中自主发现并串联多个漏洞，实现从普通用户到完全控制的权限提升

**Benchmark（对比 Opus 4.6）：**

| 评测 | Mythos Preview | Opus 4.6 |
|---|---|---|
| SWE-bench Verified | **93.9%** | 80.8% |
| SWE-bench Pro | **77.8%** | 53.4% |
| Terminal-Bench 2.0 | **82.0%** | 65.4% |
| SWE-bench Multilingual | **87.3%** | 77.8% |
| CyberGym 漏洞复现 | **83.1%** | 66.6% |
| GPQA Diamond | **94.6%** | 91.3% |
| Humanity's Last Exam (w/ tools) | **64.7%** | 53.1% |

**关键决策：** Anthropic 不会公开发布 Mythos Preview，而是通过它开发安全防护措施，随后在未来的 Claude Opus 模型中部署这些防护。Anthropic 承诺投入 **$100M** 使用额度，并向 Linux Foundation / Apache 基金会捐赠 $4M。

- 详细公告：https://www.anthropic.com/glasswing
- Mythos Preview System Card：https://anthropic.com/claude-mythos-preview-system-card

### 2. Meta 重返 AI 竞赛：Muse Spark 正式发布

Meta Superintelligence Labs 发布其首款旗舰模型 **Muse Spark**，现已在 Meta AI 应用和网站上线（美国），后续将覆盖 WhatsApp、Instagram、Facebook、Messenger 及 Meta 智能眼镜。

**技术特点：**
- 支持文本和图像多模态输入
- 可同时运行多个 AI 子代理（sub-agents）并行处理查询
- 提供 **Instant**（快速）和 **Thinking**（深度推理）两种模式
- 在科学、数学、健康等复杂问题上具备较强能力

**对研发的意义：** 这是 Meta 在经历数月重组（包括收购 AI agent 社交网络 Moltbook）后推出的首个面向全产品线的旗舰模型。多模态能力尤其关键，可能为 Meta 的 AI 摄像头眼镜提供支撑。

- 来源：https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout

### 3. OpenAI 完成史上最大融资：$122B，估值 $852B

OpenAI 完成科技史上最大一轮融资，总额 **$122B**，投后估值 **$852B**。

**关键数据：**
- ChatGPT 周活跃用户超 **9 亿**，付费订阅用户 **5000 万**
- 月收入 **$2B**（2024 年底还是季度 $1B）
- API 每分钟处理超 **150 亿 token**
- 企业收入占比超 40%
- 首次向个人投资者开放，通过银行渠道募集超 $3B

Sam Altman 表示公司正在构建统一的"AI 超级应用"，将 ChatGPT、Codex、浏览和 agentic 能力整合为 agent-first 体验。此外 OpenAI 还推出了 **$100/月的 ChatGPT Pro 计划**，大幅提升 Codex 使用额度。

- 来源：https://openai.com/index/accelerating-the-next-phase-ai/

---

## 二、大模型与基础设施

### 4. Anthropic 与 Google、Broadcom 签署多吉瓦级下一代 TPU 算力协议

Anthropic 与 Google 和 Broadcom 签署新协议，获取**多吉瓦级别的下一代 TPU 容量**，预计 2027 年开始上线。

**背景数据：**
- Anthropic 2026 年收入 run-rate 已超 **$30B**（2025 年底约 $9B）
- 年花费超 $1M 的企业客户已超 **1,000 家**（2 月份还是 500+，不到 2 个月翻倍）
- Claude 目前是唯一在 AWS (Bedrock)、Google Cloud (Vertex AI)、Microsoft Azure (Foundry) 三大云平台均可用的前沿 AI 模型

绝大部分新算力部署在美国，是去年 11 月 $50B 美国 AI 基础设施投资承诺的重大扩展。

- 来源：https://www.anthropic.com/news/google-broadcom-partnership-compute

### 5. Google 发布 Gemma 4 开源模型

Google 发布 **Gemma 4** 开源模型系列，专为推理任务和自主 agent 工作流设计。其中 **Gemma 4 31B** 版本支持最高 **256K 上下文**，能力被认为可媲美 Qwen 3.5 397B。

- HyperAI 已提供一键部署 Gemma-4-31B-it 教程
- 来源：https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

### 6. Alibaba 匿名发布 HappyHorse-1.0 视频生成模型

Alibaba 发布 **HappyHorse-1.0** 视频生成模型，在 text-to-video 和 image-to-video 基准上迅速登顶排行榜。

### 7. Apple 放弃自研 AI 模型竞赛，转向平台战略

据 Bloomberg Mark Gurman 报道，Apple 正在战略转型：

- **WWDC 2026 (6月)** 将宣布 **iOS 27 Extensions**，允许用户在 Siri 中安装第三方 AI 聊天机器人（类似 AI App Store，Apple 收取 30% 分成）
- 与 Google 达成协议，将 **Gemini** 技术整合进 Siri
- Apple 不再试图在模型竞赛中取胜，而是成为 AI 运行的平台

**对研发的意义：** 这为第三方 AI 开发者打开了一个巨大的分发渠道。

### 8. Microsoft 推出 Critique 和 Council 多模型深度研究系统

- **Critique**：使用一个模型生成初稿，另一个模型作为专家评审，减少幻觉
- **Council**：并行运行 Anthropic 和 OpenAI 的模型处理同一查询，再用裁判模型总结共识与分歧
- 两者均已在 Microsoft Frontier 计划中开放

- 来源：https://www.reuters.com/business/microsoft-unveils-ai-upgrades-rolls-out-copilot-cowork-early-access-customers-2026-03-30/

### 9. OpenAI 发布 "Intelligence Age" 政策建议

OpenAI 发布政策文件 _"Industrial Policy for the Intelligence Age"_，提出：

- 建立公共财富基金，向公民分配 AI 驱动经济增长的红利
- 激励雇主试行四天工作制
- 主动监测 AI 对工资和失业的影响，设立自动触发机制
- 加速电网建设以支持 AI 基础设施

---

## 三、开发工具与编程

### 10. "Vibe Coding" 引爆 App Store：新应用激增 84%

据 The Information 报道，2026 年 Q1 全球 App Store 新发布应用同比激增 **84%**（对比 2016-2024 年间累计下降 48%）。

**关键数据：**
- 仅 Replit 用户就在过去几个月向 App Store 发布了近 **5,000** 款应用
- Claude Code 和 Codex 等 vibe coding 工具让非程序员也能用自然语言构建可运行应用
- 新应用主要集中在生产力类别，照片/视频/天气应用也大幅增长
- 但开发者和消费者已在抱怨低质量应用泛滥

### 11. Qodo 融资 $70M——专注 AI 生成代码的质量验证

Qodo 专注于 AI 代码审查、测试和治理，刚完成 **$70M** 融资。与多数只关注代码 diff 的工具不同，Qodo 关注变更对整个系统的影响，综合组织标准、历史上下文和风险容忍度。

**成绩：** 在 Martian Code Review Bench 上排名第一，比第二名高 10+ 分，比 Claude Code Review 高 25 分。客户包括 NVIDIA、Walmart、Red Hat、Intuit 等。

- 来源：https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/

### 12. Atlassian 在 Confluence 中嵌入 AI 可视化工具和第三方 Agent

- **Remix**（公开测试版）：将 Confluence 数据转化为图表和可视化资产
- 三个基于 **MCP** 的第三方 agent：连接 Lovable（想法→原型）、Replit（文档→应用）、Gamma（构建演示文稿）
- 趋势：越来越多公司将 AI 嵌入现有工作流而非构建独立平台

- 来源：https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/

### 13. Google 发布离线 AI 听写应用 "AI Edge Eloquent"

基于 **Gemma** 语音识别模型的免费离线优先 iOS 听写应用：
- 本地设备运行，实时转录
- 自动过滤 "嗯""啊"等填充词
- 支持"要点""正式""简短""详细"等输出模式
- 可完全关闭云模式

### 14. Cohere 开源转录模型 / Chandra-ocr-2 视觉语言模型

- **Cohere** 发布开源转录模型，快速精准
- **Chandra-ocr-2** 视觉语言模型在复杂场景中实现精确 OCR 解析

- 来源：https://hyper.ai/en/news/50398

### 15. dots.mocr：华科 & 小红书开源多模态文档解析工具

华中科技大学与小红书 hi lab 联合开源 **dots.mocr**，突破传统 OCR 局限，实现复杂文档中文本、图表、表格等元素的统一结构化处理，并支持 SVG 代码转换。

- 来源：https://hyper.ai/en/news/50104

### 16. Cognichip 融资 $60M：用 AI 设计芯片

Cognichip 构建深度学习模型辅助工程师设计计算机芯片。声称可将芯片设计周期缩短一半以上，成本降低 75%。竞争对手包括 Synopsys、Cadence 以及新锐 ChipAgents、Ricursive。

- 来源：https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/

---

## 四、AI 安全与治理

### 17. AI Agent 2 小时攻破 McKinsey 聊天机器人

安全初创公司 CodeWall 的红队实验中，自主 AI agent 仅用 **2 小时**就攻破了 McKinsey 的内部聊天机器人平台，获得数据库完整读写权限，暴露了数千万条聊天记录和数十万份明文敏感文件。

**启示：** AI agent 能以机器速度自动化和加速对其他 AI 系统的攻击。虽然该测试为道德测试并已迅速修补，但突显了 AI 系统安全的紧迫性。

### 18. Anthropic 研究：建筑师和工程师是最易被 AI 自动化的职业之一

Anthropic 发布研究报告，指出大语言模型可能显著提升建筑和工程等职业的生产力，有望将任务完成时间**缩短一半**。

### 19. Anthropic 与澳大利亚政府签署 AI 安全研究谅解备忘录

Anthropic 与澳大利亚政府签署谅解备忘录，开展 AI 安全研究合作，并宣布 $3M 资助项目。

- 来源：https://www.anthropic.com/news/australia-MOU

### 20. Anthropic 向 Claude Partner Network 投入 $100M

Anthropic 推出 Claude Partner Network，为帮助企业采用 Claude 的合作伙伴组织提供 $100M 投资。

- 来源：https://www.anthropic.com/news/claude-partner-network

### 21. Anthropic 任命新董事会成员

Anthropic 的长期利益信托任命 Vas Narasimhan 加入董事会。

- 来源：https://www.anthropic.com/news/narasimhan-board

### 22. Anthropic 此前意外泄露 Claude Code 50 万行源代码（补充报道）

一个调试文件被意外打包进 Claude Code 常规更新推送到公共注册表，暴露了完整架构——近 2000 个文件、50 万行代码。泄露内容包含多个未发布功能标志：跨会话学习迁移、空闲时持续工作的"persistent assistant"、远程控制能力等。

- 来源：https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai

---

## 五、研究与开源

### 23. MIT 提出 DRiffusion：扩散模型推理加速 1.4-3.7 倍

MIT 提出 DRiffusion（draft-refined diffusion）模型，结合系统级和数学方法优势，在不牺牲生成质量的前提下实现显著加速，为扩散模型高保真与采样效率的平衡提供新方案。

- 来源：https://hyper.ai/en/news/50209

### 24. Cornell 大学发布 EMSeek：多 Agent 平台 2-5 分钟将电子显微镜图像转化为材料科学洞察

模块化多 agent 平台，在 20 种材料系统和 5 个任务类别的评测中，分割任务速度约为 Segment Anything 的 2 倍且精度更高，仅需约 2% 标注数据校准即可达到或超过强单专家模型的性能。

- 来源：https://hyper.ai/en/news/50298

### 25. HKU 团队开源 DeepTutor：多 Agent 协作的个人学习助手

通过多 Agent 协作实现覆盖理解、推理和生成的交互式学习。

- 来源：https://hyper.ai/en/news/50558

### 26. Mistral 开源 Voxtral-4B-TTS 语音模型

仅需 3 秒音频即可实现"配音自由"的文本到语音模型。

- 来源：https://hyper.ai/en/news/50240

### 27. Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

实现高质量输出与低门槛部署的平衡。HyperAI 提供一键部署教程。

- 来源：https://hyper.ai/en/news/50172

### 28. Microsoft Agent Framework 更新：代码技能、脚本执行与 Python SDK 审批

新的 Python SDK 更新引入纯代码定义技能、脚本执行和审批流程，简化 agent 技能管理。

### 29. 其他值得关注的研究与工具

| 项目 | 简介 | 链接 |
|---|---|---|
| **Google Groundsource** | 基于 Gemini 处理 150 国新闻，开源洪水数据集，覆盖 260 万+历史记录 | [link](https://hyper.ai/en/news/49917) |
| **NVIDIA GR00T / Kimodo / SOMA-X** | GTC 2026 发布的三个开源物理 AI 项目 | [link](https://hyper.ai/en/news/50005) |
| **MIT VibeGen** | 首个端到端动态蛋白质生成模型 | [link](https://hyper.ai/en/news/50061) |
| **MIT DefectNet** | 基于 2000 种半导体材料模拟光谱数据分析缺陷 | [link](https://hyper.ai/en/news/50122) |
| **Journey** | 可安装、版本化的 AI Agent 行为包注册表，支持 Claude Code / Cursor / Cline 等 | [journey.dev](https://journey.dev) |
| **OpenAI Prism** | AI 驱动的科学论文审查与可重复性工作流 | — |
| **World Labs Marble 1.1** | 升级版 3D 世界模型 | — |

---

## 六、Cursor Changelog

### Cursor 3.1（2026-04-13）

全新 Agents Window 界面的改进版本。

**主要新特性：**

- **Tiled Layout（平铺布局）**：将当前视图拆分为窗格，并行运行和管理多个 agent。支持展开聚焦、拖拽 agent、快捷键导航，布局跨会话持久化
- **升级语音输入**：按住 `Ctrl+M` 说话，全量录音后使用批量 STT 转录，新增波形、计时器、取消/确认按钮
- **分支选择**：在空状态下搜索并选择分支后直接启动 Cloud Agent，避免误操作
- **Diff→文件导航**：从 diff 直接跳转到文件对应行，支持手动编辑、Tab 补全、跳转定义等
- **文件搜索过滤器**：在 "Search in Files" 中使用 include/exclude 过滤器

**性能改进（节选）：**
- 大型编辑流式传输更流畅（丢帧减少约 **87%**）
- 长对话中发送后续消息从卡顿 1 秒+变为即时
- 文件树响应变更更可靠，减少闪烁和过时
- 限制本地 diff 获取频率以减少 CPU/网络峰值

- 来源：https://cursor.com/changelog/3-1

### Bugbot 更新（2026-04-08）

- **Learned Rules（学习规则）**：Bugbot 从 PR 反馈中学习，自动创建、提升和淘汰审查规则
- **MCP 支持**：Teams/Enterprise 可在 Bugbot dashboard 中添加 MCP 服务器，为代码审查提供额外上下文
- **解决率达 78%**
- 新增 **"Fix All"** 操作，一次应用多个 Bugbot 修复
- Bugbot Autofix 仅在发现足够重要时才运行，且只使用相关规则

- 来源：https://cursor.com/changelog/04-08-26

### Cursor 3.0（2026-04-02）

里程碑版本，引入全新 Agents Window 界面。

- **Agents Window**：一个界面中并行运行多个 agent，跨本地、worktree、Cloud 和远程 SSH 环境
- **Design Mode**：在浏览器中直接标注和定位 UI 元素，给 agent 更精准的反馈
- 新命令 **`/worktree`**：创建独立 git worktree 隔离变更
- 新命令 **`/best-of-n`**：跨多个模型并行运行相同任务，各自在隔离 worktree 中，然后比较结果
- MCP Apps 支持结构化内容（更丰富的工具输出）
- 新增 **`Await`** 工具：agent 可等待后台 shell 命令和子 agent 完成

- 来源：https://cursor.com/changelog/3-0

### 其他近期 Changelog

| 日期 | 内容 | 链接 |
|---|---|---|
| Mar 25 | **Self-hosted Cloud Agents**：代码和工具执行完全在自有网络中 | [link](https://cursor.com/changelog/03-25-26) |
| Mar 19 | **Composer 2**：前沿级编码性能。Standard $0.50/$2.50, Fast $1.50/$7.50 per M tokens | [link](https://cursor.com/changelog/composer-2) |

---

## 七、模型 Coding 能力榜单与费率

> 数据来源：[Vellum Best LLM for Coding](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）、[Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)（更新于 2026-04-09）

### Vellum Coding Leaderboard

#### Live CodeBench（竞赛编程，真实未见题目）

| 排名 | 模型 | 得分 |
|---|---|---|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

#### SWE-bench Verified（Agentic Coding，真实 GitHub Issue 端到端解决）

| 排名 | 模型 | 得分 |
|---|---|---|
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

> 注：Anthropic 未公开发布的 Mythos Preview 在 SWE-bench Verified 上达到 **93.9%**（来自 Project Glasswing 公告）。

#### Tool Use (BFCL)

| 排名 | 模型 | 得分 |
|---|---|---|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai Code Leaderboard（人类盲评 ELO，2026-04-09）

基于 231,158 次投票、60 个模型的 Code Arena 排名：

| 排名 | 模型 | ELO | 价格 (Input/Output per M tokens) |
|---|---|---|---|
| 1 | **Claude Opus 4.6 (thinking)** | 1548 | $5 / $25 |
| 2 | **Claude Opus 4.6** | 1542 | $5 / $25 |
| 3 | Muse Spark | 1530 | $0.95 / $3.15 |
| 4 | **Claude Sonnet 4.6** | 1521 | $3 / $15 |
| 5 | Claude Opus 4.5 (thinking) | 1490 | $5 / $25 |
| 6 | Claude Opus 4.5 | 1466 | $5 / $25 |
| 7 | GPT-5.4 (high) | 1457 | $2.50 / $15 |
| 8 | Gemini 3 Pro | 1456 | $2 / $12 |
| 9 | Qwen 3.5 Max Preview | 1453 | $0.33 / $1.95 |
| 10 | Kimi K2.5 Thinking | 1439 | $0.39 / $1.75 |

### 主流编码模型费率一览

| 模型 | 上下文窗口 | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|---|---|---|---|---|---|
| Claude Opus 4.6 | 200K | $5 | $25 | 67 | 1.6s |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 | 0.73s |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 | 0.003s |
| GPT 5.2 | 400K | $1.50 | $14 | 92 | 0.6s |
| Gemini 3 Pro | 10M | $2 | $12 | 128 | 30.3s |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 | 25.3s |
| Claude Sonnet 4.5 | 200K | $3 | $15 | 69 | 31s |
| OpenAI o3-mini | 200K | $1.10 | $4.40 | 214 | 14s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 | 4s |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 | 4s |
| Llama 4 Maverick | 10M | $0.20 | $0.60 | 126 | 0.45s |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 | 0.33s |
| Gemma 3 27b | 128K | $0.07 | $0.07 | 59 | 0.72s |
| Cursor Composer 2 (Standard) | — | $0.50 | $2.50 | — | — |
| Cursor Composer 2 (Fast) | — | $1.50 | $7.50 | — | — |

> 数据来源：[Vellum](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard/code)

---

## 速读清单

| # | 内容 | 来源 |
|---|---|---|
| 1 | Google Finance AI 界面全球扩展至 100+ 国家，内置 Gemini 聊天机器人 | [The Verge](https://www.theverge.com/tech/908446/google-finances-ai-makeover-is-going-global) |
| 2 | Claude Cowork 推出企业级控制、使用分析和 Zoom 集成 | [claude.com](https://claude.com/blog/cowork-for-enterprise) |
| 3 | Perplexity 深化 Plaid 集成，支持连接银行账户、信用卡和贷款 | [perplexity.ai](https://www.perplexity.ai/hub/blog/plaid-integration-provides-full-view-of-personal-finances) |
| 4 | Upwork 推出 ChatGPT 驱动的应用，帮助企业通过聊天机器人发现和雇佣自由职业者 | [thedeepview.com](https://www.thedeepview.com/articles/chatgpt-partners-with-upwork-for-hiring) |
| 5 | Google 在 Gemini 应用中引入 notebook 功能，与 NotebookLM 同步 | [Google Blog](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) |
| 6 | Google Gemini 应用升级：对话中嵌入交互式模拟和动态 3D 模型 | [Google Blog](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/) |
| 7 | Spotify AI 播放列表功能升级，现支持播客 | [TechCrunch](https://techcrunch.com/2026/04/07/spotifys-prompted-playlist-feature-will-now-work-for-podcasts-too/) |
| 8 | Anthropic 发布 Claude Mythos Preview System Card | [anthropic.com](https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf) |
| 9 | CapCut 在美国发布 Dreamina Seedance 2.0，提供免费试用 | — |
| 10 | Meta 推出 AI 处方镜片版 Ray-Ban 智能眼镜 | [Meta](https://about.fb.com/news/2026/03/meta-ai-glasses-built-for-prescriptions/) |
| 11 | Microsoft 发布 MAI Transcribe 1 多语言语音转录模型 | [microsoft.ai](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/) |
| 12 | Anthropic 带来 Windows 版 Claude 桌面计算机控制 | — |
| 13 | Perplexity 新建 Secure Intelligence Institute，专注 AI 安全/隐私/信任研究 | [perplexity.ai](https://www.perplexity.ai/hub/blog/announcing-the-secure-intelligence-institute) |
| 14 | Science.org 研究：过度迎合的 AI 聊天机器人可能降低亲社会行为、增加用户依赖 | [Science.org](https://www.science.org/doi/10.1126/science.aec8352) |

---

*本期周报由自动化流程整合多源信息生成，如有遗漏或错误欢迎反馈。*
