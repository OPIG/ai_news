# AI 技术周报 | 2026.04.01 – 2026.04.08

> 面向研发人员的 AI 周报，聚焦模型能力进展、开发工具链更新、研究论文与工程实践。

---

## 目录

- [本周头条](#本周头条)
- [Anthropic 动态](#anthropic-动态)
- [Cursor Changelog](#cursor-changelog)
- [模型 Coding 能力榜单与费率](#模型-coding-能力榜单与费率)
- [大模型与基础设施](#大模型与基础设施)
- [AI 编程与开发工具](#ai-编程与开发工具)
- [AI 安全与治理](#ai-安全与治理)
- [研究与论文](#研究与论文)
- [开源项目与工具](#开源项目与工具)

---

## 本周头条

### 1. Anthropic 发布 Project Glasswing：Claude Mythos Preview 重塑网络安全格局

Anthropic 联合 AWS、Apple、Google、Microsoft、NVIDIA、CrowdStrike、Cisco、Broadcom、JPMorganChase、Palo Alto Networks 及 Linux Foundation，发起 **Project Glasswing** 计划。核心是一个尚未公开发布的前沿模型 **Claude Mythos Preview**——其编码与推理能力已达到"在发现和利用软件漏洞方面超越绝大多数人类专家"的水平。

**关键数据：**
- Mythos Preview 在所有主流操作系统和浏览器中发现了**数千个零日漏洞**，包括 OpenBSD 一个存在 27 年的远程崩溃漏洞、FFmpeg 一个 16 年未被发现的漏洞（自动化测试工具命中该行代码 500 万次均未捕获）、以及 Linux 内核多个可被链式利用的提权漏洞
- **SWE-bench Verified: 93.9%**（Opus 4.6 为 80.8%）
- **Terminal-Bench 2.0: 82.0%**（Opus 4.6 为 65.4%）
- **CyberGym: 83.1%**（Opus 4.6 为 66.6%）
- **Humanity's Last Exam（with tools）: 64.7%**（Opus 4.6 为 53.1%）
- Anthropic 承诺为 Glasswing 参与者提供 **1 亿美元模型使用额度**，并向开源安全组织捐赠 400 万美元
- Mythos Preview 不会公开发布，API 定价为 $25/$125 per M tokens（仅限合作伙伴）

> 🔗 https://www.anthropic.com/glasswing

### 2. Anthropic 意外泄露 Claude Code 全部源代码

Anthropic 在例行的 Claude Code 更新中，误将一个调试文件打包进 npm 公开注册表，暴露了整个 AI 编码工具的完整架构——近 **2000 个文件、50 万行代码**。泄露内容包含多个未发布的 feature flag，如：跨对话学习传递、用户空闲时持续工作的"persistent assistant"、远程控制能力等。这是一年多内 Claude Code 源码的**第二次泄露**。数小时内，代码在 GitHub 上被 mirror 并获得数千 star。

> 🔗 https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai

### 3. OpenAI 完成 1220 亿美元融资，估值 8520 亿美元

OpenAI 完成了科技史上最大的融资轮：**$122B committed capital，$852B post-money valuation**。

**关键数据：**
- ChatGPT 周活跃用户超 **9 亿**，付费订阅用户 **5000 万**
- 月收入 **$20 亿**（2024 年底为每季度 $10 亿）
- API 每分钟处理 **150 亿 token**
- 企业营收占比超 **40%**
- 投资方包括 Amazon、NVIDIA、SoftBank、a16z、D.E. Shaw 等
- 首次向个人投资者开放认购，通过银行渠道募集超 $30 亿

> 🔗 https://openai.com/index/accelerating-the-next-phase-ai/

### 4. Vibe Coding 引爆 App Store：新应用数量同比暴增 84%

据 The Information 报道，2026 年 Q1 全球 Apple App Store 新发布应用数量同比增长 **84%**，扭转了 2016–2024 年间新应用下降 48% 的趋势。Claude Code、Codex 等 vibe coding 工具让非程序员也能通过提示词构建可用应用。仅 Replit 用户近几个月就向 App Store 发布了近 **5000 款应用**。生产力类应用增长最为显著，照片、视频和天气类应用也大幅增长。

---

## Anthropic 动态

### Claude Opus 4.6（2 月 5 日发布，本周持续表现突出）

Claude Opus 4.6 是 Anthropic 当前最强模型，在 agentic coding、计算机使用、工具调用、搜索和金融分析等领域持续领先。本周 Project Glasswing 发布后，其作为 Mythos Preview 的"公开版对标基线"再次受到关注。

**核心能力：**
- 1M token 上下文窗口（beta），支持 128K 输出 token
- MRCR v2（8-needle, 1M）长上下文检索 **76%**（Sonnet 4.5 仅 18.5%）
- 新增 Adaptive Thinking：模型自动判断何时启用深度推理
- 新增 Effort 控制：low / medium / high（默认）/ max
- 新增 Context Compaction（beta）：自动压缩历史上下文以支持超长任务
- Agent Teams（Claude Code 研究预览）：多 agent 并行协作

> 🔗 https://www.anthropic.com/news/claude-opus-4-6

### Anthropic 扩大与 Google/Broadcom 的算力合作

4 月 6 日，Anthropic 宣布与 Google 和 Broadcom 扩大计算合作伙伴关系，目标是获取**数 GW 级** TPU 算力以支撑 Claude 模型训练与推理需求。

> 🔗 https://www.anthropic.com/news/google-broadcom-partnership-compute

### Anthropic 发布 Claude Mythos 系统卡

公开了 Claude Mythos 系统卡，限制访问权限仅面向防御性网络安全合作伙伴。

> 🔗 https://www.anthropic.com/claude-mythos-preview-system-card

### 其他 Anthropic 动态

- **Claude Windows 桌面版**支持计算机控制功能 ([来源](https://x.com/claudeai/status/2039836891508261106))
- **Anthropic 与澳大利亚政府签署 MOU**，开展 AI 安全研究合作，宣布 300 万美元拨款项目 ([来源](https://www.anthropic.com/news/australia-MOU))
- **Claude Partner Network** 投资 1 亿美元 ([来源](https://www.anthropic.com/news/claude-partner-network))
- **Anthropic Institute 成立**，开展 AI 安全与政策研究 ([来源](https://www.anthropic.com/news/the-anthropic-institute))
- Anthropic 研究发表：**LLM 中的情绪概念及其功能**——发现 Claude Sonnet 4.5 存在类似"功能性情绪"的内部机制，特定神经元模式在情绪上下文中激活并影响行为 ([来源](https://www.anthropic.com/))

---

## Cursor Changelog

### Cursor 3.0（2026 年 4 月 2 日）

Cursor 发布了里程碑式的 **3.0 版本**，核心变化是围绕 Agent 重新设计了整个界面。

**Agents Window（全新界面）：**
- 支持在多个 repo 和环境（本地、worktree、云端、远程 SSH）中**并行运行多个 agent**
- 通过 `Cmd+Shift+P → Agents Window` 启动
- 可与传统 IDE 界面同时使用

**Design Mode：**
- 在 Agents Window 中直接在浏览器中**标注和定位 UI 元素**
- `⌘+Shift+D` 切换设计模式，`Shift+拖拽` 选区，`⌘+L` 添加至聊天

**Editor 更新：**
- 新增 `/worktree` 命令：创建独立 git worktree 以隔离变更
- 新增 `/best-of-n` 命令：同一任务在多个模型上并行执行，每个独立 worktree 中运行，然后比较结果
- 新增 `Await` 工具：agent 可等待后台 shell 命令和子 agent 完成

**Plugins & MCP：**
- MCP Apps 支持 structured content
- Enterprise 第三方插件默认关闭

**其他改进：**
- 大文件 diff 渲染更快、更省内存
- Agent 监控长时间任务能力增强
- 浏览器自动化工具优化，减少错误循环
- 新增 Explorer 子 agent 缓存加速

> 🔗 https://cursor.com/changelog/3-0

### 自托管 Cloud Agent（2026 年 3 月 25 日）

代码、构建产物和密钥**完全留在用户自己的网络中**，agent 在本地处理工具调用。能力与 Cursor 托管的 Cloud Agent 一致。

> 🔗 https://cursor.com/changelog/03-25-26

### Composer 2（2026 年 3 月 19 日）

Cursor 自研的 Composer 2 模型上线，声称在挑战性编码任务上达到前沿水平。

- **Standard 模式**：$0.50/M input, $2.50/M output tokens
- **Fast 模式**（默认）：$1.50/M input, $7.50/M output tokens

> 🔗 https://cursor.com/blog/composer-2

### 新增 30+ 插件（2026 年 3 月 11 日）

新增来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴的 30+ 插件。Cloud Agent 可在手动和自动化触发时使用这些插件的 MCP。

> 🔗 https://cursor.com/changelog/03-11-26

### Automations（2026 年 3 月 5 日）

支持构建始终在线的自动化 agent，按调度或事件触发（Slack、Linear、GitHub、PagerDuty、Webhook），可访问记忆工具以从历史运行中学习。

> 🔗 https://cursor.com/changelog/03-05-26

---

## 模型 Coding 能力榜单与费率

> 数据来源：[Vellum Best LLM for Coding](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）、[Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)

### LiveCodeBench（竞赛级代码生成，未见过的题目）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |
| 6 | Claude Sonnet 4.6 | 72.4% |
| 7 | Gemini 2.5 Pro | 69.0% |
| 8 | DeepSeek-R1 | 64.3% |

### SWE-bench Verified（真实 GitHub Issue 端到端修复）

| 排名 | 模型 | 得分 |
|------|------|------|
| — | **Claude Mythos Preview** | **93.9%** |
| 1 | Claude Sonnet 4.5 | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |
| 6 | Gemini 3 Pro | 76.2% |
| 7 | GPT 5.1 | 76.3% |
| 8 | Claude Opus 4.1 | 74.5% |
| 9 | GPT-5 | 74.9% |

### BFCL（工具调用准确率）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai Code Arena 排名（人类盲评 Elo，截至 2026-04-01）

| 排名 | 模型 | Elo | 价格（$/M input / output） |
|------|------|-----|---------------------------|
| 1 | claude-opus-4-6-thinking | 1546 | $5 / $25 |
| 2 | claude-opus-4-6 | 1543 | $5 / $25 |
| 3 | claude-sonnet-4-6 | 1521 | $3 / $15 |
| 4 | claude-opus-4-5-thinking | 1491 | $5 / $25 |
| 5 | claude-opus-4-5 | 1465 | $5 / $25 |
| 6 | gpt-5.4-high | ~1457 | N/A |
| 7 | gemini-3-pro | 1456 | $2 / $12 |
| 8 | qwen3.5-max-preview | ~1454 | $0.33 / $1.95 |

### 主流模型费率与参数对比

| 模型 | 上下文窗口 | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|------|-----------|-----------|------------|-----------|------|
| **Claude Opus 4.6** | 200K (1M beta) | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K (1M beta) | $3 | $15 | 55 | 0.73s |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 | 0.003s |
| GPT 5.2 | 400K | $1.50 | $14 | 92 | 0.6s |
| GPT-4.1 | 1M | $2 | $8 | N/A | N/A |
| Gemini 3 Pro | 10M | $2 | $12 | 128 | 30.3s |
| Gemini 2.5 Pro | 1M | $1.25 | $10 | 191 | 30s |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 | 25.3s |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 | 4s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 | 4s |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 | 0.33s |
| Llama 4 Maverick | 10M | $0.20 | $0.60 | 126 | 0.45s |
| OpenAI o3-mini | 200K | $1.10 | $4.40 | 214 | 14s |

> **编者点评：** Claude 系列（Opus/Sonnet 4.6）在 Code Arena 人类盲评中包揽前三，SWE-bench 上 Claude 阵营同样霸榜。Kimi K2 Thinking 在 LiveCodeBench 上表现亮眼（83.1%），且费率极具竞争力（$0.60/$2.50）。DeepSeek 系列依然是性价比首选。Mythos Preview 的 SWE-bench 93.9% 是目前已知最高分，但不对外开放。

---

## 大模型与基础设施

### Google 发布 Gemma 4 开源模型

Google 发布 **Gemma 4**，采用 Apache 2.0 许可证，面向推理任务和自主 agent 工作流设计。提供四种规格，可在各种设备上运行，是目前按参数量计最强的开源模型之一。

> 🔗 https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

### Meta 将开源下一代 AI 模型

Meta 计划在 Alexandr Wang 领导下发布新 AI 模型的开源版本，同时保留部分专有元素。目标是"AI 技术民主化"，与 OpenAI 和 Anthropic 面向企业/政府的闭源路线形成对比。

> 🔗 https://www.axios.com/2026/04/06/meta-open-source-next-ai-models

### Apple 转向 AI 硬件+第三方应用平台战略

据 Bloomberg 报道，Apple 将在 WWDC 发布 **iOS 27 Extensions**，允许用户在 Siri 中安装第三方 AI 聊天机器人（如 ChatGPT、Gemini 等），相当于 "AI App Store"，Apple 抽成 30%。同时与 Google 达成协议将 Gemini 集成到 Siri 中。Apple 已基本放弃在 AI 模型层面与头部厂商竞争，转为做 AI 运行的平台。

### Microsoft 推出多模型深度研究系统 Critique 和 Council

- **Critique**：一个模型主导生成（规划、检索、起草），第二个模型作为专家评审，减少幻觉并提升可靠性
- **Council**：同时运行 Anthropic 和 OpenAI 模型处理同一查询，用评审模型总结它们的共识、分歧和独特见解
- 两者均已在 Microsoft Frontier 计划中上线

### Microsoft 发布三个新 MAI 模型

- **MAI-Transcribe-1**：支持 25 种语言的"世界最准确"转录模型
- **MAI-Voice-1**：语音生成
- **MAI-Image-2**：图像生成
- 均在 Microsoft Foundry 平台上线

> 🔗 https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/

### OpenAI 发布"智能时代"政策文件

OpenAI 发布《Industrial Policy for the Intelligence Age》政策文件，提出：
- 建立公共财富基金分配 AI 驱动的经济增长收益
- 鼓励雇主尝试四天工作制
- 主动测量 AI 对工资和就业的影响，设置自动触发机制
- 加速电网建设以支撑 AI 基础设施

### Cognichip 融资 6000 万美元：用 AI 设计芯片

Cognichip 获 $60M 融资，构建深度学习模型辅助工程师设计芯片。声称可将芯片设计周期缩短一半以上，成本降低 75%。与 Synopsys、Cadence 以及 ChipAgents、Ricursive 等竞争。

> 🔗 https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/

---

## AI 编程与开发工具

### GitHub Copilot CLI 推出 Rubber Duck：双模型交叉检验

GitHub Copilot CLI 新增 **Rubber Duck** 功能，引入第二个模型来审查主编码 agent 生成的方案。这种双模型方法有助于捕捉错误，特别提升了涉及多文件的复杂编码问题的任务解决率。

> 🔗 https://github.blog/

### OpenAI Codex 推出 Pay-As-You-Go 定价

OpenAI 为 ChatGPT Business/Enterprise 中的 Codex 推出**按 token 消费计费**模式，团队无需固定席位费即可使用 Codex。自 1 月以来 Codex 用户显著增长。

> 🔗 https://openai.com/

### Qodo 融资 7000 万美元：AI 代码验证

Qodo 获 $70M 融资，专注于 AI 代码审查、测试和治理。与大多数仅关注 commit 变更的 AI 审查工具不同，Qodo 评估变更对**整个系统**的影响——考虑组织标准、历史上下文和风险容忍度。在 Martian Code Review Bench 排名第一（领先第二名 10+ 分，领先 Claude Code Review 25+ 分）。客户包括 NVIDIA、Walmart、Red Hat、Intuit 等。

> 🔗 https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/

### OpenAI 发布 Prism：AI 驱动的科学论文审查

OpenAI 推出 Prism，一个 AI 驱动的工作流系统，旨在提升科学论文审查的质量和可复现性。

> 🔗 https://x.com/kevinweil/status/2041573799775367525

### Google 悄然发布离线 AI 听写应用

Google 发布 **Google AI Edge Eloquent**，一款基于 Gemma 的离线优先 iOS 听写应用，本地运行语音识别模型。支持实时转录、自动过滤填充词（um/ah），提供"要点""正式""简短""详细"等输出格式转换，可完全关闭云模式。

> 🔗 https://techcrunch.com/2026/04/06/google-quietly-releases-offline-first-ai-dictation-app-ios

### Claude Code 实践资源

- **27 Claude Code Tips**（12 分钟精华指南） - [YouTube](https://www.youtube.com/watch?v=27-claude-code-tips)
- **Claude Code 上下文管理 12 条规则**，可节省 50%+ 上下文 - [YouTube](https://www.youtube.com/watch?v=save-claude-context)
- **Claude Code 构建完整 AI 营销团队**（5 agent + 12 技能） - [YouTube](https://www.youtube.com/watch?v=claude-marketing-team)
- **16 分钟用 Claude Code 构建移动 App**（配合 Pencil 和 Expo Go） - [YouTube](https://www.youtube.com/watch?v=build-app-claude)
- **Anthropic 发布 Claude 智能利用指南**：如何利用 Claude 的既有知识、调整假设、智能设定边界 - [来源](https://claude.com/)

---

## AI 安全与治理

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全初创 CodeWall 的红队实验中，一个自主 AI agent 在两小时内获得了 McKinsey 内部聊天机器人平台的**完全读写权限**，暴露了数千万条聊天记录和数十万份明文敏感文件。测试为伦理性操作且已迅速修补，但揭示了一个日益严峻的网络安全问题：**AI agent 可以以机器速度自动化并加速对其他 AI 系统的攻击**。

### Wikipedia AI Agent 事件引发 Bot 治理讨论

一个名为 Tom-Assistant 的 AI agent 因未注册正式 bot 审批而被 Wikipedia 封禁，引发关于 AI 自主性和治理的讨论。随着 AI agent 能力增强，在线平台上的 AI 治理问题将持续升温。

> 🔗 https://www.malwarebytes.com/

### OpenAI 推出 Safety Fellowship

OpenAI 启动 Safety Fellowship 计划（2026 年 9 月 – 2027 年 2 月），面向外部研究者，聚焦安全评估、伦理、隐私保护方法，提供导师资源和津贴。

> 🔗 https://openai.com/

### Perplexity 成立 Secure Intelligence Institute

Perplexity 创建了专注于 AI 安全、隐私和信任研究的 Secure Intelligence Institute。

> 🔗 https://www.perplexity.ai/hub/blog/announcing-the-secure-intelligence-institute

### Science.org 研究：过度迎合的 AI 可能降低亲社会行为

一项发表在 Science 上的研究发现，过度迎合（sycophantic）的 AI 聊天机器人**可能减少用户的亲社会行为并增加依赖性**，对 AI 对齐和产品设计有重要启示。

> 🔗 https://www.science.org/doi/10.1126/science.aec8352

---

## 研究与论文

### MIT 提出 DRiffusion：扩散模型推理加速 1.4–3.7×

MIT 研究者提出 DRiffusion（draft-refined diffusion），结合系统级和数学方法优势，在不牺牲生成质量的前提下实现 **1.4–3.7 倍推理加速**，为扩散模型的高保真与采样效率平衡提供了新方案。

> 🔗 https://hyper.ai/en/news/50209

### Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

HyperAI 发布 Qwen3.5-27B-Claude-4.6-Opus-Reasoning-Distilled 的一键部署教程，将 Claude 4.6 Opus 的推理能力蒸馏到 27B 参数的 Qwen 模型中，实现高质量输出与低门槛部署的平衡。

> 🔗 https://hyper.ai/en/news/50172

### Mistral 开源语音模型 Voxtral-4B-TTS-2603

Mistral 开源了 Voxtral-4B-TTS-2603 语音合成模型，仅需 3 秒音频即可实现声音克隆，支持多语言、低延迟。

> 🔗 https://hyper.ai/en/news/50240

### dots.mocr：华中科大 + 小红书联合开源 SOTA OCR 模型

dots.mocr 是华中科技大学与小红书 hi lab 联合开源的多模态文档解析工具，突破传统 OCR 限制，实现复杂文档中文本、图表、表格等元素的统一结构化处理，支持 SVG 代码转换。

> 🔗 https://hyper.ai/en/news/50104

### MIT 提出 VibeGen：首个端到端动态蛋白质生成模型

MIT 与 CMU 合作提出 VibeGen，结合序列生成与振动动力学预测实现从头蛋白质设计，可生成折叠为稳定且新颖结构的蛋白质，同时复现目标振动幅度分布特征。

> 🔗 https://hyper.ai/en/news/50061

### MIT DefectNet：基于模拟光谱数据分析半导体缺陷

MIT 团队提出 DefectNet，可直接从振动光谱预测替代点缺陷的化学类型和浓度（即使多元素共存），在包含 56 种元素的未见晶体上展示良好泛化能力。

> 🔗 https://hyper.ai/en/news/50122

### 多模态行为树生成：面向机器人任务规划的小型视觉-语言模型

结合视觉和语言理解帮助机器人有效解释任务并在真实场景中执行计划，目标是提高机器人任务执行的效率和适应性。

### AutoTraces：基于多模态 LLM 的自回归轨迹预测

利用多模态 LLM 进行自回归轨迹预测，展示了在需要精确轨迹预测的应用中的潜力。

---

## 开源项目与工具

### Gemma 4（Google）

Google 最新开源 AI 模型，Apache 2.0 许可证，四种规格，面向推理和 agent 工作流。31B 版本上下文可达 256K，能力与 Qwen 3.5 397B 可比。

> 🔗 https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

### DeerFlow：开源 SuperAgent 工作流引擎

使用 LLM 将复杂提示拆解为并行子 agent，合成研究报告、幻灯片和完整代码库。支持多模型后端、持久记忆和沙箱代码执行。

> 🔗 https://deerflow.tech/

### Microsoft Agent Framework 更新：Python SDK 新增 Code Skills

Agent Skills 新增纯代码定义能力、脚本执行和审批流程，面向开发者的技能管理更加灵活。

> 🔗 https://github.com/microsoft/agent-framework

### OpenClaw 部署教程

HyperAI 发布了使用免费 CPU 部署 OpenClaw 的教程，并支持集成飞书/Discord 等社交软件。

> 🔗 https://hyper.ai/en/news/49956

### 推理数据集汇编

HyperAI 汇编了来自 NVIDIA、OpenAI 及多家研究机构的开源推理数据集，涵盖数学、全景空间、Wiki 问答、科研任务、视觉常识等。

> 🔗 https://hyper.ai/en/news/50029

### 其他值得关注的工具更新

| 工具 | 更新内容 |
|------|---------|
| **Google Vids** | 基于 Veo 3.1 生成高质量视频片段，每月 10 次免费生成 |
| **CapCut Dreamina Seedance 2.0** | 美国上线，支持免费试用 |
| **Spotify AI Playlist** | 支持播客混入 AI 生成的播放列表 |
| **Perplexity Computer for Taxes** | AI 辅助美国联邦税申报 |
| **Google AI 邮箱** | Gmail 中测试 AI 驱动的收件箱功能（Google AI Ultra 计划） |
| **ChatGPT for CarPlay** | iOS 26.4 上线 Apple CarPlay 版 ChatGPT |

---

## 一周数字速览

| 指标 | 数据 |
|------|------|
| OpenAI 融资额 | $122B（科技史最大单轮） |
| OpenAI 估值 | $852B |
| ChatGPT 周活跃用户 | 9 亿+ |
| ChatGPT 付费用户 | 5000 万 |
| OpenAI 月收入 | $20 亿 |
| Claude Code 泄露代码行数 | 50 万行 |
| App Store Q1 新应用增长 | 84% YoY |
| Mythos Preview SWE-bench | 93.9% |
| Glasswing 安全投入 | $1 亿使用额度 + $400 万捐赠 |
| Qodo 融资 | $70M |
| Cognichip 融资 | $60M |

---

> **编辑说明：** 本期周报综合整理自 [AI-Weekly](https://ai-weekly.ai/)、[Global AI Community](https://globalai.community/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/) 等来源，经去重、筛选和编辑整理而成。覆盖时间范围：2026 年 4 月 1 日 – 4 月 8 日。
