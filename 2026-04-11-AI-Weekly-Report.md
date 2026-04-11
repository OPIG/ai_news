# AI 技术周报 | 2026.04.05 – 2026.04.11

> 面向研发人员的 AI 领域一周要闻精选，约 20 分钟阅读。

---

## 目录

1. [本周头条](#本周头条)
2. [大模型与新发布](#大模型与新发布)
3. [Coding & 开发者工具](#coding--开发者工具)
4. [Cursor Changelog](#cursor-changelog)
5. [安全与合规](#安全与合规)
6. [开源模型与框架](#开源模型与框架)
7. [AI 产品与应用](#ai-产品与应用)
8. [AI for Science / 学术研究](#ai-for-science--学术研究)
9. [模型 Coding 能力榜单](#模型-coding-能力榜单)
10. [主流模型费率速查表](#主流模型费率速查表)
11. [行业生态速报](#行业生态速报)

---

## 本周头条

### 1. Anthropic 发布 Project Glasswing：用"太危险而未公开发布"的 Claude Mythos 保卫关键基础设施

Anthropic 本周宣布了 **Project Glasswing**，一个集结 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等巨头的网络安全联合倡议。其核心武器是尚未公开发布的前沿模型 **Claude Mythos Preview**。

**关键数据：**
- Mythos Preview 已发现一个存在 27 年的 OpenBSD 漏洞和一个 16 年的 FFmpeg 缺陷——此前自动化测试工具已运行数百万次均未检出
- 模型已发现数千个高危零日漏洞
- 目前仅限约 40 家组织用于防御性安全工作，不面向公众开放
- Anthropic 承诺投入高达 1 亿美元使用额度和 400 万美元直接捐赠给开源安全组织
- API 定价：$25/$125 per million input/output tokens

**研发启示：** Mythos 的核心能力是链式漏洞利用——可以将多个低危漏洞组合成完整攻击路径。这标志着 AI 辅助安全审计从"单点检测"跃升到"全链路推演"。未来防御端若不采用同等级 AI 能力，差距将迅速拉大。

> 🔗 [Anthropic 官方公告](https://www.anthropic.com/glasswing) · [NPR 深度报道](https://www.npr.org/2026/04/11/nx-s1-5778508/anthropic-project-glasswing-ai-cybersecurity-mythos-preview) · [Fortune 分析](https://fortune.com/2026/04/10/anthropic-too-dangerous-to-release-ai-model-means-for-its-upcoming-ipo/)

### 2. Meta 重返 AI 竞赛：Muse Spark 模型正式上线

Meta Superintelligence Labs 发布了其首个模型 **Muse Spark**，标志着 Meta 从开源 Llama 系列转向闭源策略的重大转变。

**技术亮点：**
- 原生多模态（文本、语音、图像输入）
- "Contemplating Mode"：可同时调度多个 AI 子代理并行推理
- 健康推理能力由超过 1000 名医生协作开发
- 视觉编程：可直接从 prompt 生成网站、小游戏、仪表盘

**可用范围：** 已上线 Meta AI 应用与 meta.ai 网站（美国），即将扩展到 WhatsApp、Instagram、Facebook、Messenger 以及 Meta 智能眼镜。API 目前仅向部分合作伙伴开放预览。

**研发视角：** Muse Spark 的 "Contemplating Mode" 本质上是一个多代理协调层（multi-agent orchestration），这与 Claude 的 agent teams、OpenAI 的 multi-agent 框架等思路一致。值得关注的是 Meta 是否会开源后续版本。

> 🔗 [Meta 官方公告](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/) · [TechCrunch 报道](https://techcrunch.com/2026/04/08/meta-debuts-the-muse-spark-model-in-a-ground-up-overhaul-of-its-ai/) · [Meta AI Blog](https://ai.meta.com/blog/introducing-muse-spark-msl/)

### 3. OpenAI 推出 $100/月 ChatGPT Pro 计划，Codex 用量 5 倍提升

OpenAI 发布新的 **$100/月 ChatGPT Pro** 订阅层，主要面向 Codex 重度用户。

**定价结构变化：**
| 层级 | 价格 | Codex 用量 | 备注 |
|------|------|------------|------|
| Free | 免费 | 基础 | 含广告 |
| Go | $8/月 | 基础 | 含广告 |
| Plus | $20/月 | 标准 (1x) | 无广告 |
| **Pro (新)** | **$100/月** | **5x (限时 10x)** | 无广告 |
| Pro (原) | $200/月 | 20x | 深度工作流 |

**限时活动：** 至 2026 年 5 月 31 日，$100 Pro 层可享受 10 倍 Codex 用量。

**背景数据：** Codex 已拥有超过 300 万周活用户，过去三个月用户数增长 5 倍，月环比增长 70%。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/04/09/chatgpt-pro-plan-100-month-codex/) · [CNBC 分析](https://www.cnbc.com/2026/04/09/openai-chatgpt-pro-subscription-anthropic-claude-code.html)

---

## 大模型与新发布

### Claude Opus 4.6 持续领跑（2 月发布，本周仍是焦点）

虽然 Claude Opus 4.6 在 2 月 5 日发布，但本周各大榜单数据进一步确认了它的领先地位：

**最新跑分：**
- SWE-Bench Verified: **80.8%**（仅次于 Claude Sonnet 4.5 的 82%）
- LiveCodeBench: **76%**
- MATH 500: **97.6%**
- Terminal-Bench 2.0: 最高分
- Humanity's Last Exam: 业界最高
- 1M token context window (beta), 128k 输出上限

**API 核心更新（已上线）：**
- **Adaptive Thinking**：模型自行决定何时启用深度推理
- **Effort 参数**：low / medium / high(默认) / max 四档可调
- **Context Compaction (beta)**：自动压缩旧上下文，支持超长会话
- **Agent Teams**（Claude Code）：多个代理并行协作处理任务

> 🔗 [Anthropic 发布公告](https://www.anthropic.com/news/claude-opus-4-6)

### OpenAI 政策白皮书：《Intelligence Age 的产业政策》

OpenAI 本周发布政策文件，提出一系列与 AI 时代相关的社会经济建议：
- 建立公共财富基金，让公民分享 AI 经济增长红利
- 激励雇主试验四天工作制
- 建立 AI 对工资和就业影响的主动监测机制
- 加速电力网络建设以支撑 AI 基础设施

**研发视角：** 对开发者而言，关键信号是 OpenAI 正在将自身定位为"AI 基础设施提供商"而非仅仅是模型厂商，这意味着更多 API 能力和更积极的企业级方案。

> 🔗 [OpenAI 官方](https://openai.com/index/accelerating-the-next-phase-ai/)

---

## Coding & 开发者工具

### Vibe Coding 热潮引爆 App Store：新应用激增 84%

2026 年 Q1，Apple App Store 全球新发布应用量 **同比增长 84%**，结束了 2016 至 2024 年新应用量持续下降 48% 的趋势。主要推手是 Vibe Coding（用自然语言提示 AI 生成代码）的普及。

**关键数据：**
- 仅 Replit 用户在过去数月就发布了近 5000 个 App Store 应用
- 新增应用以生产力类为主，影音和天气类也在激增
- Apple 已开始收紧审核：以指南 2.5.2 为由下架部分 vibe coding 应用，审核时间从 24–48 小时延长至最高 30 天

**核心 vibe coding 平台：** Cursor、Lovable、Replit、Bolt.new、v0

**研发视角：** "更多应用 ≠ 更好应用"。当前阶段的趋势正在从纯粹的 Vibe Coding 转向 **Agentic Engineering**——仍利用 AI 辅助开发，但强调人类监督、代码审查和安全性。

> 🔗 [9to5Mac 报道](https://9to5mac.com/2026/04/06/app-store-sees-84-surge-in-new-apps-as-ai-coding-tools-take-off/) · [The Information 原始报道](https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter)

### Atlassian 推出 AI 可视化工具与第三方代理集成

Atlassian 为 Confluence 推出多个 AI 新功能：

- **Remix（开放 beta）**：将 Confluence 数据自动转为图表和视觉资产
- **三个新第三方代理**（基于 MCP 协议运行）：
  - Lovable 代理：将想法直接转为原型
  - Replit 代理：将技术文档转为初始应用
  - Gamma 代理：自动构建演示文稿

**研发视角：** 值得注意的是 Atlassian 选择了 MCP（Model Context Protocol）作为代理集成协议——这与 Cursor、Claude Code 等使用的标准一致，MCP 正在成为工具集成的事实标准。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/)

### Journey：可复用 AI Agent 注册表

Journey 将 system prompt、技能配置、工具配置和代码打包为可安装、可版本管理的 bundle（称为 Kit）。Kit 经过安全扫描、开源，可通过 CLI / MCP / API 安装到 Claude Code、Cursor、Cline 等工具中。

**适用场景：** RAG 管道、部署流水线、研究工作流的标准化复用。

> 🔗 参考来源：FutureTools Newsletter 2026.04.10

---

## Cursor Changelog

### Cursor 3.0（2026.04.02）— 重大版本更新

Cursor 3 带来了面向代理的全新界面和工作流：

**Agents Window：**
- 全新界面，支持在多个仓库和环境中并行运行多个代理
- 支持本地、worktree、云端和远程 SSH 环境
- 启用方式：`Cmd+Shift+P → Agents Window`

**Design Mode：**
- 在 Agents Window 中可直接标注浏览器 UI 元素
- 快捷键：`⌘+Shift+D` 切换，`Shift+拖拽` 选区，`⌘+L` 添加到对话

**Agent Tabs：**
- 编辑器内支持多个对话并排或网格视图

**新命令：**
- `/worktree`：在独立 git worktree 中运行变更
- `/best-of-n`：在多个模型中并行执行同一任务，各自独立 worktree，比较结果

**其他关键更新：**
- MCP Apps 支持结构化内容输出
- 大文件 diff 渲染速度显著提升
- 新增 `Await` 工具：代理可等待后台命令和子代理完成
- Explorer 子代理启动时间优化（缓存）
- 历史对话可在 @ 搜索中直接调出

> 🔗 [Cursor 3.0 Changelog](https://cursor.com/changelog/3-0) · [Cursor 3 Blog](https://cursor.com/blog/cursor-3)

### Bugbot 重大更新（2026.04.08）

- **Learned Rules**：Bugbot 可从 PR review 反馈中自动学习规则，持续改进未来审查
- **MCP 支持**：可为 Bugbot 接入 MCP 服务器获取额外审查上下文
- **Fix All 操作**：一次应用多个 Bugbot 修复
- 解决率提升至 **78%**
- Bugbot Autofix 仅在发现足够严重时才执行，减少噪音

> 🔗 [Cursor Bugbot Changelog](https://cursor.com/changelog/04-08-26) · [Bugbot Learning Blog](https://cursor.com/blog/bugbot-learning)

### Composer 2（2026.03.19）

Cursor 推出自研编码模型 Composer 2：
- **Standard**: $0.50/M input, $2.50/M output
- **Fast (默认)**: $1.50/M input, $7.50/M output

> 🔗 [Composer 2 Changelog](https://cursor.com/changelog/composer-2) · [CursorBench 评测](https://cursor.com/blog/cursorbench)

### 自托管云代理（2026.03.25）

支持在用户自有网络中运行 Cursor 云代理——代码、构建产物和密钥全部保留在内部机器上。

> 🔗 [自托管云代理](https://cursor.com/changelog/03-25-26) · [文档](https://cursor.com/docs/cloud-agent/self-hosted)

### 30+ 新插件（2026.03.11）

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴的 MCP 插件。

> 🔗 [插件 Changelog](https://cursor.com/changelog/03-11-26) · [Marketplace](https://cursor.com/marketplace)

---

## 安全与合规

### Anthropic 意外泄露 50 万行 Claude Code 源码（4 月初）

一个调试文件被意外打包进 Claude Code 常规更新，推送到公共注册表，暴露了 AI 编码工具的完整架构——近 2000 个文件、50 万行代码。

**泄露内容包括：**
- 未发布的 feature flag：跨会话学习转移、"persistent assistant"（用户闲置时持续工作）、远程控制能力
- Anthropic 确认这是"发布打包的人为错误，不是安全漏洞"，未涉及客户数据

**研发启示：** 这是一年内 Claude Code 源码第二次泄露。泄露的 feature flag 本身也暴露了 Anthropic 的产品路线图，值得关注其后续是否加速这些功能的正式发布。

> 🔗 [Axios 报道](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全初创公司 CodeWall 的红队实验表明：自治 AI Agent 可在 **两小时内** 获得 McKinsey 内部聊天机器人平台的完全读写权限，暴露数千万条聊天日志和数十万个明文敏感文件。

**研发启示：** AI 系统对 AI 系统的攻击正在以机器速度加速。在部署任何面向企业的 AI 系统时，务必进行 AI-vs-AI 的红队测试。

> 🔗 来源：Global AI Weekly Issue 141

---

## 开源模型与框架

### Google 发布 Gemma 4：最强开源模型家族（Apache 2.0）

Google 于 4 月 2 日发布 **Gemma 4** 系列开源模型，采用 Apache 2.0 开源许可。

**模型矩阵：**
| 模型 | 参数量 | 特性 | 适用场景 |
|------|--------|------|----------|
| E2B | ~2B | 端侧极致效率 | 移动/IoT 设备 |
| E4B | ~4B | 端侧平衡 | 手机/嵌入式；支持原生音频输入 |
| 26B (MoE) | 26B (激活 3.8B) | 高推理速度 | 推理效率优先的服务端场景 |
| **31B (Dense)** | **31B** | **旗舰级推理质量** | **复杂推理、代理工作流** |

**核心能力：**
- 原生多模态（文本 + 图像，小模型额外支持音频）
- 支持 128K–256K 上下文
- 140+ 语言
- 针对 agentic 工作流优化：多步规划、函数调用、自主行动
- 支持 Ollama、vLLM、LM Studio、Hugging Face、Keras 等生态

> 🔗 [Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) · [Google DeepMind](https://deepmind.google/models/gemma/gemma-4/)

### Cohere 开源转录模型 + Chandra-OCR-2 视觉语言模型

- **Cohere 转录模型**：开源语音转录方案
- **Chandra-OCR-2**：视觉语言模型实现精确 OCR，可准确解析复杂场景

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50398)

### dots.mocr：华中科技大学 × 小红书开源多模态文档解析工具

突破传统 OCR 限制，实现文本、图表、表格等复杂文档元素的统一结构化处理，支持 SVG 代码转换。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50104)

### Mistral 开源 Voxtral-4B-TTS-2603 语音模型

仅需 3 秒音频即可实现"配音自由"——高质量语音克隆的开源方案。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50240)

### Microsoft Agent Framework 更新：Python SDK 支持 Code Skills

最新版 Microsoft Agent Framework 增强了 Python SDK 的 Agent Skills：
- 支持纯代码定义 Skill
- 新增脚本执行和审批流程

> 🔗 来源：Global AI Weekly Issue 141

---

## AI 产品与应用

### Google Finance AI 全球化改造

Google Finance 应用的 AI 升级（内嵌 Gemini 聊天机器人、新图表工具）扩展至 100 多个国家。

> 🔗 [The Verge 报道](https://www.theverge.com/tech/908446/google-finances-ai-makeover-is-going-global)

### Google 静默发布 AI Edge Eloquent：离线语音转录应用

基于 Gemma 的语音识别模型，完全在设备上运行，支持实时转写和文本润色（去除口头禅等），可关闭云端处理。

> 🔗 来源：FutureTools Newsletter 2026.04.08

### Claude Cowork 推出企业级控制

Claude Cowork 新增企业级权限管理、用量分析和 Zoom 集成，支持团队协作工作流。

> 🔗 [Claude Blog](https://claude.com/blog/cowork-for-enterprise)

### Anthropic 推出 Claude Mythos System Card

Anthropic 发布了 Claude Mythos 的系统卡片，详细描述安全测试流程和限制条件，将访问限制在部分防御性网络安全合作伙伴。

> 🔗 [Anthropic 系统卡片 (PDF)](https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf)

### Perplexity 深化金融数据集成

通过 Plaid 集成，用户可在 Perplexity 中关联银行账户、信用卡和贷款信息。

> 🔗 [Perplexity Blog](https://www.perplexity.ai/hub/blog/plaid-integration-provides-full-view-of-personal-finances)

### Google Gemini App 新功能

- 笔记本功能上线，与 NotebookLM 同步
- 新增交互式模拟和动态模型，可直接在对话中嵌入

> 🔗 [Gemini Notebooks](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) · [3D 模型与图表](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)

### Alibaba 发布 HappyHorse-1.0 视频生成模型

匿名发布后迅速登顶 text-to-video 和 image-to-video 性能榜单。

### OpenAI 发布 Prism：AI 驱动的论文审查与可复现性工具

> 🔗 参考来源：FutureTools Newsletter 2026.04.08

### CapCut 推出 Dreamina Seedance 2.0（美国）

新版 AI 视频生成能力，提供免费试用和折扣 Pro 访问。

---

## AI for Science / 学术研究

### Cornell 大学 EMSeek：多代理电子显微镜图像分析平台

将电子显微镜图像在 2–5 分钟内转化为材料科学洞察——比专家工作流快约 50 倍。支持来源追溯，在 20 种材料系统和 5 个任务类别上验证有效。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50298)

### MIT 提出 DRiffusion：扩散模型推理加速 1.4–3.7 倍

结合系统级和数学方法，在不牺牲生成质量的前提下显著加速扩散模型采样。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50209)

### MIT DefectNet：基于 2000 种半导体材料光谱数据预测晶格缺陷

可从振动光谱直接预测替代点缺陷的化学类型和浓度，在 56 种元素中展现良好泛化能力。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50122)

### MIT VibeGen：首个端到端动态蛋白质生成模型

实现序列与振动动力学的双向映射，设计的蛋白质可折叠为稳定且新颖的结构。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50061)

### Warwick 大学 RAVEN：AI 发现 118 颗新系外行星

在包含 1361 个预分类 TESS 候选体的外部测试集上达到 91% 总体准确率。

> 🔗 [HyperAI 报道](https://hyper.ai/en/news/50073)

### 小型视觉-语言模型用于机器人任务规划

多模态行为树生成方法，结合视觉和语言理解帮助机器人执行复杂任务。

> 🔗 来源：Global AI Weekly Issue 141

---

## 模型 Coding 能力榜单

> 数据来源：[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)（更新于 2026.03.23）、[Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)（更新于 2026.04.09）

### LiveCodeBench 排名（竞赛编程能力）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | **83.1%** |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |
| 6 | Claude Sonnet 4.6 | 72.4% |
| 7 | GPT oss 120b / 20b | 69.0% |
| 8 | Gemini 2.5 Pro | 69.0% |
| 9 | DeepSeek-R1 | 64.3% |

### SWE-Bench Verified 排名（Agentic 代码修复）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Sonnet 4.5** | **82.0%** |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |
| 6 | Gemini 3 Pro | 76.2% |
| 7 | GPT 5.1 | 76.3% |
| 8 | GPT-5 | 74.9% |
| 9 | Claude Opus 4.1 | 74.5% |
| 10 | Claude 4 Sonnet | 72.7% |

### Arena.ai Code 排名（人类盲评 Agentic Coding）

> 更新于 2026.04.09，共 231,158 票，60 模型

| Rank | 模型 | Elo Score | 价格 (input/output per M) |
|------|------|-----------|---------------------------|
| 1 | Claude Opus 4.6 (thinking) | 1548 | $5 / $25 |
| 2 | Claude Opus 4.6 | 1542 | $5 / $25 |
| 3 | Muse Spark ⭐ 新 | 1530 | $0.95 / $3.15 |
| 4 | Claude Sonnet 4.6 | 1521 | $3 / $15 |
| 5 | Claude Opus 4.5 (thinking) | 1490 | $5 / $25 |
| 6 | Claude Opus 4.5 | 1466 | $5 / $25 |
| 7 | GPT-5.4 (high) | 1457 | $2.50 / $15 |
| 8 | Gemini 3 Pro | 1456 | $2 / $12 |
| 9 | Qwen3.5-max-preview | 1453 | $0.33 / $1.95 |
| 10 | Kimi K2.5 (thinking) | 1439 | $0.39 / $1.75 |

**关键洞察：**
- Anthropic 的 Claude 系列在 SWE-Bench 和 Arena Code 中占据绝对主导地位
- **Muse Spark 以极低价格 ($0.95/$3.15) 冲入 Code Arena 前 3**，性价比突出
- **Kimi K2 Thinking 在 LiveCodeBench 以 83.1% 高居榜首**——开源阵营的竞赛编程能力已经超越所有闭源模型
- Qwen3.5 和 Kimi K2.5 在开源/低价区间表现强劲

### 工具调用能力排名（BFCL）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | GPT-4.5 | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

---

## 主流模型费率速查表

> 数据来源：[Vellum](https://vellum.ai/best-llm-for-coding)，价格为 API 调用价格 (per 1M tokens)

| 模型 | 上下文窗口 | 输入价格 | 输出价格 | 速度 | 延迟 |
|------|-----------|---------|---------|------|------|
| **Claude Opus 4.6** | 200K (1M beta) | $5 | $25 | 67 t/s | 1.6s |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 t/s | 0.73s |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 t/s | 0.003s |
| GPT 5.2 | 400K | $1.5 | $14 | 92 t/s | 0.6s |
| Gemini 3 Pro | 10M | $2 | $12 | 128 t/s | 30.3s |
| Gemini 2.5 Pro | 1M | $1.25 | $10 | 191 t/s | 30s |
| Claude Sonnet 4.5 | 200K | $3 | $15 | 69 t/s | 31s |
| Kimi K2 Thinking | 256K | $0.6 | $2.5 | 79 t/s | 25.3s |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 t/s | 4s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.1 | 33 t/s | 4s |
| Llama 4 Maverick | 10M | $0.2 | $0.6 | 126 t/s | 0.45s |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 t/s | 0.33s |
| Gemma 3 27b | 128K | $0.07 | $0.07 | 59 t/s | 0.72s |
| OpenAI o3-mini | 200K | $1.1 | $4.4 | 214 t/s | 14s |
| GPT-5.4 (high) | - | $2.50 | $15 | - | - |
| **Muse Spark** | - | **$0.95** | **$3.15** | - | - |

**性价比分析：**
- 💰 **极致低价**：Gemma 3 27b ($0.07/$0.07)、Llama 4 Scout ($0.11/$0.34)——适合批量处理
- 🏆 **高性能最佳性价比**：Kimi K2 Thinking ($0.6/$2.5) 在 LiveCodeBench 拿下第一；Muse Spark ($0.95/$3.15) Code Arena 第三
- 🚀 **旗舰级**：Claude Opus 4.6 ($5/$25) 综合最强；Gemini 3 Pro ($2/$12) 兼具超大上下文和竞争力价格
- ⚡ **低延迟**：GPT-5.3 Codex (0.003s)、Llama 4 Scout (0.33s)

---

## 行业生态速报

| 事件 | 概要 |
|------|------|
| **OpenAI $122B 融资** | 史上最大科技融资，估值 $852B。ChatGPT 9 亿周活，月收入 $20 亿，API 每分钟处理 150 亿 token |
| **Cognichip $60M 融资** | 用 AI 设计芯片，可将芯片设计周期缩短一半以上、成本降低 75%+ |
| **Anthropic IPO 准备中** | 年化收入达 $300 亿，3 月单月增长 58% |
| **Spotify AI 播放列表升级** | AI 混合播放列表新增播客内容支持 |
| **Anthropic 支持 Windows** | Claude 桌面端计算机控制功能扩展至 Windows |
| **OpenAI 收购 TBPN** | 收购科技脱口秀，拓展 AI 媒体生态 |
| **Amazon AI 使用影响核心业务** | Amazon 高管承认大量 AI 应用对电商网站功能和用户体验产生了干扰 |
| **World Labs Marble 1.1** | World Labs 发布升级的 Marble 1.1 和 Marble 1.1-Plus 模型 |

---

## 编辑推荐阅读

- **[Anthropic Project Glasswing 官方页面](https://www.anthropic.com/glasswing)** — AI 网络安全防御的里程碑
- **[Cursor 3.0 Blog](https://cursor.com/blog/cursor-3)** — 面向代理时代的开发工具革新
- **[Meta Muse Spark 技术博客](https://ai.meta.com/blog/introducing-muse-spark-msl/)** — Meta 的 AI 重启之作
- **[Is RAG Still Needed?](https://globalai.community/weekly/141/)** — RAG vs 长上下文窗口的实践选择指南

---

> **信息源声明：** 本周报信息综合自 [AI-Weekly.ai](https://ai-weekly.ai/category/newsletter/)、[Global AI Community Weekly](https://globalai.community/weekly/141/)、[FutureTools](https://futuretools.beehiiv.com/)、[HyperAI](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum Coding Leaderboard](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/) 等公开来源。所有 URL 均指向原始发布方，未经编造。
>
> 生成日期：2026-04-11
