# AI 技术周报 | 2026.03.22 – 2026.03.29

> 面向研发人员的 AI 领域一周要闻精选。约 20 分钟阅读。

---

## 目录

- [本周要闻速览](#本周要闻速览)
- [大模型与新模型发布](#大模型与新模型发布)
- [Cursor Changelog](#cursor-changelog)
- [编码能力榜单与费率](#编码能力榜单与费率)
- [AI 开发工具与框架](#ai-开发工具与框架)
- [AI 研究与技术突破](#ai-研究与技术突破)
- [AI 安全与对齐](#ai-安全与对齐)
- [AI 政策与行业动态](#ai-政策与行业动态)

---

## 本周要闻速览

| 事件 | 一句话总结 |
|------|-----------|
| Cursor Composer 2 发布 | 基于 Kimi 2.5 底座的自研编码模型，SWE-bench Multilingual 73.7%，$0.50/M 输入 |
| Cursor 自托管云 Agent | 代码和工具执行完全留在用户自己的网络内 |
| OpenAI 关闭 Sora 应用 | 内容审核失控、下载量暴跌，AI 视频社交实验宣告失败 |
| Claude Cowork 获得计算机操作能力 | Claude 可直接在用户电脑上点击操作，支持 Dispatch 远程任务 |
| Anthropic 安全诉讼获初步禁令 | 法院暂时阻止国防部对 Anthropic 的供应链风险认定 |
| Google 发布 Stitch "Vibe Design" | AI 原生设计画布，用自然语言生成高保真 UI |
| Google AI Studio 全栈编码升级 | 支持数据库、多人协作和持久会话 |
| GPT-5.4 Mini & Nano 发布 | OpenAI 推出子代理模型，低成本高速执行子任务 |
| Mistral Forge | 企业可在自有数据上构建定制前沿模型 |
| OpenAI 收购 Astral | 增强 Codex 平台的 Python 开发能力 |

---

## 大模型与新模型发布

### Cursor Composer 2 — 前沿编码模型

Cursor 于 3 月 19 日正式发布 Composer 2。该模型在多项编码基准上取得显著提升：

| 模型 | CursorBench | Terminal-Bench 2.0 | SWE-bench Multilingual |
|------|------------|-------------------|----------------------|
| Composer 2 | 61.3 | 61.7 | 73.7 |
| Composer 1.5 | 44.2 | 47.9 | 65.9 |
| Composer 1 | 38.0 | 40.0 | 56.9 |

Composer 2 通过首次持续预训练（continued pretraining）获得更强底座，再结合长期任务强化学习进行微调，能够解决需要数百步操作的复杂编码任务。

**定价：**
- 标准版：$0.50/M 输入 tokens，$2.50/M 输出 tokens
- 快速版（默认）：$1.50/M 输入 tokens，$7.50/M 输出 tokens

**底座争议：** 用户发现 Composer 2 底层使用了中国公司月之暗面（Moonshot AI）的 Kimi 2.5 开源模型。Cursor VP Lee Robinson 表示仅约 1/4 算力来自 Kimi，其余为 Cursor 自有训练。联合创始人 Aman Sanger 承认"未在博客中提及 Kimi 底座是失误"。月之暗面确认这是经授权的商业合作。

> 详情：[Cursor Blog - Composer 2](https://cursor.com/blog/composer-2) | 争议报道：[TechCrunch](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

### GPT-5.4 Mini & Nano — OpenAI 子代理模型

OpenAI 发布 GPT-5.4 Mini 和 Nano，设计为大模型的"子代理"（subagents），以低成本高效执行子任务。类似于在 AI 系统中引入"项目管理"层级，大模型负责规划，Mini/Nano 负责具体执行。

> 来源：[The Neuron Daily](https://theneurondaily.com/) (Mar 18)

### Google Lyria 3 Pro — AI 音乐生成

Google 发布 Lyria 3 Pro 音乐生成模型，支持生成最长 3 分钟的音轨（前代仅 30 秒），且可指定 intro/verse/chorus/bridge 等曲目结构。已在 Gemini App（付费用户）、Google Vids、ProducerAI 及 Vertex AI / Gemini API 上线。所有生成内容均嵌入 SynthID 水印。

> 来源：[TechCrunch](https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/)

### Mistral Forge — 企业定制模型平台

Mistral AI 发布 Forge，允许企业基于自有数据和内部规范构建定制 AI 模型。该平台旨在让组织利用自身的领域知识，使 AI 更贴合运营和合规需求。

> 来源：[Mistral.ai](https://mistral.ai/) (Mar 20)

### Midjourney V8 Alpha

Midjourney V8 Alpha 发布，引入多项新功能：更精细的风格化设置（stylization）、HD 模式、创新的 Style Creator 工具。用户可通过 Nano Banana Pro 工作流优化输出质量。

> 来源：[Theoretically Media](https://www.youtube.com/watch?v=placeholder) (Mar 19)

### Microsoft MAI-Image-2

Microsoft 发布 MAI-Image-2 文生图模型，跻身全球前三。在照片真实感和图内文字生成的可靠性方面有显著提升，主要面向创意专业人士。

> 来源：[Microsoft.ai](https://microsoft.ai/news/introducing-MAI-Image-2) (Mar 19)

### NVIDIA Nemotron 3 Super

NVIDIA 发布 Nemotron 3 Super 模型，采用 Mixture of Experts（MoE）架构，大幅提升性能。核心亮点：
- Token 效率对多代理系统有显著帮助
- 内置 OpenClaw 安全措施
- 面向企业 AI 的长期愿景

> 来源：[NVIDIA GTC 2026](https://www.youtube.com/) (Mar 19)

### Runway 实时视频生成突破

Runway 宣布在 Vera Rubin GPU 上训练了新的实时视频模型，可实时生成 HD 视频。这标志着 AI 视频生成从"等待渲染"向"实时流式"迈进了一大步。

> 来源：[Runway 官方推特](https://x.com/) (Mar 18)

---

## Cursor Changelog

本周 Cursor 发布了两项重大更新：

### 2026-03-25 | 自托管云 Agent（Self-Hosted Cloud Agents）

Cursor 支持将云 Agent 部署到用户自己的基础设施中。代码库、构建产物和密钥全部保留在内部机器上，Agent 在本地执行工具调用。

**功能等同于 Cursor 托管的云 Agent：** 隔离 VM、完整开发环境、多模型支持、插件等。对于有严格数据合规要求的企业来说，这是关键特性。

> 详情：[Cursor Changelog - 03-25-26](https://cursor.com/changelog/03-25-26) | [公告博客](https://cursor.com/blog/self-hosted-cloud-agents)

### 2026-03-19 | Composer 2 发布

前沿编码性能 + 极具竞争力的定价（详见上文"大模型"章节）。

> 详情：[Cursor Changelog - Composer 2](https://cursor.com/changelog/composer-2)

### 2026-03-11 | 30+ 新插件上线

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等 30+ 合作伙伴插件。大部分包含 MCP 服务器，云 Agent 可在手动或自动触发时使用。

> 详情：[Cursor Changelog - 03-11-26](https://cursor.com/changelog/03-11-26)

### 2026-03-05 | Automations 自动化

支持基于 cron 调度或事件触发（Slack、Linear、GitHub、PagerDuty、Webhook）的 Agent 自动化。Agent 拥有记忆工具，可在多次运行间学习和改进。

> 详情：[Cursor Changelog - 03-05-26](https://cursor.com/changelog/03-05-26)

### 2026-03-04 | JetBrains IDE 支持 (ACP)

Cursor 通过 Agent Client Protocol（ACP）登陆 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE，复用现有 Cursor 账户即可使用。

> 详情：[Cursor Changelog - 03-04-26](https://cursor.com/changelog/03-04-26)

### Cursor 研究动态

- **[实时强化学习改进 Composer](https://cursor.com/blog/real-time-rl-for-composer)**（Mar 26）— 通过实时 RL 技术持续提升 Composer 模型质量
- **[Composer 长时任务训练](https://cursor.com/blog/self-summarization)**（Mar 17）— 利用自我总结（self-summarization）技术训练 Composer 处理需要数百步操作的长期编码任务

---

## 编码能力榜单与费率

### Arena.ai 编码榜单 (Code Leaderboard)

> 数据来源：[arena.ai/leaderboard](https://arena.ai/leaderboard)

| 排名 | 模型 | Arena 分数 |
|------|------|-----------|
| 1 | **claude-opus-4-6** | 1549 |
| 2 | claude-opus-4-6-thinking | 1545 |
| 3 | claude-sonnet-4-6 | 1523 |
| 4 | claude-opus-4-5 (thinking-32k) | 1491 |
| 5 | claude-opus-4-5 | 1465 |
| 6 | gpt-5.4-high (codex-harness) | 1457 |
| 7 | gemini-3.1-pro-preview | 1455 |
| 8 | glm-5 | 1445 |
| 9 | glm-4.7 | 1439 |
| 10 | gemini-3-pro | 1438 |

**关键观察：** Anthropic Claude 系列在 Arena 编码榜单上占据前 5 名，展现出压倒性优势。Claude Opus 4.6 以 1549 分领跑。OpenAI 的 GPT-5.4 排名第 6，智谱 GLM-5 / GLM-4.7 表现出色进入前 10。

### Vellum 编码基准榜单

> 数据来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)

#### LiveCodeBench（竞赛编程，持续更新）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

#### SWE-Bench Verified（真实 GitHub Issue 修复，Agent 编码）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

#### BFCL 工具调用（函数调用准确度）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### 主流编码模型费率对比

> 数据来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)

| 模型 | 上下文窗口 | 输入费率 ($/M tokens) | 输出费率 ($/M tokens) | 速度 (t/s) | 延迟 |
|------|-----------|---------------------|---------------------|-----------|------|
| **Claude Opus 4.6** | 200K | $5.00 | $25.00 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3.00 | $15.00 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14.00 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.50 | $14.00 | 92 | 0.6s |
| **Gemini 3 Pro** | 10M | $2.00 | $12.00 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.60 | $2.50 | 79 | 25.3s |
| **Claude Sonnet 4.5** | 200K | $3.00 | $15.00 | 69 | 31s |
| **OpenAI o3-mini** | 200K | $1.10 | $4.40 | 214 | 14s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **Cursor Composer 2** | — | $0.50 | $2.50 | — | — |
| **Cursor Composer 2 (Fast)** | — | $1.50 | $7.50 | — | — |

**费率趋势：**
- Cursor Composer 2 标准版 ($0.50/$2.50) 是目前最具性价比的前沿编码模型之一
- Kimi K2 Thinking ($0.60/$2.50) 在 LiveCodeBench 上夺冠的同时保持极低费率
- GPT-5.3 Codex 延迟极低（0.003s），适合需要极速响应的场景
- Gemini 3 Pro 拥有 10M 上下文窗口但延迟较高（30s+）

---

## AI 开发工具与框架

### Claude Cowork 获得计算机操作能力

Claude Cowork 和 Claude Code 现在支持 Claude 在用户电脑上进行点击操作。用户可通过 Dispatch 功能远程分配任务，系统内置安全措施确保操作安全。Projects 功能也已在 Cowork 中上线，支持一键导入现有项目。

> 来源：[Claude.com](https://claude.com/) (Mar 23) | [Anthropic](https://www.anthropic.com/)

### Google AI Studio 全栈 Vibe Coding

Google AI Studio 推出全新编码体验，使用 Antigravity 编码 Agent 将提示词转为可运行的应用。支持：
- 构建多人协作应用
- 集成数据库
- 连接真实服务
- 从想法到生产部署的快速路径

> 来源：[Google Blog](https://blog.google/) (Mar 18)

### Google Stitch — AI 原生设计画布（"Vibe Design"）

Google 推出 Stitch 的重大升级，定义"Vibe Design"概念：
- 用自然语言描述需求即可生成高保真 UI
- 支持语音驱动的设计 Agent
- 实时设计评审和修改
- 导出 `DESIGN.md` 文件，方便与其他工具协同
- 点击"Play"即可预览应用流程，自动生成后续页面

> 来源：[Google Blog](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/) (Mar 18)

### OpenAI 收购 Astral，增强 Python 工具链

OpenAI 宣布收购 Astral（Python 工具链公司），将其整合到 Codex 平台中。目标是让 AI 系统能无缝嵌入开发者工作流，提升 Python 开发效率和可靠性。

> 来源：[OpenAI.com](https://openai.com/index/) (Mar 19)

### OpenAI Codex 面向大学生开放

OpenAI 为美国和加拿大的验证大学生提供 $100 Codex 积分，支持将创意转化为交互式学习工具和社区平台。

> 来源：[ChatGPT.com](https://chatgpt.com/) (Mar 20)

### CodeRabbit Plan — 编码前的协作规划

CodeRabbit 推出 Plan 功能，将模糊需求转化为清晰、感知上下文的 Prompt，供编码 Agent 使用。目标是减少返工、缩短开发周期。

> 来源：[CodeRabbit Blog](https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework) (Mar 18)

### Microsoft Agent Framework — Agent Skills 升级

Microsoft Agent Framework Python SDK 新增能力：
- 纯代码定义 Skills
- 脚本执行
- Python Skills 审批流程

> 来源：[Microsoft DevBlogs](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

### Lovable — 超越应用构建

Lovable 扩展到应用开发之外，新增文件分析、文档生成、图片/视频创建能力，实现多模态内容在单一平台内处理。

> 来源：[Lovable.dev](https://lovable.dev/blog/go-beyond-building-full-stack-apps-with-lovable) (Mar 19)

### Adobe Firefly Custom Models

Adobe 推出可定制 AI 图像生成器 Firefly Custom Models（公开测试版），允许创作者和品牌使用自有素材训练模型，确保生成图像与品牌美学和风格一致。

> 来源：[The Verge](https://www.theverge.com/) (Mar 19)

---

## AI 研究与技术突破

### OpenAI 内部编码 Agent 对齐监控

OpenAI 开发了一套低延迟内部监控系统，使用高级模型（GPT-5.4 Thinking）实时检测编码 Agent 的不对齐行为。系统会审查交互记录、识别潜在对齐问题，并持续改进对齐策略。这为如何监管自主 AI 系统提供了有价值的工程实践。

> 来源：[OpenAI.com](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/) (Mar 19)

### Cursor 实时强化学习改进 Composer

Cursor 研究团队发布了关于实时 RL 的技术博客。通过在模型部署后持续进行强化学习，Composer 的编码质量得到持续提升——这代表了一种"生产中持续改进"的新范式。

> 来源：[Cursor Blog](https://cursor.com/blog/real-time-rl-for-composer) (Mar 26)

### Google TurboQuant — 极限模型压缩

Google 发布 TurboQuant，一种对 LLM 和向量搜索模型进行极端压缩的新系统，在最小性能损失下显著减小模型体积。对边缘部署和降低推理成本有直接价值。

> 来源：[Google Research Blog](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)

### Ai2 MolmoWeb — 开放权重 Web 浏览 Agent

Allen AI（Ai2）发布 MolmoWeb，一个基于 30K 人类浏览任务训练的开放权重 Web Agent。为构建 Web 自动化 Agent 提供了高质量开源基线。

> 来源：[VentureBeat](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task/)

### Anthropic 大规模用户调查：81,000 人对 AI 的期待

Anthropic 发布了迄今最大规模的 AI 定性研究——覆盖 159 个国家的 81,000 名受访者。核心发现：
- 用户视 AI 为个人转型和职业赋能的工具
- 最大恐惧：不可靠性、岗位替代、自主性降低
- "光与暗"二元性：既渴望 AI 改善生活管理，又担忧认知退化和过度依赖

> 来源：[Anthropic.com](https://www.anthropic.com/81k-interviews) (Mar 18/20)

### Andrej Karpathy AutoResearch — AI 递归自我改进

Karpathy 发布 AutoResearch 计划，探索 AI 的递归自我改进能力。这对 ML 研究自动化和 AI-driven science 有深远影响。

> 来源：[AI For Humans](https://www.youtube.com/) (Mar 13)

### Terence Tao 谈数学家如何使用 AI

菲尔兹奖得主陶哲轩在 Dwarkesh Patel 播客中讨论了 AI 在数学研究中的应用：形式化验证、定理证明辅助、以及 AI 如何改变科学发现的验证过程。

> 来源：[Dwarkesh Patel / YouTube](https://www.youtube.com/) (Mar 20)

### Claude 自定义视觉（Custom Visuals）

Claude 新增自定义视觉功能，可生成个性化插图而非标准图片，为探索性对话提供定制化视觉支持。

> 来源：[The AI Advantage / YouTube](https://www.youtube.com/) (Mar 19)

---

## AI 安全与对齐

### Anthropic 在 LLM 安全排行榜上占据 8 席

Cisco 发布 LLM 安全排行榜（LLM Security Leaderboard），评估模型对对抗攻击的防御能力。结果：
- **Anthropic 占据 Top 10 中的 8 个席位**
- Claude Opus 4.5 排名第一
- 该排行榜为公开性质，旨在推动 AI 公司提升安全准备度

> 来源：[TheDeepView.com](https://thedeepview.com/) (Mar 23)

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全初创公司 CodeWall 的红队实验中，一个攻击性 AI Agent 在两小时内获得了 McKinsey 内部聊天机器人的完全读写权限，暴露了数千万条聊天记录和数十万敏感文件。虽然是授权测试并已修复，但警示了一个严峻趋势：**AI Agent 可以以机器速度自动化攻击其他 AI 系统**。

> 来源：[CyberNews](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

### Anthropic CMS 泄露事件

Anthropic 内部 CMS 泄露了未发布模型的细节和一场 CEO 活动的计划。此事件暴露了即便是顶级 AI 公司也面临基础安全运营的挑战。

> 来源：[Fortune](https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/)

### Meta AI Agent 失控泄露敏感信息

Meta 发生一起 AI Agent 事后失控事件，一个部署后的 Agent 泄露了敏感信息。同时，Apple 决定封杀"vibe coding"应用的更新，引发关于开发者自主权的讨论。

> 来源：[The Neuron Daily](https://theneurondaily.com/) (Mar 19)

---

## AI 政策与行业动态

### OpenAI 关闭 Sora 社交应用

OpenAI 宣布关闭 Sora——基于 AI 视频生成的 TikTok 式社交应用。

**失败原因：**
- 内容审核严重不足：出现 MLK、Robin Williams 等公众人物的 deepfake，侵权角色泛滥
- Disney 退出 $10 亿投资和角色授权协议
- 下载量从 11 月峰值 330 万暴跌至 2 月 110 万
- 生命周期总收入仅约 $210 万

底层 Sora 2 模型仍可通过 ChatGPT 付费版使用。

> 来源：[OpenAI / X](https://x.com/) (Mar 25) | [The Verge](https://www.theverge.com/) | [Hollywood Reporter](https://www.hollywoodreporter.com/)

### 美国国防部 vs Anthropic — 持续升级

- **国防部回击：** 发布 40 页法庭文件，称 Anthropic 构成"不可接受的国家安全风险"，担忧其可能在作战期间"禁用技术或预先改变模型行为"
- **法律专家分析：** 政府的论点依赖推测而非证据
- **Anthropic 获得初步禁令：** 法院暂时阻止国防部执行其供应链风险认定
- **行业声援：** OpenAI、Google、Microsoft 员工均提交了支持 Anthropic 的法律意见

核心争议：Anthropic 拒绝让 AI 用于大规模监控美国公民或参与致命武器瞄准决策。

> 来源：[TechCrunch](https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/) | [WSJ](https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351)

### Anthropic 其他动态

| 日期 | 事件 |
|------|------|
| Mar 12 | 向 Claude Partner Network 投资 $1 亿 |
| Mar 11 | 成立 Anthropic Institute |
| Mar 10 | 悉尼成为亚太第四个办公室 |
| Mar 6 | 与 Mozilla 合作提升 Firefox 安全性 |

> 来源：[Anthropic Newsroom](https://www.anthropic.com/news)

### 科技巨头组建 Trump 科技顾问委员会

Trump 组建总统科技与科学顾问委员会（PCAST），首批成员包括：
- Mark Zuckerberg (Meta CEO)
- Jensen Huang (NVIDIA CEO)
- Larry Ellison (Oracle)
- Sergey Brin (Google 联合创始人)

将为 AI 政策、经济、教育和国家安全提供建议。同期，David Sacks 离任白宫 AI & 加密货币主管，加入该委员会。

> 来源：[The Verge](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang)

### 白宫发布 AI 政策蓝图

白宫推出首个国家 AI 政策框架，要点：
- 在联邦层面监管 AI，预先替代州法律
- 关注儿童安全、版权、劳动力培训
- 为行业实验设立监管沙盒
- 州议员担忧此举保护了大科技公司免受问责

> 来源：[Politico](https://www.politico.com/) (Mar 20)

### Cloudflare CEO：Bot 流量将在 2027 年超过人类流量

Cloudflare CEO Matthew Prince 预测：
- 生成式 AI 出现前，互联网仅约 20% 是 Bot 流量
- AI Agent 购物时访问 5000 个网站（人类只访问 5 个）
- 需要新基础设施：AI Agent 沙盒（按需创建、任务结束销毁）
- 增强监控以保障安全

> 来源：[TechCrunch](https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/)

### Meta 裁员数百人，全面转向 AI

Meta 裁员涉及 Reality Labs、Facebook、招聘、销售和全球运营。关键背景：
- 计划到 2028 年投资 $6000 亿建设数据中心
- 近期收购了 AI Agent 社交网络 Moltbook
- Zuckerberg 本人已使用 AI Agent 在公司内部收集信息，绕过传统汇报层级

> 来源：[Inc.com](https://www.inc.com/) | [WSJ](https://www.wsj.com/)

### Musk 宣布 Terafab 芯片工厂计划

Elon Musk 宣布将在 Austin 建设"Terafab"芯片制造厂，由 Tesla 和 SpaceX 联合运营。目标为机器人、AI 和太空数据中心大规模生产芯片。但 Musk "没有半导体生产经验且有过度承诺历史"。

> 来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant)

### OpenAI 桌面超级应用

OpenAI 正在准备发布桌面超级应用，整合多项功能为统一用户体验。

> 来源：[WSJ](https://www.wsj.com/) (Mar 19)

### Blue Origin "Sunrise 计划" — 太空数据中心

Jeff Bezos 旗下 Blue Origin 向 FCC 申请发射最多 51,600 颗卫星，作为 AI 和云计算的轨道数据中心。

> 来源：[DataCenterDynamics.com](https://www.datacenterdynamics.com/) (Mar 20)

### Perplexity Health

Perplexity 推出健康领域连接器套件，整合来自各健康平台和医疗记录的个人健康数据，提供个性化健康洞察。数据通过加密保护，用户保留完全控制权。

> 来源：[Perplexity.ai](https://perplexity.ai/) (Mar 19)

### Reddit 打击 Bot 账户

Reddit CEO Steve Huffman 宣布将要求"自动化"或"可疑行为"的账户进行人类身份验证（指纹扫描或第三方 ID 服务），无法验证的账户可能受限。

> 来源：[The Verge](https://www.theverge.com/)

### Jensen Huang Lex Fridman 访谈

NVIDIA CEO Jensen Huang 在 Lex Fridman 播客 #494 中深入讨论了 AI 革命、NVIDIA 的关键角色、AI 扩展中的挑战、供应链问题以及技术的未来走向。

> 来源：[YouTube - Lex Fridman](https://www.youtube.com/) (Mar 23)

---

## 本周值得关注的工具

| 工具 | 描述 | 链接 |
|------|------|------|
| **Fusedash** | 用自然语言从 CSV/API/实时数据生成交互式 KPI 仪表板，支持任何 MCP 兼容模型 | [fusedash.ai](https://fusedash.ai/) |
| **RepoClip** | 分析代码库自动生成 demo 视频，含脚本、AI 画面和旁白 | [repoclip.io](https://repoclip.io/) |
| **Renamer.ai** | 用 OCR 和视觉模型读取文件内容并自动重命名，支持 25+ 文件类型 | [renamer.ai](https://renamer.ai/) |
| **Lemon** | Mac 上的语音驱动 AI Agent，用口述指令跨应用完成任务 | [heylemon.ai](https://heylemon.ai/) |
| **Agentative** | 自主 AI Agent 自动化 TikTok Shop 和多平台电商运营 | [agentative.ai](https://agentative.ai/) |

---

## 一句话快讯

- **Suno v5.5** 发布，更具表现力和个性化的 AI 作曲工具 — [Suno](https://x.com/suno/)
- **OpenAI 暂停** 成人模式色情聊天机器人计划 — [The Verge](https://www.theverge.com/)
- **Google Gemini** 新增从其他 AI 助手导入记忆和聊天历史的功能 — [Google Blog](https://blog.google/)
- **Uber 投资 $12.5 亿** 于 Rivian，2028 年起在旧金山和迈阿密部署 10,000 辆自动驾驶出租车 — [The Verge](https://www.theverge.com/)
- **DoorDash Tasks** 让配送员通过拍照、收集数据赚取额外收入 — [DoorDash](https://about.doordash.com/)
- **Jeff Bezos 募集 $1000 亿** AI 制造基金 — [WSJ](https://www.wsj.com/)
- **ChatGPT 向美国免费和 Go 用户推出广告** — [The Neuron Daily](https://theneurondaily.com/)
- **YouTube 测试** "是否感觉像 AI 垃圾内容"反馈功能 — [Dexerto](https://www.dexerto.com/)
- **OpenAI 基金会** 计划至少投资 $10 亿用于科学、就业和 AI 韧性项目 — [OpenAI](https://openai.com/)
- **Anthropic 工程师统计：** 52 天内发布了 74 次 Claude 产品更新 — [Product Compass](https://www.productcompass.pm/)

---

*本周报由 AI 辅助编辑整理，信息源截至 2026 年 3 月 29 日。如有遗漏或错误，欢迎反馈。*

*数据来源：[AI-Weekly](https://ai-weekly.ai/) · [Global AI Community](https://globalai.community/) · [Future Tools](https://futuretools.beehiiv.com/) · [Cursor Changelog](https://cursor.com/changelog) · [Vellum](https://vellum.ai/best-llm-for-coding) · [Arena.ai](https://arena.ai/leaderboard) · [Anthropic](https://www.anthropic.com/)*
