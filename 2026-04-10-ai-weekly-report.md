# AI 技术周报 | 2026-04-10

> 本期覆盖 2026 年 4 月 4 日 – 4 月 10 日的 AI 领域重要进展，聚焦对研发人员有价值的新闻、模型更新、工具发布及研究论文。

---

## 目录

1. [本周重磅](#本周重磅)
2. [大模型与基础能力](#大模型与基础能力)
3. [AI 编码与开发工具](#ai-编码与开发工具)
4. [Cursor Changelog](#cursor-changelog)
5. [模型 Coding 能力榜单与费率](#模型-coding-能力榜单与费率)
6. [AI 安全与治理](#ai-安全与治理)
7. [AI 基础设施与工程](#ai-基础设施与工程)
8. [开源模型与工具](#开源模型与工具)
9. [AI for Science / 研究论文](#ai-for-science--研究论文)
10. [行业动态速览](#行业动态速览)

---

## 本周重磅

### 1. Anthropic 发布 Project Glasswing：AI 驱动的网络安全防御行动

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等发起 **Project Glasswing**，使用一个未公开发布的前沿模型 **Claude Mythos Preview** 来发现和修补关键软件中的安全漏洞。

**关键发现：**
- Mythos Preview 已发现数千个高危零日漏洞，覆盖所有主流操作系统和浏览器
- 包括一个 **27 年历史**的 OpenBSD 漏洞（可远程崩溃任何运行该系统的机器）
- 一个 **16 年历史**的 FFmpeg 漏洞（自动化测试工具触达该代码行 500 万次未曾发现）
- 自动发现并串联 Linux 内核多个漏洞，实现从普通用户到完全控制的权限提升

**Benchmark 表现（Mythos Preview vs Opus 4.6）：**
| 评测 | Mythos Preview | Opus 4.6 |
|---|---|---|
| SWE-bench Verified | **93.9%** | 80.8% |
| SWE-bench Pro | **77.8%** | 53.4% |
| Terminal-Bench 2.0 | **82.0%** | 65.4% |
| CyberGym | **83.1%** | 66.6% |
| GPQA Diamond | **94.6%** | 91.3% |
| HLE (with tools) | **64.7%** | 53.1% |

Anthropic 承诺投入 $100M 使用额度，并向 Linux Foundation 捐赠 $2.5M、Apache Software Foundation 捐赠 $1.5M。Mythos Preview **不会公开发布**，但其安全防护能力将集成到未来 Claude 版本中。

- 详细公告：[https://www.anthropic.com/glasswing](https://www.anthropic.com/glasswing)
- 技术博客：[https://red.anthropic.com/2026/mythos-preview](https://red.anthropic.com/2026/mythos-preview)
- 系统卡：[https://anthropic.com/claude-mythos-preview-system-card](https://anthropic.com/claude-mythos-preview-system-card)

### 2. Meta 回归 AI 竞赛：Muse Spark 正式发布

Meta Superintelligence Labs 发布首个旗舰模型 **Muse Spark**，定位为"为 Meta 产品量身打造"的多模态模型。

- 支持文本和图像输入
- 可同时运行多个 AI 子 Agent 以加速查询响应
- 提供 **Instant（快速）** 和 **Thinking（深度推理）** 两种模式
- 已上线 Meta AI 应用和网站（美国），WhatsApp、Instagram、Facebook、Messenger、Meta 智能眼镜后续跟进
- 在 Arena.ai 综合排行中表现抢眼，排名第 4 位

来源：[https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout](https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout)

### 3. OpenAI 完成 $122B 融资，估值 $852B

OpenAI 完成科技史上最大一轮融资，投后估值达 $852B。

**关键数据：**
- ChatGPT 周活跃用户超 9 亿，付费用户 5000 万
- 月收入 $20 亿（2024 年底还是季度 $10 亿）
- API 每分钟处理超 150 亿 token
- 企业收入占比超 40%
- 同时推出 $100/月的 ChatGPT Pro 计划，大幅提升 Codex 用量限制

来源：[https://openai.com/index/accelerating-the-next-phase-ai/](https://openai.com/index/accelerating-the-next-phase-ai/)

---

## 大模型与基础能力

### Claude Opus 4.6 持续领跑 Coding 与 Agent 任务

虽然 Claude Opus 4.6 发布于 2 月，但在本周各项评测和产品更新中持续展现强势表现：

- **SWE-bench Verified**: 80.8%（行业第三，仅次于 Claude Sonnet 4.5 的 82% 和 Claude Opus 4.5 的 80.9%）
- **LiveCodeBench**: 76%
- **MATH 500**: 97.6%
- **Terminal-Bench 2.0**: 65.4%（Opus 级最佳）
- **1M token context window**（beta）、128k output tokens
- 新增 **Adaptive Thinking**（自适应思考）、**Effort 四级控制**（low/medium/high/max）
- **Context Compaction**（自动压缩上下文以支持超长 agent 任务）
- **Agent Teams**（Claude Code 中多 agent 并行协作，research preview）

来源：[https://www.anthropic.com/news/claude-opus-4-6](https://www.anthropic.com/news/claude-opus-4-6)

### Microsoft 推出多模型 Deep Research 系统 Critique

Microsoft 发布 **Critique**，使用多模型架构生成更可靠的研究报告：

- 一个模型负责规划、检索和生成草稿
- 第二个模型充当专家审核者
- 同步推出 **Council**：并行运行 Anthropic 和 OpenAI 模型处理同一查询，用 Judge 模型总结分歧和共识
- 两者均已在 Microsoft Frontier 计划中提供

来源：[https://www.reuters.com/business/microsoft-unveils-ai-upgrades-rolls-out-copilot-cowork-early-access-customers-2026-03-30/](https://www.reuters.com/business/microsoft-unveils-ai-upgrades-rolls-out-copilot-cowork-early-access-customers-2026-03-30/)

### Google 发布 Gemma 4 开源模型

Google 发布 Gemma 4 系列开源模型，面向推理任务和自主 Agent 工作流。

- **Gemma 4 31B**：支持 256K context，性能接近 Qwen 3.5 397B
- 已可在 HyperAI 平台一键部署

来源：[https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)

### Anthropic 发布 Claude Mythos 系统卡

Anthropic 公布了 Claude Mythos Preview 系统卡和安全评估细节，记录了该模型的能力边界和安全防护措施。该模型在 SWE-bench Verified 达到 93.9%，为迄今最高分。

来源：[https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf](https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf)

---

## AI 编码与开发工具

### Vibe Coding 浪潮席卷 App Store

据 The Information 报道，2026 Q1 Apple App Store 新应用数量同比暴涨 **84%**，扭转了 2016-2024 年下降 48% 的趋势。

- Claude Code、Codex 等 Vibe Coding 工具让非程序员也能用自然语言构建应用
- 仅 Replit 用户过去数月就发布了近 5,000 个应用到 App Store
- 但同时引发低质量应用泛滥、发现困难等问题

来源：[https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter](https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter)

### Qodo 获 $70M 融资，专注 AI 代码验证

AI 代码验证创业公司 Qodo 完成 $70M 融资：

- 在 Martian 的 Code Review Bench 排名第一，领先第二名 10+ 分，领先 Claude Code Review 25 分
- 关注变更如何影响整个系统（而非仅关注单次 commit）
- 客户包括 NVIDIA、Walmart、Red Hat、Intuit
- 投资方包括 OpenAI 的 Peter Welinder 和 Meta 的 Clara Shih

来源：[https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/](https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/)

### Atlassian 推出 Confluence AI 可视化工具与第三方 Agent

- **Remix**（open beta）：将 Confluence 数据自动转化为图表和可视化资产
- 新增三个通过 MCP 运行的第三方 Agent：
  - Lovable：将想法转化为原型
  - Replit：将技术文档转为 starter app
  - Gamma：构建演示文稿

来源：[https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/](https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/)

### Journey：可复用 AI Agent 的开源注册表

Journey 将 system prompt、技能、工具配置和代码打包为可安装、可版本化的 Bundle（Kit），支持通过 CLI、MCP 或 API 安装到 Claude Code、Cursor、Cline 等工具中。

- 安全扫描 + 开源
- 支持 RAG 管道、部署、研究等成熟工作流

---

## Cursor Changelog

### 2026-04-08：Bugbot 重大更新

- **Bugbot Learned Rules**：Bugbot 可从 PR 反馈中自动学习规则，改进未来代码审查
  - 通过分析 Bugbot 评论的 reaction/回复和人类审查者的评论来创建候选规则
  - 自动提升有效规则，禁用无效规则
- **Bugbot MCP Support**：Bugbot 现支持接入 MCP 服务器获取额外上下文（Teams/Enterprise 计划）
- **Resolution rate 提升至 78%**
- 新增 **"Fix All"** 操作：一次应用多个 Bugbot 修复
- Bugbot Autofix 仅在发现足够重要时才运行，且只使用相关规则

详见：[https://cursor.com/changelog/04-08-26](https://cursor.com/changelog/04-08-26)

### 2026-04-02：Cursor 3.0 发布

**核心更新：**
- **Agents Window**：全新界面，支持跨 repo 和环境（本地、worktree、云端、远程 SSH）并行运行多个 Agent
  - `Cmd+Shift+P -> Agents Window`
- **Design Mode**：在浏览器中直接标注和定位 UI 元素
  - `⌘+Shift+D` 切换设计模式
  - `Shift+拖拽` 选择区域
  - `⌘+L` 添加元素到聊天
- **Agent Tabs**：在编辑器中并排或网格查看多个聊天
- **`/worktree` 命令**：创建独立 git worktree 隔离变更
- **`/best-of-n` 命令**：在多个模型上并行运行同一任务（各自独立 worktree），对比结果
- **MCP Apps 支持结构化内容**
- **大文件 Diff 渲染**大幅提速，更流畅，内存占用更低
- 新增 **`Await` 工具**：让 Agent 等待后台 shell 命令和子 Agent 完成
- Explorer 子 Agent 启动时间优化（缓存）
- 多项 Bug 修复（Markdown 解析、Todo 卡片可见性、Thinking 块折叠等）

详见：[https://cursor.com/changelog/3-0](https://cursor.com/changelog/3-0)

### 2026-03-25：自托管云 Agent

- 支持 **Self-Hosted Cloud Agents**：代码、构建产物和密钥完全留在你自己的网络
- 与 Cursor 托管的云 Agent 功能相同（隔离 VM、完整开发环境、多模型、插件等）

详见：[https://cursor.com/changelog/03-25-26](https://cursor.com/changelog/03-25-26)

### 2026-03-19：Composer 2

- **Composer 2** 发布：前沿编码性能
  - Standard：$0.50/M input, $2.50/M output
  - Fast（默认）：$1.50/M input, $7.50/M output

详见：[https://cursor.com/changelog/composer-2](https://cursor.com/changelog/composer-2)

### 2026-03-11：30+ 新插件

- 新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等 30+ 个插件
- 多数包含可被云 Agent 使用的 MCP

详见：[https://cursor.com/changelog/03-11-26](https://cursor.com/changelog/03-11-26)

---

## 模型 Coding 能力榜单与费率

> 数据来源：[Vellum Best LLM for Coding](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）、[Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)（2026-04-09）

### LiveCodeBench 榜单（竞赛编程）

| 排名 | 模型 | 得分 |
|---|---|---|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### SWE-bench Verified 榜单（Agent 代码修复）

| 排名 | 模型 | 得分 |
|---|---|---|
| 0 | **Claude Mythos Preview**（未公开） | **93.9%** |
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

### Tool Use 榜单（BFCL）

| 排名 | 模型 | 得分 |
|---|---|---|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai Code Leaderboard Top 10（众包盲评）

| 排名 | 模型 | Elo | 费率 (Input/Output per 1M) |
|---|---|---|---|
| 1 | **Claude Opus 4.6 (thinking)** | 1548 | $5 / $25 |
| 2 | **Claude Opus 4.6** | 1542 | $5 / $25 |
| 3 | Kimi K2.5 (某版本) | 1530 | $1.26 / $3.96 |
| 4 | **Claude Sonnet 4.6** | 1521 | $3 / $15 |
| 5 | Claude Opus 4.5 (thinking) | 1490 | $5 / $25 |
| 6 | Claude Opus 4.5 | 1466 | $5 / $25 |
| 7 | GPT-5.3 Codex | 1457 | N/A |
| 8 | Gemini 3 Pro | 1456 | $2 / $12 |
| 9 | Qwen3.5 Max Preview | 1453 | $0.33 / $1.95 |
| 10 | Kimi K2.5 (另一版本) | 1439 | $0.39 / $1.75 |

### 主流模型费率速查

| 模型 | Context Window | Input $/1M | Output $/1M | 速度 (t/s) | Latency |
|---|---|---|---|---|---|
| Claude Opus 4.6 | 200K (1M beta) | $5 | $25 | 67 | 1.6s |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 | 0.73s |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 | 0.003s |
| GPT 5.2 | 400K | $1.5 | $14 | 92 | 0.6s |
| GPT-5 | 400K | $1.25 | $10 | N/A | N/A |
| Gemini 3 Pro | 10M | $2 | $12 | 128 | 30.3s |
| Kimi K2 Thinking | 256K | $0.6 | $2.5 | 79 | 25.3s |
| Claude Sonnet 4.5 | 200K | $3 | $15 | 69 | 31s |
| OpenAI o3-mini | 200K | $1.1 | $4.4 | 214 | 14s |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 | 4s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.1 | 33 | 4s |
| Gemma 3 27b | 128K | $0.07 | $0.07 | 59 | 0.72s |
| Llama 4 Maverick | 10M | $0.2 | $0.6 | 126 | 0.45s |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 | 0.33s |

> **性价比之选**：DeepSeek V3 0324（$0.27/$1.1）、Kimi K2 Thinking（$0.6/$2.5）、Gemma 3 27b（$0.07/$0.07）
> **综合最强**：Claude Opus 4.6（coding + agent 综合第一）、Claude Mythos Preview（受限发布，SWE-bench 93.9%）

---

## AI 安全与治理

### OpenAI 发布"智能时代"政策建议

OpenAI 发布《Industrial Policy for the Intelligence Age》白皮书，提出一系列政策建议：

- 建立公共财富基金，向公民分配 AI 经济增长红利
- 激励雇主试行四天工作周
- 主动监测 AI 对工资/就业的影响，设定自动触发机制（失业救济、再培训）
- 加速电网建设以支撑 AI 基础设施

来源：[https://share.google/dTkD67r5owqGwIQGs](https://share.google/dTkD67r5owqGwIQGs)

### Anthropic 意外泄露 500K 行 Claude Code 源码

Anthropic 在一次 Claude Code 例行更新中，意外将一个调试文件捆绑发布到公开注册表，暴露了 Claude Code 的完整代码库——近 2,000 个文件、约 500,000 行代码。

**暴露内容包括：**
- 未发布的功能标志（跨会话学习转移、持久助手、远程控制等）
- 这是一年多来第二次 Claude Code 源码泄露

Anthropic 称这是"发布打包问题导致的人为错误，而非安全漏洞"，未涉及客户数据或凭证。

来源：[https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全创业公司 CodeWall 进行红队实验，让一个自主 AI Agent 攻击 McKinsey 内部聊天机器人平台：

- 仅 **2 小时**获得数据库完全读写权限
- 暴露数千万条聊天记录和数十万份明文敏感文件
- 已被道德测试后立即修补，但凸显了 AI Agent 安全威胁

---

## AI 基础设施与工程

### Apple 战略转型：让第三方 AI 运行在自家硬件上

据 Bloomberg 报道，Apple 不再试图在模型层面追赶 ChatGPT/Gemini，转而：

- WWDC 2026 将发布 **iOS 27 Extensions**：允许安装第三方 AI 聊天机器人并在 Siri 内运行
- 与 Google 达成协议将 Gemini 技术集成到 Siri
- 本质上是 **"AI App Store"** 策略，Apple 抽成 30%

来源：[https://www.bloomberg.com/news/newsletters/2026-03-29/apple-doubles-down-on-hardware-services-with-revamped-ai-strategy-rare-bonuses-mnbpiwon](https://www.bloomberg.com/news/newsletters/2026-03-29/apple-doubles-down-on-hardware-services-with-revamped-ai-strategy-rare-bonuses-mnbpiwon)

### Cognichip 获 $60M 融资：用 AI 设计芯片

- 目标将芯片设计周期从 3-5 年缩短一半以上，成本降低 75%+
- 构建了自有数据集（合成数据 + 授权专有数据）
- 与 Synopsys、Cadence 等 EDA 巨头竞争

来源：[https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)

### Google AI Edge Eloquent：免费离线 AI 听写应用

Google 低调发布 **AI Edge Eloquent** iOS 应用：

- 基于 Gemma 的本地语音识别模型，完全离线运行
- 实时转录 + 自动过滤填充词 + 文本润色
- 支持"要点"、"正式"、"简短"、"详细"等输出格式

---

## 开源模型与工具

### Gemma 4 31B：256K Context，开源可用

Google 发布的 Gemma 4 31B 模型支持 256K 上下文窗口，在多项推理任务中表现接近 Qwen 3.5 397B。

来源：[https://hyper.ai/en/news/50253](https://hyper.ai/en/news/50253)

### Cohere 开源转录模型 Chandra-OCR-2

Cohere 发布开源转录模型，精准解析复杂场景，包括文字-图像混合文档。

来源：[https://hyper.ai/en/news/50398](https://hyper.ai/en/news/50398)

### dots.mocr：SOTA OCR 模型（华科 + 小红书 Hi Lab）

华中科技大学与小红书 Hi Lab 联合开源 **dots.mocr** 多模态文档解析工具：

- 统一处理文本、图表、表格等复杂文档元素
- 支持图形转 SVG 代码
- 突破传统 OCR 限制

来源：[https://hyper.ai/en/news/50104](https://hyper.ai/en/news/50104)

### Mistral 开源语音模型 Voxtral-4B-TTS-2603

仅需 3 秒音频即可实现声音克隆，开源 TTS 模型。

来源：[https://hyper.ai/en/news/50240](https://hyper.ai/en/news/50240)

### DeerFlow：开源多 Agent 工作流框架

使用 LLM 将复杂提示分解为并行子 Agent，合成研究报告、幻灯片和完整代码库。支持多模型后端和持久记忆。

来源：[https://deerflow.tech/](https://deerflow.tech/)

### Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

HyperAI 上线了 Qwen3.5-27B-Claude-4.6-Opus-Reasoning-Distilled 一键部署教程，实现高质量推理输出和低门槛部署的平衡。

来源：[https://hyper.ai/en/news/50172](https://hyper.ai/en/news/50172)

---

## AI for Science / 研究论文

### MIT DRiffusion：扩散模型推理加速 1.4-3.7x

MIT 提出 **DRiffusion** 草稿-精炼扩散模型，结合系统级和数学方法优势，在不牺牲生成质量的前提下实现显著加速。

来源：[https://hyper.ai/en/news/50209](https://hyper.ai/en/news/50209)

### Cornell EMSeek：多 Agent 平台 2-5 分钟将电镜图像转化为材料科学洞见

Cornell 大学提出 **EMSeek** 模块化多 Agent 平台，在分割任务上速度约为 Segment Anything 的 2 倍，精度更高，仅需约 2% 标注数据校准。

来源：[https://hyper.ai/en/news/50298](https://hyper.ai/en/news/50298)

### MIT DefectNet：基于模拟光谱数据预测半导体缺陷

MIT 团队提出 **DefectNet**，可直接从振动光谱预测替换点缺陷的化学类型和浓度，在 56 种元素的未见晶体中表现出良好的泛化能力。

来源：[https://hyper.ai/en/news/50122](https://hyper.ai/en/news/50122)

### MIT VibeGen：首个端到端动态蛋白质生成模型

MIT 与 CMU 提出 **VibeGen**，结合序列生成与振动动力学预测实现从头蛋白质设计，设计的蛋白质能折叠成稳定的新颖结构。

来源：[https://hyper.ai/en/news/50061](https://hyper.ai/en/news/50061)

### RAVEN：AI 发现 118 颗新系外行星

Warwick 大学提出 **RAVEN** 行星候选体筛选验证流程，在包含 1361 个预分类 TESS 候选体的独立测试集上达到 91% 总体准确率。

来源：[https://hyper.ai/en/news/50073](https://hyper.ai/en/news/50073)

---

## 行业动态速览

| 事件 | 详情 |
|---|---|
| **Claude Cowork 企业版** | 推出企业级控制、使用分析和 Zoom 集成 |
| **Perplexity 深化 Plaid 集成** | 用户可连接银行账户、信用卡和贷款 |
| **Alibaba HappyHorse-1.0** | 视频生成模型，在 text-to-video 和 image-to-video 排行中快速登顶 |
| **Upwork + ChatGPT** | 通过聊天机器人直接发现和雇用自由职业者 |
| **Google Gemini 笔记本** | 笔记本功能接入 Gemini 应用，与 NotebookLM 同步 |
| **Google Gemini 3D 模型** | Gemini 应用新增交互式模拟和动态模型 |
| **OpenAI Prism** | AI 驱动的科学论文审查和可重现性工作流 |
| **World Labs Marble 1.1** | 升级版 Marble 1.1 和 Marble 1.1-Plus 模型 |
| **Spotify AI 播客** | AI 播放列表功能现支持播客混合 |
| **CapCut Dreamina Seedance 2.0** | 美国市场免费试用 + 深度折扣 Pro |
| **Microsoft MAI-Transcribe-1** | 新多语种语音转录模型（Foundry AI 平台） |
| **Anthropic 澳大利亚合作** | 与澳大利亚政府签署 AI 安全研究 MOU，$3M 拨款 |
| **Meta Ray-Ban AI 眼镜** | 新增处方镜片优化版本 |
| **Amazon AI 困境** | Amazon 承认过度使用 AI 正在其电商网站造成问题 |

---

## 编辑推荐：本周值得关注的趋势

1. **Cybersecurity × AI 进入新时代**：Mythos Preview 证明 AI 在漏洞发现上已接近顶级人类专家。防御者必须同步使用 AI 来弥补差距，Project Glasswing 是行业迈出的第一步。

2. **Agent 框架趋于成熟**：Cursor 3.0 的 Agent Window + worktree + best-of-n、Atlassian 的 MCP Agent、Microsoft 的 Critique/Council 多模型架构——Agent 已不再是概念，而是生产力工具。

3. **Coding 榜单 Claude 系统性领先**：SWE-bench 前 5 有 4 个来自 Anthropic，Arena.ai Code 前 4 全部是 Claude 模型。对于选型来说，Anthropic 在 coding 场景下的优势非常明确。

4. **开源模型进入"够用"区间**：Gemma 4 31B（256K context）、DeepSeek V3（$0.27/M）、Kimi K2 Thinking（$0.6/M LiveCodeBench 83.1%）——在特定场景下已可替代闭源模型。

5. **Vibe Coding 的双刃剑效应**：App Store 应用暴增 84% 反映了 AI 编码的普及，但质量问题和发现困难也随之而来。代码验证（如 Qodo）正在成为新的关键环节。

---

*本周报信息来源：[AI-Weekly](https://ai-weekly.ai/category/newsletter/)、[Global AI Community](https://globalai.community/weekly/141/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/)*

*编辑日期：2026-04-10*
