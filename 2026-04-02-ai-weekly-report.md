# AI 技术周报 | 2026-04-02

> 覆盖时间：2026.03.26 — 2026.04.02
>
> 面向研发人员，聚焦对工程实践有价值的 AI 进展。约 20 分钟阅读。

---

## 目录

- [一、本周要闻速览](#一本周要闻速览)
- [二、大模型与研究进展](#二大模型与研究进展)
- [三、Cursor Changelog](#三cursor-changelog)
- [四、编码能力榜单与模型费率](#四编码能力榜单与模型费率)
- [五、开发者工具与框架](#五开发者工具与框架)
- [六、AI Agent 与工作流](#六ai-agent-与工作流)
- [七、AI 安全、对齐与政策](#七ai-安全对齐与政策)
- [八、开源动态](#八开源动态)
- [九、行业动态（简讯）](#九行业动态简讯)

---

## 一、本周要闻速览

| 事件 | 一句话摘要 |
|------|-----------|
| Anthropic Claude Mythos 泄漏 | Anthropic CMS 配置失误，泄漏代号"Capybara"的下一代模型 Mythos，性能远超 Opus 4.6 |
| OpenAI 正式关停 Sora | 日烧 $100 万、用户数骤降至 50 万以下，Disney 退出合作；底层 Sora 2 仍可通过 ChatGPT 使用 |
| Cursor 发布 Self-Hosted Cloud Agents | 代码和执行完全留在用户自有网络内 |
| ARC-AGI-3 基准测试发布 | 前沿 AI 模型得分低于 1%，人类测试者 100%，引发 AGI 评估方法论讨论 |
| Apple AI 战略转向 | 放弃自研模型追赶，转而打造"AI App Store"平台 + 与 Google Gemini 合作 |
| Microsoft 多模型深度研究系统 Critique | 多模型协作：一个生成、一个审查，减少幻觉 |

---

## 二、大模型与研究进展

### 2.1 Anthropic Claude Mythos 意外泄漏 — 新一代超 Opus 模型

3 月 26 日，安全研究人员在 Anthropic 公开可访问的 CMS 缓存中发现约 3,000 条未发布资产，包括一篇关于 "Claude Mythos"（内部代号 Capybara）的博文草稿。要点：

- **定位**：在 Haiku → Sonnet → Opus 三级体系之上新增顶层，"比 Opus 更大、更智能"。
- **能力**：软件编码、学术推理、网络安全评测分数"显著高于" Claude Opus 4.6。
- **状态**：当前处于内部试用阶段，已有 Early Access 客户参与。
- **安全风险**：Anthropic 标记了 Mythos 带来的"前所未有的网络安全风险"，消息公布后网安板块股价一度下跌。
- **善后**：Anthropic 在被 Fortune 通知后迅速关闭了公开访问权限。

> 来源：[Fortune](https://fortune.com/2026/03/26/anthropic-says-testing-mythos-powerful-new-ai-model-after-data-leak-reveals-its-existence-step-change-in-capabilities) | [Mashable](https://mashable.com/article/claude-mythos-ai-model-anthropic-leak) | [Decrypt](https://decrypt.co/362606/anthropic-most-capable-ai-model-claude-mythos-leaks)

---

### 2.2 ARC-AGI-3 基准测试发布 — AI 得分不足 1%

ARC Prize Foundation 发布 ARC-AGI-3，测试模型在 **陌生环境中的学习能力**。结果引人注目：

- 所有前沿大模型得分 **< 1%**
- 人类测试者得分 **100%**
- 目标：衡量真正的抽象推理和少样本泛化能力

这引发了关于当前 AI 评测方法论的广泛讨论：我们的基准测试是否真正衡量了"智能"？

> 来源：[ARC Prize Foundation 官方公告](https://arcprize.org/) | 补充讨论见 Matt Berman 的 [YouTube 解读](https://www.youtube.com/watch?v=UabBYexBD4k)

---

### 2.3 Microsoft Critique & Council — 多模型深度研究架构

Microsoft 365 Copilot Researcher 推出两项新能力：

- **Critique**：一个模型负责规划、检索和起草，另一个模型扮演专家评审；号称"同类最佳"深度研究。
- **Council**：同时运行 Anthropic 和 OpenAI 模型处理同一查询，由裁判模型汇总共识、分歧和独特见解。

两者已在 Microsoft Frontier 计划中可用。对于构建多代理系统的研发团队，这是一个值得参考的架构模式。

> 来源：[Reuters](https://www.reuters.com/business/microsoft-unveils-ai-upgrades-rolls-out-copilot-cowork-early-access-customers-2026-03-30/) | [Microsoft Tech Community](https://techcommunity.microsoft.com/)

---

### 2.4 Gemini 3.1 Flash Live — Google 全球音频 AI 模型

Google 发布 Gemini 3.1 Flash Live，核心特性：

- 改进了自然度、音调理解和处理速度
- 支持超过 200 个国家和地区的语音交互
- Search Live 功能随之全球上线：语音 + 摄像头直接搜索

> 来源：[Google Blog](https://blog.google/products/gemini/gemini-3-flash)

---

### 2.5 Mistral 发布 Voxtral TTS 和 Forge

- **Voxtral TTS**：40 亿参数的文本转语音模型，支持 9 种语言，低延迟，高定制性，面向企业语音代理场景。
  > 来源：[Mistral.ai](https://mistral.ai)

- **Forge**：允许企业基于自有数据和内部规范构建定制化 AI 模型的平台，对接私有知识资产。
  > 来源：[Mistral.ai](https://mistral.ai)

---

### 2.6 Cohere 开源语音识别模型 Transcribe

Cohere 发布 Transcribe — 20 亿参数的开源 ASR 模型：

- 支持 14 种语言
- 低词错误率，超越多个现有模型
- 可在消费级 GPU 上运行
- 场景：会议笔记、语音分析

> 来源：[TechCrunch](https://techcrunch.com/2026/03/26/cohere-launches-an-open-source-voice-model-specifically-for-transcription/)

---

### 2.7 Anthropic 近期重要进展汇总

| 日期 | 事件 | 链接 |
|------|------|------|
| 3/31 | 与澳大利亚政府签署 AI 安全研究谅解备忘录 | [anthropic.com](https://www.anthropic.com/news/australia-MOU) |
| 3/30 | 发布 Compliance API — 可编程审计日志 | [claude.com](https://claude.com) |
| 3/29 | Claude Mythos 泄漏引发网安股下跌 | 见 2.1 节 |
| 3/28 | Claude 付费用户数暴增，销售额年内翻倍 | [TechCrunch](https://techcrunch.com/) |
| 3/26 | 据报道正考虑最早 10 月 IPO | [Bloomberg](https://bloomberg.com/) |
| 3/26 | 在与 Trump 政府法律战中获得禁令 | [WSJ](https://www.wsj.com/) |
| 3/23 | 在 Cisco LLM 安全排行榜 Top 10 中占据 8 席 | [TheDeepView](https://thedeepview.com/) |
| 3/20 | "81,000 人对 AI 的期待"大型用户研究发布 | [anthropic.com](https://www.anthropic.com/features/81k-interviews) |
| 3/12 | 向 Claude Partner Network 投入 1 亿美元 | [anthropic.com](https://www.anthropic.com/news/claude-partner-network) |
| 3/11 | 成立 Anthropic Institute，关注 AI 对社会的影响 | [anthropic.com](https://www.anthropic.com/news/the-anthropic-institute) |

---

## 三、Cursor Changelog

> 以下为 2026 年 3 月 Cursor 更新日志，按时间倒序。
> 来源：[cursor.com/changelog](https://cursor.com/changelog)

### 3.1 Self-Hosted Cloud Agents（2026-03-25）

Cursor 现在支持 **自托管云代理（Self-Hosted Cloud Agents）**：

- 代码、构建产出和密钥完全保留在用户自有网络中
- Agent 在用户基础设施上本地执行工具调用
- 具备与 Cursor 托管代理相同的能力：隔离 VM、完整开发环境、多模型编排、插件等
- 在 [Cursor Dashboard](https://cursor.com/dashboard/cloud-agents#self-hosted-agents) 中启用

> 详情：[cursor.com/blog/self-hosted-cloud-agents](https://cursor.com/blog/self-hosted-cloud-agents)

**研发影响**：对有数据合规要求（金融、医疗、政府等）的团队意义重大，代码不再需要离开内网。

---

### 3.2 Composer 2 发布（2026-03-19）

Cursor 自研编码模型 **Composer 2** 上线，号称前沿编码性能：

- **Standard**：$0.50/M input, $2.50/M output tokens
- **Fast（默认）**：$1.50/M input, $7.50/M output tokens
- 在 Terminal-Bench 2.0 等基准上表现突出
- **注意**：底层基于 Moonshot AI 的开源 Kimi 2.5，约 1/4 算力来自 Kimi，其余来自 Cursor 自有训练。Cursor 初始公告未披露此事，引发透明度讨论。

> 详情：[cursor.com/blog/composer-2](https://cursor.com/blog/composer-2) | 背景：[TechCrunch 报道](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

---

### 3.3 30+ 新插件上线（2026-03-11）

新增超过 30 个 [插件](https://cursor.com/docs/plugins)，合作方包括：

Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等

- 大多数插件包含 MCP（Model Context Protocol）
- Cloud agents 在手动启动或通过 Automations 自动触发时均可使用

> 详情：[cursor.com/blog/new-plugins](https://cursor.com/blog/new-plugins) | 插件市场：[cursor.com/marketplace](https://cursor.com/marketplace)

---

### 3.4 Automations（2026-03-05）

Cursor 推出 **Automations** — 构建始终在线的代理，基于触发器和指令运行：

- 触发器：定时调度、Slack、Linear、GitHub、PagerDuty、Webhook
- 代理启动云沙箱，按照配置的 MCP 和模型执行指令
- 内置 Memory 工具，可从历史运行中学习

> 详情：[cursor.com/blog/automations](https://cursor.com/blog/automations)

---

### 3.5 JetBrains 支持 — Agent Client Protocol（2026-03-04）

Cursor 通过 **Agent Client Protocol (ACP)** 进入 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE：

- 支持 OpenAI、Anthropic、Google 和 Cursor 自有前沿模型
- 从 ACP Registry 直接在 JetBrains IDE 中安装
- 使用现有 Cursor 账户认证

> 详情：[cursor.com/blog/jetbrains-acp](https://cursor.com/blog/jetbrains-acp)

---

## 四、编码能力榜单与模型费率

> 数据来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）、[arena.ai/leaderboard](https://arena.ai/leaderboard)

### 4.1 编码基准排行（Vellum 数据）

#### Live CodeBench（竞赛级编程，真实未见过的题目）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

#### SWE-Bench Verified（真实 GitHub Issue 端到端解决）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

#### BFCL（函数调用/工具使用准确率）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27B | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### 4.2 Arena.ai 竞技场排名

#### 文本综合榜（ELO 排名）

| 排名 | 模型 | ELO |
|------|------|-----|
| 1 | **claude-opus-4-6-thinking** | 1504 |
| 2 | claude-opus-4-6 | 1499 |
| 3 | gemini-3.1-pro-preview | 1494 |
| 4 | grok-4.20-beta1 | 1491 |
| 5 | gemini-3-pro | 1486 |

#### 代码专项榜

| 排名 | 模型 | ELO |
|------|------|-----|
| 1 | **claude-opus-4-6-thinking** | 1546 |
| 2 | claude-opus-4-6 | 1543 |
| 3 | claude-sonnet-4-6 | 1521 |
| 4 | claude-opus-4-5-thinking-32k | 1491 |
| 5 | claude-opus-4-5 | 1465 |

**要点**：Anthropic Claude 系列在代码竞技场中包揽前 5 名，展现了强大的编码竞争力。

### 4.3 主流编码模型费率对比

| 模型 | 上下文窗口 | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|------|-----------|-----------|------------|-----------|------|
| **Claude Opus 4.6** | 200K (1M beta) | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.5 | $14 | 92 | 0.6s |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.6 | $2.5 | 79 | 25.3s |
| **OpenAI o3-mini** | 200K | $1.1 | $4.4 | 214 | 14s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.1 | 33 | 4s |
| **Cursor Composer 2 (Standard)** | — | $0.50 | $2.50 | — | — |
| **Cursor Composer 2 (Fast)** | — | $1.50 | $7.50 | — | — |
| **Llama 4 Scout** | 10M | $0.11 | $0.34 | 2600 | 0.33s |
| **Gemma 3 27B** | 128K | $0.07 | $0.07 | 59 | 0.72s |

**选型建议**：
- **最强编码（不计成本）**：Claude Opus 4.6 (thinking) 在 Arena 代码榜和多项基准中均领先
- **最佳性价比**：Kimi K2 Thinking 以 $0.6/$2.5 的价格在 LiveCodeBench 拿到 83.1% 最高分
- **极致低成本**：DeepSeek V3 0324（$0.27/$1.1）或 Gemma 3 27B（$0.07/$0.07）
- **超长上下文**：Gemini 3 Pro（10M tokens）、Llama 4 Scout（10M tokens）
- **超低延迟**：GPT-5.3 Codex（3ms）、Llama 4 Scout（0.33s）

---

## 五、开发者工具与框架

### 5.1 Claude Code 更新 — Agent Teams & Computer Control

Claude Code 近期两项重要更新：

**Agent Teams（研究预览）**：
- 可同时启动多个 agent 并行工作、自主协调
- 适合拆分为独立子任务的场景（如代码库审查）
- 支持通过 Shift+Up/Down 或 tmux 直接接管任意 subagent

**Computer Control 升级**：
- Claude Code 可通过手机远程控制桌面：键盘、鼠标、截屏
- 实测场景：从 Premiere Pro 远程导出视频、调整系统设置、管理应用

> 来源：[anthropic.com/news/claude-opus-4-6](https://www.anthropic.com/news/claude-opus-4-6) | [YouTube - Jono Catliff](https://www.youtube.com/watch?v=UabBYexBD4k)

---

### 5.2 Google AI Studio 全栈 Vibe Coding 体验

Google AI Studio 推出 **Antigravity** 编码代理：

- 从 prompt 直接生成可运行的全栈应用
- 支持：多人协作应用、数据库集成、连接真实服务
- 目标：从 idea 到生产级部署一步到位

配套发布 **Stitch** — AI 原生设计画布：
- 语音驱动设计代理
- 实时设计评审
- 设计到代码的无缝工作流

> 来源：[Google Blog](https://blog.google/) | [Stitch 官方](https://blog.google/)

---

### 5.3 OpenAI 收购 Astral，强化 Python 工具链

OpenAI 宣布收购 Astral（Python 开发工具公司），整合进 Codex 平台：

- 目标：让 AI 系统在开发者工作流中无缝运行
- Codex 面向大学生提供 $100 免费额度（美国/加拿大）

> 来源：[OpenAI 官方](https://openai.com/index/openai-to-acquire-astral/)

---

### 5.4 Qodo 获 $7000 万融资 — AI 代码验证

随着 AI 编码工具大规模普及，**代码验证**成为新瓶颈。Qodo 的核心差异点：

- 不只看单次 commit 变化，而是分析变更对**整个系统**的影响
- 考虑组织标准、历史上下文和风险容忍度
- Martian Code Review Bench 排名第一，领先第二名 10+ 分、领先 Claude Code Review 25 分
- 客户：NVIDIA、Walmart、Red Hat、Intuit、Monday.com、JFrog

> 来源：[TechCrunch](https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/)

---

### 5.5 Microsoft Agent Framework 更新 — Code Skills & Script Execution

Python SDK 新增能力：

- 完全用代码定义技能（Code Skills）
- 脚本执行（Script Execution）
- 审批流程（Approval for Python）

> 来源：[Microsoft DevBlogs](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

---

### 5.6 CodeRabbit Plan — AI 辅助开发规划

CodeRabbit 推出 Plan 功能，将模糊的需求转化为清晰的、上下文感知的 prompt，直接供编码 agent 使用：

- 降低返工率，加速交付
- 定位：Vibe Coding 时代的 "规划层"

> 来源：[coderabbit.ai](https://coderabbit.ai/)

---

## 六、AI Agent 与工作流

### 6.1 Claude Opus 4.6 API 新特性

Claude Opus 4.6 引入了多项面向开发者的 API 能力：

| 特性 | 说明 |
|------|------|
| **Adaptive Thinking** | 模型自主决定是否使用深度推理，不再是简单的开/关 |
| **Effort 四档控制** | low / medium / high（默认）/ max，灵活控制推理深度 |
| **Context Compaction (beta)** | 接近上下文限制时自动压缩旧上下文，支持更长运行任务 |
| **1M Token Context (beta)** | Opus 级首次支持 1M 上下文；>200K 部分按 $10/$37.50 计费 |
| **128K Output Tokens** | 单次可输出 128K token，减少多次请求需求 |
| **US-only Inference** | 合规场景下的美国专属推理，1.1× 定价 |

**实践提示**：Opus 4.6 默认 effort=high 时会进行更深的推理，对简单任务可能增加延迟和成本。建议对日常任务使用 `/effort medium`。

> 来源：[anthropic.com/news/claude-opus-4-6](https://www.anthropic.com/news/claude-opus-4-6)

---

### 6.2 OpenAI 内部编码 Agent 对齐监控

OpenAI 公开了其 **内部编码代理对齐监控系统**：

- 低延迟监控管线，使用高级模型检测代理行为中的对齐偏差
- 审查交互记录以识别潜在错位行为
- 随着能力迭代持续改进对齐策略

这对构建生产级 AI Agent 的团队是一个有价值的参考架构。

> 来源：[OpenAI 官方](https://openai.com/index/how-we-monitor-internal-coding-agents-for-misalignment/)

---

### 6.3 Copilot Cowork — Microsoft 多步骤工作流代理

Microsoft 365 Copilot 的 Cowork 功能进入 Frontier 计划：

- 辅助多步骤工作流：任务委派和管理
- 利用企业数据安全地执行智能工作流

> 来源：[Microsoft.com](https://microsoft.com/)

---

### 6.4 AI Agent 安全：两小时攻破 McKinsey Chatbot

CodeWall 的一项红队实验揭示了 AI Agent 安全隐患：

- 自主 AI agent 在 **2 小时内** 获取了 McKinsey 内部聊天机器人的完整读写权限
- 暴露了数千万条聊天记录和数十万份明文敏感文件
- 漏洞已被修补，但警示：AI agent 可以以机器速度自动化攻击其他 AI 系统

> 来源：[CyberNews](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

---

## 七、AI 安全、对齐与政策

### 7.1 Anthropic 安全动态

- **Cisco LLM 安全排行榜**：Anthropic 占据 Top 10 中 8 席，Claude Opus 4.5 排名第一。
  > [TheDeepView](https://thedeepview.com/)

- **Claude Opus 4.6 安全评估**：史上最全面的安全测试，包含新的用户福祉评估、复杂拒绝测试、可解释性分析。误对齐行为率与 Opus 4.5 持平，过度拒绝率为历史最低。
  > [anthropic.com 系统卡](https://www.anthropic.com/claude-opus-4-6-system-card)

- **Mozilla 合作**：与 Mozilla 合作改善 Firefox 安全。
  > [anthropic.com](https://www.anthropic.com/news/mozilla-firefox-security)

- **零日漏洞挖掘**：利用 AI 帮助发现和修补开源软件漏洞。
  > [red.anthropic.com](https://red.anthropic.com/2026/zero-days/)

### 7.2 Wikipedia 禁止 AI 生成文章

Wikipedia 更新编辑指南：

- 禁止使用 AI 撰写或重写文章
- AI 仅限于基础文字编辑和翻译
- 原因：AI 内容可能违反 Wikipedia 核心方针

> 来源：[The Verge](https://www.theverge.com/)

### 7.3 白宫 AI 政策蓝图

白宫发布首个国家 AI 政策框架：

- 联邦层面监管 AI，拟取代各州法规
- 关注儿童安全、版权和劳动力培训
- 提出监管沙箱用于产业实验
- 州级立法者反对，认为这在保护大型科技公司

> 来源：[Politico](https://www.politico.com/)

---

## 八、开源动态

### 8.1 Cohere Transcribe — 开源 ASR

见 2.6 节。20 亿参数，14 语言，消费级 GPU 可运行。

### 8.2 DeerFlow — 开源多 Agent 超级代理

基于 LLM 的工作流自动化框架：

- 将复杂 prompt 拆解为并行子代理
- 输出：研究报告、演示文稿、完整代码库
- 支持多模型后端、持久化记忆
- 可通过 Markdown 定义技能和工具
- 支持自托管

> 来源：[deerflow.tech](https://deerflow.tech/)

### 8.3 MolmoWeb — 开源视觉 Web 浏览代理

AI2 发布 MolmoWeb：

- 开源权重的网页浏览代理
- 基于数千个人类浏览任务训练

> 来源：[VentureBeat](https://venturebeat.com/)

---

## 九、行业动态（简讯）

| 事件 | 摘要 | 来源 |
|------|------|------|
| **OpenAI 关停 Sora** | 日烧 $100 万，用户跌至 50 万以下，Disney 退出 $10 亿合作 | [TechCrunch](https://techcrunch.com/2026/03/29/why-openai-really-shut-down-sora/) |
| **OpenAI 搁置成人模式** | 因内部争议和投资者顾虑，无限期搁置 ChatGPT 成人模式 | [The Verge](https://www.theverge.com/) |
| **OpenAI GPT-5.4 Mini & Nano** | 作为大模型的"子代理"运行，降低成本提高效率 | [TheNeuronDaily](https://theneurondaily.com/) |
| **Apple AI 战略转向** | 放弃自研追赶，打造 AI App Store + 引入 Google Gemini 驱动 Siri | [Bloomberg](https://bloomberg.com/) |
| **Musk 宣布 Terafab 芯片工厂** | Tesla/SpaceX 联合在奥斯汀建芯片厂，目标 200GW 地球端 + 1TW 太空端算力 | [The Verge](https://www.theverge.com/) |
| **Meta 裁员数百人** | 持续转向 AI：计划 2028 年前投 $6000 亿建数据中心 | [Inc.](https://www.inc.com/) |
| **Google Lyria 3 Pro** | AI 音乐生成模型，最长 3 分钟曲目，理解歌曲结构 | [TechCrunch](https://techcrunch.com/) |
| **Google Gemini 导入记忆** | 可从其他 AI 助手导入记忆和聊天历史 | [Google Blog](https://blog.google/) |
| **Babylon.js 9.0** | 集群化照明、节点粒子编辑器、体积光照、动画重定向 | [Windows Blog](https://blogs.windows.com/) |
| **Adobe Firefly Custom Models** | 可用自有素材训练 AI 图像生成器，保持品牌风格一致 | [The Verge](https://www.theverge.com/) |
| **Uber 投 $12.5 亿与 Rivian 合作** | 2031 年前部署 10,000 辆自动驾驶 R2，2028 年起旧金山/迈阿密运营 | [The Verge](https://www.theverge.com/) |
| **Meta TRIBE v2** | 人类神经活动的数字孪生，预测大脑对复杂刺激的响应 | [Meta AI](https://ai.meta.com/) |
| **Perplexity Health** | 个人健康数据连接器套件，整合多平台健康信息 | [Perplexity.ai](https://perplexity.ai/) |
| **Recraft V4** | AI 图像生成重大升级：矢量/SVG 能力 + 节点工作流 | [Recraft](https://recraft.ai/) |
| **YouTube 测试"AI Slop"检测** | 直接问用户视频是否"像 AI 垃圾"，用于降级低质量内容 | [Dexerto](https://dexerto.com/) |
| **Reddit 人类验证** | 对可疑自动化行为的账号进行人类身份验证 | [The Verge](https://www.theverge.com/) |
| **Perplexity 安全智能研究院** | 专注 AI 安全、隐私和信任研究 | [Perplexity.ai](https://perplexity.ai/) |
| **ChatGPT 投放广告** | 美国免费和 Go 用户开始看到广告 | [TheNeuronDaily](https://theneurondaily.com/) |
| **ChatGPT 登陆 Apple CarPlay** | iOS 26.4 适配 | [9to5Mac](https://9to5mac.com/) |

---

## 编辑寄语

本周最值得研发团队关注的几个信号：

1. **Claude Mythos 的泄漏**暗示 Anthropic 正在推进超越 Opus 的新层级模型，对 AI 能力天花板的预期需要持续上修。
2. **ARC-AGI-3 的 <1% 结果**表明当前大模型在真正的抽象推理和少样本泛化上仍有根本性差距，值得关注后续评测方法论的演进。
3. **Cursor Self-Hosted Cloud Agents** 和 **Automations** 的组合拳，让 AI 编码助手进入企业级可部署阶段。
4. **AI Agent 安全（McKinsey 事件）** 提醒：部署 AI agent 时务必做好红队测试和权限隔离。
5. **模型选型**：编码场景中，Kimi K2 Thinking 以极低价格拿到 LiveCodeBench 最高分；Claude 系列在 SWE-Bench 和 Arena Code 中持续领先。

---

*本周报由自动化流程整合多个公开信息源生成。如有遗漏或错误，欢迎反馈。*
