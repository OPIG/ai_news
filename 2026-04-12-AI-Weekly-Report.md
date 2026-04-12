# AI 技术周报 | 2026.04.06 - 2026.04.12

> 面向研发人员的 AI 领域一周要闻精选，约 20 分钟阅读。

---

## 目录

1. [重磅头条](#重磅头条)
2. [Anthropic 动态](#anthropic-动态)
3. [OpenAI 动态](#openai-动态)
4. [Google / DeepMind 动态](#google--deepmind-动态)
5. [Meta 动态](#meta-动态)
6. [开发工具与工程实践](#开发工具与工程实践)
7. [Cursor Changelog](#cursor-changelog)
8. [模型 Coding 能力榜单与费率](#模型-coding-能力榜单与费率)
9. [开源模型与框架](#开源模型与框架)
10. [AI 安全与治理](#ai-安全与治理)
11. [AI for Science](#ai-for-science)
12. [值得关注的研究论文](#值得关注的研究论文)

---

## 重磅头条

### 1. Anthropic 发布 Project Glasswing —— 用未发布前沿模型 Mythos Preview 大规模修复关键软件漏洞

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等十余家科技巨头，发起了 **Project Glasswing** 计划。其核心武器是一款未公开发布的前沿模型 **Claude Mythos Preview**，该模型在漏洞发现能力上已超越除极少数顶尖安全专家之外的所有人类。

**关键技术成果：**
- 发现 OpenBSD 中一个 **27 年历史**的远程崩溃漏洞
- 发现 FFmpeg 中一个 **16 年历史**的漏洞——自动化测试曾在该行代码上执行了 500 万次却从未触发
- 自主发现并串联 Linux 内核多个漏洞，实现从普通用户到完全控制的权限提升
- 在 CyberGym 基准上达到 **83.1%**，对比 Opus 4.6 的 66.6%
- SWE-bench Verified 达到 **93.9%**（Opus 4.6 为 80.8%）；SWE-bench Pro 达到 **77.8%**（Opus 4.6 为 53.4%）

Anthropic 承诺为该计划提供价值 **1 亿美元**的模型使用额度，并向 Linux Foundation / Apache 等开源安全组织捐赠 400 万美元。Mythos Preview 不会公开发布，其 API 价格为 $25/$125 per M tokens（input/output）。

🔗 [Anthropic Project Glasswing 官方公告](https://www.anthropic.com/glasswing)

---

### 2. OpenAI 完成史上最大融资：$122B，估值 $852B

OpenAI 完成了科技史上最大的单轮融资，金额 **1220 亿美元**，投后估值 **8520 亿美元**。

**核心数据：**
- ChatGPT 周活跃用户超 **9 亿**，付费用户 **5000 万**
- 月收入已达 **20 亿美元**
- API 每分钟处理超 **150 亿 tokens**
- 企业收入占比超 40%

投资方包括 Amazon、Nvidia、SoftBank、a16z、D.E. Shaw 等。首次通过银行渠道向个人投资者开放，募集逾 30 亿美元。Sam Altman 表示公司正构建一个统一的"AI SuperApp"，整合 ChatGPT、Codex、浏览和 Agent 能力。

🔗 [OpenAI 官方公告](https://openai.com/index/accelerating-the-next-phase-ai/)

---

### 3. Vibe Coding 效应：App Store 新 App 数量暴涨 84%

据 The Information 报道，2026 年 Q1 全球 App Store 新发布应用数量同比增长 **84%**——这与此前 2016-2024 年间新 App 数量下降 48% 的趋势形成鲜明对比。

**驱动因素：**
- Claude Code、Codex 等工具让非程序员也能通过自然语言构建可用 App
- 仅 Replit 用户在过去数月就向 App Store 发布了近 **5000** 个应用
- 新增应用多集中在生产力、图片/视频、天气类
- 但同时引发了低质量 App 泛滥、发现困难等问题

🔗 [The Information 报道](https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter)

---

## Anthropic 动态

### Claude Mythos Preview 系统卡发布
Anthropic 发布了 Mythos Preview 的完整系统卡，详细描述了其能力、安全属性和限制。该模型在多项基准上大幅领先 Opus 4.6：
- GPQA Diamond: 94.6% (vs 91.3%)
- Humanity's Last Exam (with tools): 64.7% (vs 53.1%)
- BrowseComp: 86.9% (vs 83.7%，且仅用 1/5 tokens)
- OSWorld-Verified: 79.6% (vs 72.7%)

🔗 [Claude Mythos Preview 系统卡 (PDF)](https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf)

### Anthropic 与 Google/Broadcom 扩展合作，获取数 GW 级算力
4 月 6 日，Anthropic 宣布与 Google 和 Broadcom 扩展合作伙伴关系，将获得 **多个吉瓦级**的下一代计算资源，用于训练和推理更强大的模型。

🔗 [合作公告](https://www.anthropic.com/news/google-broadcom-partnership-compute)

### Claude Cowork 推出企业级功能
Claude Cowork 新增企业级控制、使用分析和 Zoom 集成，支持团队工作流。

🔗 [Claude Cowork 博客](https://claude.com/blog/cowork-for-enterprise)

### Anthropic 代码泄露事件回顾
3 月底，Anthropic 因打包错误意外将 Claude Code 的近 **2000 个文件、50 万行**源代码推送至公开注册表。泄露代码包含未发布的功能标志，如跨会话学习迁移、持久助手（用户空闲时持续工作）和远程控制功能。Anthropic 声明为"打包问题而非安全漏洞"，未涉及客户数据。

🔗 [Axios 报道](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)

---

## OpenAI 动态

### OpenAI 发布《智能时代产业政策》白皮书
OpenAI 不仅在构建模型，还在积极塑造政策讨论。本周发布了题为 **"Industrial Policy for the Intelligence Age"** 的政策文件，主要建议包括：
- 建立公共财富基金，让公民分享 AI 驱动的经济增长
- 激励雇主试行四天工作制
- 主动衡量 AI 对工资和就业的影响，设定自动触发的保障机制
- 加速电网建设以支撑 AI 基础设施

🔗 [OpenAI 政策文件](https://share.google/dTkD67r5owqGwIQGs)

### ChatGPT Pro 计划调整
OpenAI 推出 $100/月的 ChatGPT Pro 方案，Codex 使用额度显著高于 Plus 方案。

### OpenAI 发布 Prism
AI 驱动的科学论文审查工具，旨在提升论文评审和可复现性。

### OpenAI 收购 TBPN
收购科技脱口秀 TBPN，拓展 AI 媒体生态。

---

## Google / DeepMind 动态

### Google 发布 Gemma 4 开源模型
Google 发布了面向推理任务和自主 Agent 工作流的 **Gemma 4** 开源模型系列。其中 **Gemma-4-31B-it** 支持最高 256K 上下文，能力与 Qwen 3.5 397B 相当。

🔗 [Google Gemma 4 博客](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)

### Google AI Edge Eloquent —— 离线 AI 听写应用
Google 悄然发布了一款免费的离线优先 iOS 听写应用 **"Google AI Edge Eloquent"**，使用基于 Gemma 的本地语音识别模型。支持实时转录、自动过滤填充词，提供"要点"、"正式"、"简短"等多种风格选项。可完全关闭云模式，仅使用本地处理。

### Google Finance AI 改版全球化
Google Finance 的 AI 改版扩展至 100+ 国家，内置 Gemini 聊天机器人、新图表工具和升级的新闻推送。

### Gemini App 新增笔记功能和 3D 模型
- 笔记功能集成至 Gemini App，与 NotebookLM 同步
- 对话中嵌入交互式仿真和动态模型

🔗 [Gemini 笔记](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) | [3D 模型](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)

---

## Meta 动态

### Meta 发布 Muse Spark，重回 AI 竞争
Meta Superintelligence Labs 推出首个重组后的旗舰模型 **Muse Spark**，已驱动 Meta AI 应用和网站（美国），即将扩展至 WhatsApp、Instagram、Facebook、Messenger 和智能眼镜。

**核心特性：**
- "Purpose-built" 为 Meta 产品生态设计，类似 Gemini 之于 Google
- 支持文本和图像输入
- 可同时运行多个 AI 子 Agent 并行处理查询
- 提供 "Instant" 快速模式和 "Thinking" 深度推理模式
- 覆盖科学、数学、健康等复杂问题领域

在 Arena.ai 综合排行榜上，Muse Spark 初登即排名第 3。

🔗 [The Verge 报道](https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout)

---

## 开发工具与工程实践

### Atlassian 推出 AI 可视化工具和第三方 Agent
- **Remix**（开放测试版）：将 Confluence 数据转化为图表和视觉资产
- 三个基于 MCP 的第三方 Agent：
  - Lovable：将想法变成原型
  - Replit：将技术文档转化为起步应用
  - Gamma：生成演示文稿

🔗 [TechCrunch 报道](https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/)

### Journey —— 可复用 AI Agent 注册表
将 system prompt、技能、工具配置和代码打包为可安装、版本化的 bundle。支持 CLI / MCP / API 安装到 Claude Code、Cursor、Cline 等。安全扫描、开源。

### Kubbi —— AI Agent 安全数据交接层
为 Agent 间或 Agent 与人之间创建临时加密链接传递敏感数据，支持 MCP/A2A、Python/TS SDK 和 REST API，AES-256 加密，自动密钥轮换。

### Microsoft Agent Framework 更新
Python SDK 新增 Code Skills 能力：可完全用代码定义技能，支持脚本执行和审批流程。

🔗 [Microsoft Agent Framework 文档](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/)

---

## Cursor Changelog

### 📦 2026-04-08：Bugbot 重大更新

**Bugbot Learned Rules（学习规则）：**
- Bugbot 可从 PR 上的反馈信号中学习，自动生成规则并应用于后续代码审查
- 自动提升有效规则、禁用无用规则
- 管理入口：[Bugbot 控制台](https://cursor.com/dashboard/bugbot/repository-rules)

**Bugbot MCP 支持：**
- 可为 Bugbot 添加 MCP 服务器，在代码审查时获取额外上下文（Teams/Enterprise 计划）

**Bugbot 核心改进：**
- 解决率提升至 **78%**
- 新增 "Fix All" 一键应用多个修复
- 重新设计设置页面，分离个人和团队设置
- Autofix 仅在发现足够严重时才运行，且仅使用相关规则
- 改进 CI 检查可靠性和进度消息

🔗 [Cursor Changelog 2026-04-08](https://cursor.com/changelog/04-08-26)

---

### 📦 2026-04-02：Cursor 3.0

**Agents Window（Agent 窗口）：**
- 全新界面，支持跨仓库、跨环境**并行运行多个 Agent**（本地/worktree/云端/SSH）
- 快捷键：`Cmd+Shift+P -> Agents Window`

**Design Mode（设计模式）：**
- 在 Agent Window 中可直接在浏览器标注和定位 UI 元素
- 快捷键：`⌘+Shift+D` 切换，`Shift+拖动` 选区，`⌘+L` 添加到对话

**新命令：**
- `/worktree` —— 在独立 git worktree 中隔离变更
- `/best-of-n` —— 同一任务在多模型间并行运行、对比结果

**其他亮点：**
- 大文件 diff 渲染性能大幅提升
- 新增 `Await` 工具，让 Agent 等待后台命令完成或特定输出
- 浏览器自动化工具优化，新增截图坐标点击作为 fallback
- Explorer 子 Agent 启动时间优化
- 合并 Early Access 为 Nightly 轨道

🔗 [Cursor 3.0 公告](https://cursor.com/changelog/3-0) | [Cursor Blog](https://cursor.com/blog/cursor-3)

---

### 📦 2026-03-25：自托管云 Agent

支持在企业自有基础设施中运行云 Agent，代码、构建产物和密钥全部留在内部网络。具备与 Cursor 托管云 Agent 相同的能力：隔离 VM、完整开发环境、多模型、插件等。

🔗 [自托管云 Agent 文档](https://cursor.com/docs/cloud-agent/self-hosted)

---

### 📦 2026-03-19：Composer 2

Cursor 推出前沿编码性能模型 **Composer 2**：
- **Standard**: $0.50/M input, $2.50/M output
- **Fast（默认）**: $1.50/M input, $7.50/M output

🔗 [Composer 2 公告](https://cursor.com/blog/composer-2) | [CursorBench 评测](https://cursor.com/blog/cursorbench)

---

### 📦 2026-03-11：30+ 新插件

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等 30+ 合作插件。大多数插件包含 MCP，云 Agent 可在手动或自动化触发时使用。

🔗 [Cursor 插件市场](https://cursor.com/marketplace)

---

## 模型 Coding 能力榜单与费率

> 数据来源：[Vellum Best LLM for Coding](https://vellum.ai/best-llm-for-coding)（更新至 2026-03-23）、[Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)（2026-04-09）

### SWE-bench Verified（Agentic Coding）Top 10

| 排名 | 模型 | 得分 |
|------|------|------|
| 🥇 | **Claude Mythos Preview** | **93.9%** |
| 🥈 | Claude Sonnet 4.5 | 82.0% |
| 🥉 | Claude Opus 4.5 | 80.9% |
| 4 | Claude Opus 4.6 | 80.8% |
| 5 | GPT 5.2 | 80.0% |
| 6 | Claude Sonnet 4.6 | 79.6% |
| 7 | Gemini 3 Pro | 76.2% |
| 8 | GPT 5.1 | 76.3% |
| 9 | GPT-5 | 74.9% |
| 10 | Claude Opus 4.1 | 74.5% |

### LiveCodeBench（竞赛编程）Top 5

| 排名 | 模型 | 得分 |
|------|------|------|
| 🥇 | **Kimi K2 Thinking** | **83.1%** |
| 🥈 | Gemini 3 Pro | 79.7% |
| 🥉 | Grok 3 Beta | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### Arena.ai Code Leaderboard（用户盲评）Top 10

| 排名 | 模型 | Elo 分 | 价格 (Input/Output per M) |
|------|------|--------|--------------------------|
| 1 | claude-opus-4-6-thinking | 1548 | $5 / $25 |
| 2 | claude-opus-4-6 | 1542 | $5 / $25 |
| 3 | kimi-k2.5 (Z.ai) | 1530 | $0.95 / $3.15 |
| 4 | claude-sonnet-4-6 | 1521 | $3 / $15 |
| 5 | claude-opus-4-5 (thinking) | 1490 | $5 / $25 |
| 6 | claude-opus-4-5 | 1466 | $5 / $25 |
| 7 | gpt-5.4-high | 1457 | $2.50 / $15 |
| 8 | gemini-3-pro | 1456 | $2 / $12 |
| 9 | qwen3.5-max-preview | 1453 | $0.33 / $1.95 |
| 10 | kimi-k2.5-thinking | 1439 | $0.39 / $1.75 |

### 主流 Coding 模型费率对比

| 模型 | 上下文窗口 | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|------|-----------|-----------|------------|-----------|------|
| **Claude Opus 4.6** | 200K | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.50 | $14 | 92 | 0.6s |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.60 | $2.50 | 79 | 25.3s |
| **Claude Sonnet 4.5** | 200K | $3 | $15 | 69 | 31s |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.10 | 33 | 4s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **OpenAI o3-mini** | 200K | $1.10 | $4.40 | 214 | 14s |
| **Llama 4 Scout** | 10M | $0.11 | $0.34 | 2600 | 0.33s |

**关键观察：**
- Anthropic 模型系列在 **Agentic Coding（SWE-bench）** 和 **Arena Code 盲评** 中全面领先
- **Kimi K2 Thinking** 在竞赛编程（LiveCodeBench）中以 83.1% 夺冠，且价格仅 $0.60/$2.50
- **Gemini 3 Pro** 以 10M 上下文窗口和均衡的编码能力成为长上下文场景首选
- 性价比之选：**DeepSeek V3** ($0.27/$1.10)、**Llama 4 Scout** ($0.11/$0.34)

🔗 [Vellum 完整榜单](https://vellum.ai/best-llm-for-coding) | [Arena.ai Code 排行榜](https://arena.ai/leaderboard/code)

---

## 开源模型与框架

### Cohere 开源转录模型 Chandra-OCR-2
Cohere 发布开源转录模型，**Chandra-OCR-2** 视觉语言模型可在复杂场景下实现精准 OCR 解析。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50398)

### dots.mocr —— SOTA OCR 模型
华中科技大学与小红书联合开源的多模态文档解析工具 **dots.mocr**，突破传统 OCR 限制，实现文本、图表、表格的统一结构化处理，支持 SVG 代码转换。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50104)

### Mistral 开源语音模型 Voxtral-4B-TTS-2603
仅需 3 秒音频即可实现语音克隆，为 TTS 领域带来新的轻量级选择。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50240)

### Alibaba HappyHorse-1.0 视频生成模型
Alibaba 匿名发布的视频生成模型 HappyHorse-1.0 迅速登顶 text-to-video 和 image-to-video 性能排行榜。

### World Labs 发布 Marble 1.1 / 1.1-Plus
升级版 3D 世界模型。

### Microsoft MAI-Transcribe-1
微软在 Foundry AI 平台推出新的多语言语音转录模型。

🔗 [微软公告](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/)

---

## AI 安全与治理

### AI Agent 2 小时攻破 McKinsey 聊天机器人
安全初创公司 CodeWall 进行的红队实验中，自主 AI Agent 仅用 **2 小时**即获得 McKinsey 内部聊天机器人平台的完整读写权限，暴露数千万条聊天记录和数十万敏感文件。该测试为合规的安全评估，漏洞已迅速修补，但凸显了 **AI Agent 以机器速度自动化攻击其他 AI 系统**的网络安全隐患。

🔗 [Global AI Community 报道](https://globalai.community/weekly/141/)

### Amazon 承认大规模 AI 使用冲击核心业务
Amazon 在内部工程师会议中承认，其电商平台对 AI 的广泛应用已对购物网站功能和用户体验造成负面影响，公司正聚焦解决这些问题。

### Anthropic 研究：建筑师和工程师是最可被 AI 自动化的职业
Anthropic 研究表明，LLM 可将建筑和工程等专业的任务完成时间缩短一半，将显著重塑这些行业的效率和工作角色。

🔗 [Anthropic Economic Index](https://www.anthropic.com/news)

---

## AI for Science

### MIT DRiffusion —— 突破扩散模型采样延迟瓶颈
MIT 提出 **DRiffusion** 草稿-精炼扩散模型，结合系统级和数学方法优势，实现 **1.4-3.7 倍**推理加速，且不牺牲生成质量。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50209)

### Cornell EMSeek —— 电子显微镜多 Agent 平台
将电子显微镜图像转化为材料科学洞察，仅需 **2-5 分钟/图像**（比专家工作流快 50 倍），分割精度约为 Segment Anything 的 2 倍。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50298)

### MIT VibeGen —— 首个端到端动态蛋白质生成模型
MIT 与 CMU 提出 VibeGen，实现序列生成与振动动力学预测的双向映射，设计的蛋白质可折叠为稳定且新颖的结构。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50061)

### MIT DefectNet —— 基于 2000 种半导体材料预测替换缺陷
可直接从振动光谱预测替换点缺陷的化学类型和浓度，在含 56 种元素的未见晶体上展现良好泛化能力。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50122)

### 华威大学 RAVEN —— AI 发现 118 颗新系外行星
新型 TESS 候选天体筛选流程，在 1361 个预分类候选天体上达到 **91%** 总体准确率。

🔗 [HyperAI 报道](https://hyper.ai/en/news/50073)

---

## 值得关注的研究论文

### 多模态行为树生成：用于机器人任务规划的小型视觉语言模型
结合视觉和语言理解帮助机器人在真实场景中有效解释和执行任务，使用紧凑模型增强效率和适应性。

### AutoTraces：基于多模态 LLM 的自回归轨迹预测
利用多模态 LLM 进行自回归轨迹预测，在需要准确轨迹预测的应用中表现出色。

### RAG 是否仍然需要？
Martin Keen 对比了 RAG 与长上下文窗口的差异，讨论向量数据库、语义搜索和 embedding 模型如何影响 AI 性能，帮助选择最佳方案。

### LangSmith 多模态评估器
LangSmith UI 新增多模态评估器支持，可评估涉及附件和 base64 多模态内容的交互。

---

## 其他值得关注

| 事件 | 详情 |
|------|------|
| **Spotify AI 播放列表升级** | AI 播放列表功能现支持混入播客内容 |
| **CapCut Dreamina Seedance 2.0** | 在美国推出免费试用和大幅折扣的 Pro 方案 |
| **Perplexity Plaid 集成** | 用户可连接银行账户、信用卡和贷款查看财务全貌 |
| **Upwork × ChatGPT** | 通过 ChatGPT 直接发现和雇佣自由职业者 |
| **Anthropic Windows 支持** | Claude 桌面端计算机控制功能扩展至 Windows |
| **Cognichip 融资 $60M** | 用 AI 设计芯片，目标将芯片设计周期缩短一半以上、成本降低 75%+ |
| **Qwen 3.5 27B 蒸馏 Claude 4.6 Opus** | HyperAI 提供一键部署教程，平衡高质量输出与低门槛部署 |

---

## 编辑荐读

**本周最值得工程师关注的 3 件事：**

1. **Project Glasswing & Mythos Preview** —— AI 网络安全能力的拐点时刻。SWE-bench Verified 93.9% 意味着代码理解能力已进入新层次。关注未来数月 safeguard 如何落地。
2. **Cursor 3.0 Agent Window** —— 多 Agent 并行、worktree 隔离、best-of-n 对比，重新定义了 AI 辅助开发的交互模式。如果你还停留在单对话模式，值得升级体验。
3. **Vibe Coding 效应** —— App Store 新应用暴涨 84% 不仅是个统计数字，它标志着软件开发门槛的根本性降低。对专业开发者而言，差异化和质量将成为新的竞争维度。

---

*本周报信息整合自以下来源：[AI-Weekly.ai](https://ai-weekly.ai/category/newsletter/)、[Global AI Community](https://globalai.community/weekly/141/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/)。*

*生成日期：2026-04-12*
