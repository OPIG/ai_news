# AI 技术周报 | 2026-04-17 ~ 2026-04-23

> 面向研发人员的 AI 领域一周要闻精选。预计阅读时间 ~20 min。

---

## 目录

1. [重磅模型发布](#1-重磅模型发布)
2. [安全与网络安全](#2-安全与网络安全)
3. [开源模型与工具](#3-开源模型与工具)
4. [AI Agent 与企业平台](#4-ai-agent-与企业平台)
5. [Cursor Changelog](#5-cursor-changelog)
6. [模型 Coding 能力榜单与费率](#6-模型-coding-能力榜单与费率)
7. [AI for Science & 研究论文](#7-ai-for-science--研究论文)
8. [值得关注的其他动态](#8-值得关注的其他动态)

---

## 1. 重磅模型发布

### 1.1 Anthropic 发布 Claude Opus 4.7（4/16）

Anthropic 发布了目前最强的通用可用模型 Claude Opus 4.7，在高难度软件工程、多步骤 Agent 工作流和视觉理解方面有显著提升。

**对研发的关键影响：**

- **SWE-bench Verified 87.6%**，目前 Agentic Coding 榜首；CursorBench 从 Opus 4.6 的 58% 提升到 70%
- **视觉分辨率 3 倍提升**：支持长边 2,576px（约 3.75MP），对截图解析、复杂图表提取等场景有直接帮助
- **新增 `xhigh` effort 等级**（介于 high 和 max 之间），Claude Code 默认 effort 上调至 xhigh
- **Claude Code 新增 `/ultrareview` 命令**：为代码变更生成独立审查会话，识别 bug 和设计问题
- **Task budgets（公测）**：API 层面为长时间 Agent 运行设定 token 预算
- **更新 tokenizer**：相同输入映射 token 数约 1.0–1.35×，升级时需注意 token 用量变化
- 定价不变：$5/M input, $25/M output；支持 prompt caching（节省 90%）和 batch processing（节省 50%）

> 详细公告：https://www.anthropic.com/news/claude-opus-4-7
> 模型 API 文档：https://platform.claude.com/docs/en/about-claude/models/overview
> 迁移指南：https://platform.claude.com/docs/en/about-claude/models/migration-guide#migrating-to-claude-opus-4-7

---

### 1.2 Moonshot AI 发布 Kimi K2.6 正式版（4/21）

Kimi K2.6 从 4/13 的 Code Preview 进入 GA，基于 1T 参数 MoE 架构（32B 激活参数），在多个基准上超越 GPT-5.4 和 Claude Opus 4.6。

**对研发的关键影响：**

- **LiveCodeBench 83.1%**，当前榜首（超过 Gemini 3 Pro 的 79.7%）
- 支持最长 **12 小时连续运行**，可编排最多 300 个 Agent 协作
- 可将简单指令和界面草图转化为完整网站
- 新增 400M 参数视觉编码器处理多模态输入
- 开源（MIT 协议），可通过 Kimi.com / API / CLI 使用

> 发布博客：https://kimi-k2.org/blog/24-kimi-k2-6-release
> SiliconANGLE 报道：https://siliconangle.com/2026/04/20/moonshot-ai-releases-kimi-k2-6-model-1t-parameters-attention-optimizations/

---

### 1.3 OpenAI 发布 Privacy Filter 开源 PII 检测模型（4/22）

OpenAI 发布了一个开源开权重的 PII（个人身份信息）检测与脱敏模型，Apache 2.0 协议，可本地运行。

**对研发的关键影响：**

- **1.5B 总参数 / 50M 激活参数**，可在笔记本/浏览器运行
- 支持 **128K token** 上下文，单次前向传播完成标注
- 在 PII-Masking-300k 基准上 **F1=97.43%**（校正版）
- 检测 8 类 PII：person, address, email, phone, url, date, account_number, secret
- 基于双向 token 分类 + Viterbi span 解码，可针对特定领域少量数据 fine-tune（F1 从 54% → 96%）
- 适用场景：训练数据清洗、日志脱敏、索引构建、内容审核管线

> 官方公告：https://openai.com/index/introducing-openai-privacy-filter/
> Hugging Face 权重：https://huggingface.co/openai/privacy-filter

---

### 1.4 Qwen3.6 系列发布（4/16, 4/22）

阿里通义千问团队发布 Qwen3.6 系列两款新模型：

**Qwen3.6-35B-A3B（4/16）** — 稀疏 MoE 视觉语言模型
- 35B 总参数 / 3B 激活参数，256 专家（路由 8 + 共享 1），Apache 2.0
- SWE-bench Verified **73.4%**，Terminal-Bench 2.0 **51.5%**（开源模型最高）
- 原生多模态（图片 / 视频 / 文档），MMMU 81.7%
- 新特性 **Thinking Preservation**：跨多轮 Agent 工作流保留推理 trace，提升 KV Cache 效率
- 原生 context 262K，YaRN 可扩展至 ~1M

**Qwen3.6-27B（4/22）** — 密集模型
- 旗舰级 Coding 能力的 27B 密集模型

> GitHub：https://github.com/QwenLM/Qwen3.6
> Hugging Face：https://huggingface.co/Qwen/Qwen3.6-35B-A3B

---

## 2. 安全与网络安全

### 2.1 Anthropic 宣布 Project Glasswing & Claude Mythos Preview（4/16）

Anthropic 联合 AWS、Apple、Broadcom、Cisco、CrowdStrike、Google、JPMorganChase、Linux Foundation、Microsoft、NVIDIA、Palo Alto Networks，共同推出 Project Glasswing 安全计划。

**核心信息：**

- Anthropic 训练了一个未公开的前沿模型 **Claude Mythos Preview**，在网络安全漏洞挖掘方面达到人类顶级水平
- 已发现**数千个零日漏洞**（覆盖所有主流操作系统和浏览器），包括：
  - OpenBSD 中存在 27 年的远程崩溃漏洞
  - FFmpeg 中存在 16 年、自动化工具扫描 500 万次未发现的漏洞
  - Linux 内核提权链
- Mythos Preview 基准：**SWE-bench Verified 93.9%**（vs Opus 4.6 80.8%）；**CyberGym 83.1%**
- Anthropic 承诺 **$1 亿** 使用额度 + **$400 万** 开源安全捐赠
- Mythos Preview 不会公开发布；Opus 4.7 是首个带有网络安全防护的模型，用于验证安全机制

**对研发的影响：** AI 辅助漏洞挖掘已跨越关键门槛。安全团队可申请 Cyber Verification Program 合法使用这些能力。

> 详细公告：https://www.anthropic.com/glasswing
> System Card：https://anthropic.com/claude-mythos-preview-system-card

---

### 2.2 AI Agent 2 小时攻破 McKinsey 内部聊天系统

安全创业公司 CodeWall 的红队实验中，一个自主 AI Agent 仅用 2 小时就获得了 McKinsey 内部 chatbot 的完整读写权限，暴露了数千万条聊天记录和数十万份明文敏感文件。测试为道德黑客行为，漏洞已修复。

> 来源：Global AI Weekly Issue 141

---

## 3. 开源模型与工具

### 3.1 OpenAI Codex CLI 0.123.0（4/23）

OpenAI 发布 Codex CLI 最新版，多项实用更新：

- 新增内置 `amazon-bedrock` model provider（支持 AWS profile 配置）
- 新增 `mcp verbose` 命令，展示完整 MCP server/resources/templates 信息
- 插件 MCP 加载支持 `mcpServers` 和顶级 server map 两种 `.mcp.json` 格式
- 改进实时 handoff：后台 Agent 接收增量 delta 并可显式保持静默
- 刷新内置模型元数据，默认模型更新为 `gpt-5.4`

```bash
npm install -g @openai/codex@0.123.0
```

> Changelog：https://developers.openai.com/codex/changelog

---

### 3.2 Cohere 开源转录模型 & Chandra-OCR-2 视觉语言模型

- **Cohere** 发布开源语音转录模型，支持快速精确的语音转文字
- **Chandra-OCR-2** 视觉语言模型在复杂场景下实现精确 OCR 解析

> 来源：https://hyper.ai/en/news/50398

---

### 3.3 dots.mocr — SOTA OCR 模型（华中科大 & 小红书）

华中科大与小红书联合开源 `dots.mocr` 多模态文档解析工具，支持文本、图表、表格统一结构化处理，并可将图形转换为 SVG 代码。

> 详情：https://hyper.ai/en/news/50104

---

## 4. AI Agent 与企业平台

### 4.1 Google Cloud Next '26 — Gemini Enterprise Agent 平台（4/22-23）

Google 在 Cloud Next 大会上发布了全面的 Agent 企业方案：

**Gemini Enterprise Agent Platform（原 Vertex AI 升级）**
- **Agent Studio** + **Agent Designer**：结合生成式 AI 和确定性逻辑构建 Agent
- **Agent-to-Agent (A2A) Orchestration**：多 Agent 协作编排
- **Agent Registry / Identity / Gateway / Observability**：完整治理和可观测性工具
- **Skills**：将个人工作流封装为可复用自动化
- **Inbox**：统一 Agent 活动管理面板

**Google Workspace Intelligence**
- 跨 Gmail / Chat / Docs / Drive / Meet 的统一语义上下文层
- **Ask Gemini in Chat**：直接在 Chat 中与 AI Agent 交互，支持 Asana / Jira / Salesforce 第三方工具
- **Gemini in Sheets**：自然语言构建和编辑表格
- **Google Drive Projects**：基于项目上下文的智能文件组织

> Google Blog：https://cloud.google.com/blog/topics/google-cloud-next/welcome-to-google-cloud-next26
> Workspace 报道：https://www.computerworld.com/article/4162070/google-chat-becomes-an-agent-interface-for-workspace.html

---

### 4.2 OpenAI Workspace Agents（4/23）

OpenAI 发布 Workspace Agents，将 Codex 运行时扩展为企业级长期运行的工作流引擎：

- 支持 **Slack / Salesforce / Notion / Atlassian Rovo** 集成
- Slack-to-Salesforce 平均延迟 1.2s
- **Redis 持久化记忆**，跨运行上下文保留最多 30 天
- 基于角色的访问控制（4 种角色 per agent）

> 报道：https://www.world-today-news.com/openai-launches-workspace-agents-to-transform-enterprise-ai-collaboration-and-automation/

---

### 4.3 PolyAI Agent Development Kit（4/22）

PolyAI 发布 ADK，面向客户体验场景的 AI Agent 开发工具包：

- 支持在开发者自己的 IDE 环境中构建（Cursor / Claude Code 原生集成）
- 可从图表、表格、API 等输入在分钟级别生成 Agent
- 超 60% 的 PolyAI 内部工程工作已通过 ADK 自主完成

> 官方公告：https://www.prnewswire.com/news-releases/polyai-launches-agent-development-kit-to-bring-ai-native-development-to-enterprise-cx-302749465.html

---

## 5. Cursor Changelog

本周回顾 Cursor 近期更新（截至 4/15）：

### Cursor 3.1（4/13）

| 功能 | 说明 |
|------|------|
| **Tiled Layout** | 分屏布局，并行运行和管理多个 Agent |
| **语音输入升级** | `Ctrl+M` 长按录音，批量 STT 转录更准确 |
| **空状态分支选择** | 启动 Agent 前可搜索并选择目标分支 |
| **Diff → 文件跳转** | 从 diff 直接跳到文件对应行 |
| **文件搜索过滤** | "Search in Files" 支持 include/exclude 过滤 |

> 详情：https://cursor.com/changelog/3-1

### Canvas 画布功能（4/15）

- Agent 可创建**交互式 Canvas**：仪表盘、自定义界面（表格、图表、方框、diff、to-do）
- 在 Agents Window 中作为持久化工件（artifact）留存于侧边面板

> 详情：https://cursor.com/changelog/04-15-26
> 博客：https://cursor.com/blog/canvas

### CLI 改进（4/14）

| 功能 | 说明 |
|------|------|
| `/debug` | Debug Mode 进入 CLI —— 生成假设 → 添加日志 → 运行时定位 → 修复 |
| `/btw` | 不中断 Agent 主任务的快速侧问 |
| `/config` | CLI 内交互式设置面板 |
| `/statusline` | 自定义状态栏（模式、分支、环境等） |
| 图片粘贴 | 支持 `Ctrl+V` 粘贴剪贴板图片 |
| 自动运行建议 | 连续 3 次启用 auto-run 后主动建议永久开启 |

> 详情：https://cursor.com/changelog/04-14-26

### Bugbot 更新（4/8）

- **Learned Rules**：从 PR 反馈和人类审查中自动学习规则，持续改进 review 质量
- **MCP 支持**：Bugbot 可接入 MCP server 获取额外上下文
- 分辨率提升至 **78%**
- 新增 **"Fix All"** 一键应用多条修复
- Bugbot Autofix 仅在发现足够严重问题时运行

> 详情：https://cursor.com/changelog/04-08-26
> Learned Rules 博客：https://cursor.com/blog/bugbot-learning

### Cursor 3.0 Agents Window（4/2）

- **全新 Agents Window 界面**：多 Agent 跨 repo、跨环境并行运行（本地 / worktree / 云端 / SSH）
- **Design Mode**：在浏览器中直接标注 UI 元素，精准指导 Agent
- **`/worktree`** 命令：隔离 git worktree 中进行变更
- **`/best-of-n`** 命令：多模型并行运行同一任务并对比结果
- **Await 工具**：Agent 等待后台 shell / 子 Agent 完成或特定输出
- MCP Apps 支持 structured content

> 详情：https://cursor.com/changelog/3-0
> 博客：https://cursor.com/blog/cursor-3

---

## 6. 模型 Coding 能力榜单与费率

### 6.1 SWE-Bench（Agentic Coding）排名

| 排名 | 模型 | SWE-Bench Verified |
|------|------|-------------------|
| 1 | Claude Opus 4.7 | **87.6%** |
| 2 | Claude Sonnet 4.5 | 82.0% |
| 3 | Claude Opus 4.5 | 80.9% |
| 4 | Claude Opus 4.6 | 80.8% |
| 5 | GPT 5.2 | 80.0% |
| 6 | Claude Sonnet 4.6 | 79.6% |
| 7 | Gemini 3 Pro | 76.2% |
| 8 | GPT 5.1 | 76.3% |
| 9 | GPT-5 | 74.9% |
| 10 | Claude Opus 4.1 | 74.5% |

> 数据来源：https://vellum.ai/best-llm-for-coding（更新于 2026-03-23）

### 6.2 LiveCodeBench 排名

| 排名 | 模型 | LiveCodeBench |
|------|------|--------------|
| 1 | Kimi K2 Thinking | **83.1%** |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### 6.3 Arena.ai Code Leaderboard（4/22 更新）

Arena.ai 基于用户真实投票的代码竞技场排名（249K+ 投票）：

| 排名 | 模型 | ELO 分数 | 价格 (Input/Output /M) |
|------|------|---------|---------------------|
| 1 | Claude Opus 4.7 (thinking) | 1576 | $5 / $25 |
| 2 | Claude Opus 4.6 (thinking) | 1566 | $5 / $25 |
| 3 | Claude Opus 4.6 | 1552 | $5 / $25 |
| 4 | Claude Opus 4.7 | 1545 | $5 / $25 |
| 5 | Intellect 3 (MIT) | 1534 | $1.05 / $3.50 |
| 6 | Kimi K2.6 (Modified MIT) | 1529 | $0.75 / $3.50 |
| 7 | Claude Sonnet 4.6 | 1526 | $3 / $15 |
| 8 | Llama (Meta) | 1513 | N/A |
| 9 | Claude Opus 4.5 (thinking) | 1491 | $5 / $25 |
| 10 | Qwen3.5-Max | 1471 | $0.33 / $1.95 |

> 完整排名：https://arena.ai/leaderboard/code

### 6.4 主流 Coding 模型费率对比

| 模型 | Context Window | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|------|---------------|-----------|------------|-----------|------|
| **Claude Opus 4.7** | 1M | $5 | $25 | — | — |
| **Claude Opus 4.6** | 200K | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.50 | $14 | 92 | 0.6s |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.60 | $2.50 | 79 | 25.3s |
| **Claude Sonnet 4.5** | 200K | $3 | $15 | 69 | 31s |
| **OpenAI o3-mini** | 200K | $1.10 | $4.40 | 214 | 14s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.10 | 33 | 4s |
| **Llama 4 Scout** | 10M | $0.11 | $0.34 | 2600 | 0.33s |

> 数据来源：https://vellum.ai/best-llm-for-coding

---

## 7. AI for Science & 研究论文

### 7.1 ICLR 2026 | Task Tokens 让具身智能效率提升 125 倍

以色列理工学院提出 Task Tokens 方法，在保持零样本泛化能力的同时，将每个任务所需可训练参数量减少 125 倍，显著提高行为基础模型在特定机器人任务上的效率和适应性。

> https://hyper.ai/en/news/50788

### 7.2 MIT 提出 DRiffusion — 扩散模型采样加速 1.4-3.7×

MIT 提出 draft-refined diffusion model（DRiffusion），结合系统级和数学方法的优势，在不牺牲生成质量的前提下实现显著加速。

> https://hyper.ai/en/news/50209

### 7.3 Cornell 大学 EMSeek：电子显微镜图像 → 材料科学洞察

模块化多 Agent 平台，2–5 分钟内完成完整查询（约比专家工作流快 50 倍），分割任务精度约为 Segment Anything 的 2 倍。

> https://hyper.ai/en/news/50298

### 7.4 多模态行为树生成用于机器人任务规划

小型视觉-语言模型用于多模态行为树生成，帮助机器人在真实场景中更高效地解释和执行任务。

> 来源：Global AI Weekly Issue 141

### 7.5 AutoTraces：基于多模态 LLM 的自回归轨迹预测

利用多模态大语言模型进行自回归轨迹预测，在需要精确轨迹预测的场景中表现出色。

> 来源：Global AI Weekly Issue 141

---

## 8. 值得关注的其他动态

### 8.1 Anthropic 发布 Claude Design

Anthropic Labs 推出 Claude Design，一个面向设计协作的新产品，支持用户与 Claude 协作创建设计原型、幻灯片、单页报告等视觉化成果。

> https://www.anthropic.com/news （首页最新发布区）

### 8.2 Amazon 承认 AI 大规模使用对核心业务造成负面影响

Amazon 在工程师内部会议上承认，电商平台中大规模使用 AI 导致了购物网站的功能和体验问题，正着手改善。

> 来源：Global AI Weekly Issue 141

### 8.3 RAG 是否还有必要？

Martin Keen 探讨 RAG 与长上下文窗口在 LLM 工作流中的差异，以及如何根据场景选择最适合的方案。涉及向量数据库、语义搜索、embedding 模型对 AI 性能的影响。

> 来源：Global AI Weekly Issue 141

### 8.4 LangSmith 多模态评估器支持

LangSmith 新增多模态评估器 UI 支持，可评估包含附件和 base64 多模态内容的交互，灵活映射在线/离线工作流。

> 来源：Global AI Weekly Issue 141

### 8.5 Microsoft Agent Framework 新增 Code Skills & Script Execution

Python SDK 更新支持纯代码定义 Agent Skills，新增脚本执行和审批流程管理。

> 来源：Global AI Weekly Issue 141

### 8.6 Anthropic 研究：建筑师和工程师是 AI 自动化潜力最高的职业

Anthropic 发布经济研究报告，LLM 可将建筑和工程领域的任务完成时间缩短一半。

> 来源：Global AI Weekly Issue 141

---

## 一句话速览

| 日期 | 事件 |
|------|------|
| 4/23 | OpenAI 发布 Workspace Agents（Slack/Salesforce/Notion 集成） |
| 4/23 | OpenAI Codex CLI 0.123.0（Bedrock provider, MCP verbose） |
| 4/22 | Google Cloud Next '26：Gemini Enterprise Agent Platform + Workspace Intelligence |
| 4/22 | OpenAI 开源 Privacy Filter（PII 检测, 1.5B 参数, Apache 2.0） |
| 4/22 | PolyAI 发布 Agent Development Kit（Cursor/Claude Code 集成） |
| 4/22 | Qwen3.6-27B 发布（密集 27B Coding 模型, Apache 2.0） |
| 4/21 | Kimi K2.6 GA（1T MoE, 12 小时连续运行, 300 Agent 编排） |
| 4/16 | Anthropic Claude Opus 4.7 发布（SWE-bench 87.6%, 3.75MP 视觉） |
| 4/16 | Anthropic Project Glasswing（Mythos Preview, $1 亿安全投入） |
| 4/16 | Qwen3.6-35B-A3B 发布（MoE, 3B 激活, Terminal-Bench 开源最高） |
| 4/15 | Cursor Canvas 画布功能上线 |
| 4/14 | Cursor CLI 更新（/debug, /btw, /config, /statusline） |
| 4/13 | Cursor 3.1（Tiled Layout, 语音升级, 分支选择） |
| 4/8 | Cursor Bugbot 更新（Learned Rules, MCP, 78% 分辨率） |

---

*本周报由 AI 自动整合编辑，信息来源包括 Anthropic、OpenAI、Google、Cursor、Vellum、Arena.ai、HyperAI、Global AI Weekly 等。如有遗漏或错误，欢迎反馈。*
