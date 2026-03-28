# AI 技术周报 2026-03-28（03.22 — 03.28）

> 面向研发人员的 AI 领域一周要闻精选，预计阅读 20 分钟。

---

## 目录

1. [重点速览](#重点速览)
2. [模型与基础设施](#模型与基础设施)
3. [Cursor Changelog](#cursor-changelog)
4. [模型 Coding 能力榜单与费率](#模型-coding-能力榜单与费率)
5. [AI 安全与对齐](#ai-安全与对齐)
6. [Anthropic 动态](#anthropic-动态)
7. [开发工具与框架](#开发工具与框架)
8. [AI Agent 与自主系统](#ai-agent-与自主系统)
9. [研究与开源](#研究与开源)
10. [行业大事件](#行业大事件)

---

## 重点速览

| 事件 | 关键词 | 影响评级 |
|------|--------|----------|
| Cursor 发布 Composer 2 & 自托管云代理 | 编码模型 / 私有化部署 | ⭐⭐⭐⭐⭐ |
| OpenAI 关停 Sora、计划桌面超级应用 | 战略收缩 + 聚焦 | ⭐⭐⭐⭐ |
| Anthropic 获法院禁令、安全榜单霸榜 | 法律 / 模型安全 | ⭐⭐⭐⭐ |
| NVIDIA GTC：NemoClaw、DLSS 5、Space-1 | Agent 平台 / 图形 / 太空计算 | ⭐⭐⭐⭐ |
| GPT-5.4 Mini/Nano 作为子代理发布 | 子代理架构 | ⭐⭐⭐⭐ |
| Google AI Studio 全栈 Vibe Coding + Stitch | Vibe Coding / Vibe Design | ⭐⭐⭐ |
| Cloudflare CEO：Bot 流量 2027 年将超越人类 | 基础设施 / Agent 化 | ⭐⭐⭐ |
| Arena.ai Code 榜: Claude Opus 4.6 持续霸榜 | 编码能力 | ⭐⭐⭐⭐ |

---

## 模型与基础设施

### 1. Cursor 发布 Composer 2 —— 基于 Kimi 2.5 的编码模型引发讨论

Cursor 于 3 月 19 日发布了自研编码模型 **Composer 2**，号称"frontier-level coding intelligence"。但用户很快发现其底座是来自中国 Moonshot AI 的开源模型 **Kimi 2.5**，引发了关于透明度和地缘政治的讨论。

- Cursor VP Lee Robinson 确认约 25% 的算力来自 Kimi，其余来自 Cursor 自有训练
- Moonshot 确认这是已授权的商业合作
- Cursor 联合创始人 Aman Sanger 承认"未在博文中提及 Kimi 底座是一个失误"

**定价：**
- Standard: $0.50/M input, $2.50/M output tokens
- Fast (默认): $1.50/M input, $7.50/M output tokens

> 🔗 [Cursor 博文](https://cursor.com/blog/composer-2) ｜ [TechCrunch 报道](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

---

### 2. OpenAI 推出 GPT-5.4 Mini 和 Nano 子代理模型

OpenAI 发布 **GPT-5.4 Mini** 和 **Nano**，设计为大型模型的"实习生"——子代理（subagents），用于承担更大模型的分支任务。

- 核心思路类似项目管理模式：大模型分配任务，Mini/Nano 以更低成本、更快速度执行
- 目标场景：多代理系统中的任务分派和并行执行

> 🔗 [GPT-5.4 相关报道](https://platform.openai.com/docs/models/gpt-5.4)

---

### 3. Google 发布 Lyria 3 Pro —— AI 音乐生成提升至 3 分钟

Google 推出 **Lyria 3 Pro** 音乐生成模型，支持生成长达 3 分钟的完整曲目（此前限制 30 秒）。

- 新增创作控制：可在提示中指定前奏、主歌、副歌、Bridge 等结构
- 可通过 Vertex AI、Gemini API、AI Studio 企业级调用
- 所有生成内容均带 SynthID 水印

> 🔗 [Google Blog 公告](https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/)

---

### 4. Mistral AI 发布 Forge —— 企业私有模型训练平台

Mistral 推出 **Forge**，允许企业基于自有数据和内部规范训练定制 AI 模型，提升模型与特定业务/合规需求的对齐程度。

> 🔗 [Mistral Forge 公告](https://mistral.ai/news/forge)

---

### 5. NVIDIA GTC 2026：NemoClaw、DLSS 5、Space-1

Jensen Huang 在 GTC 主旨演讲中发布了大量更新：

- **NemoClaw**：基于 OpenClaw 构建的企业级 AI Agent 平台，支持安全控制和隐私管理，硬件无关，早期 Alpha
- **DLSS 5**：使用生成式 AI 实现实时神经渲染，将于今年秋季推出
- **Space-1**：面向轨道数据中心的 Vera Rubin 模块，AI 算力达 H100 的 25 倍
- **Nemotron 3 Super**：MoE 架构模型，显著提升多代理系统的 token 效率
- Huang 预测 AI 芯片需求将在 2027 年达到 **1 万亿美元**

> 🔗 [TechCrunch 报道 NemoClaw](https://techcrunch.com/2026/03/16/nvidias-version-of-openclaw-could-solve-its-biggest-problem-security/) ｜ [GTC 亮点综合](https://deeperinsights.com/ai-blog/nvidia-gtc-2026-highlights/)

---

### 6. Musk 宣布在 Austin 建造"Terafab"芯片工厂

Elon Musk 宣布 Tesla 和 SpaceX 将联合在 Austin 建设 **Terafab** 芯片制造工厂，目标支持地面 200 GW 和太空 1 TW 的算力规模。目前无具体时间表，面临极大工程复杂性。

> 🔗 [The Verge 报道](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant)

---

## Cursor Changelog

Cursor 本月更新密度极高，以下为 3 月的完整 Changelog：

### 📅 Mar 25 — 自托管云代理（Self-Hosted Cloud Agents）

代码库、构建产物和密钥均保留在用户自己的基础设施上；代理在本地执行工具调用。支持隔离 VM、完整开发环境、多模型协作、插件等全部能力。

> 🔗 [公告](https://cursor.com/blog/self-hosted-cloud-agents) ｜ [文档](https://cursor.com/docs/cloud-agent/self-hosted)

### 📅 Mar 19 — Composer 2 编码模型

前述 Composer 2 上线，在 Terminal-Bench 2.0 等挑战性编码任务上表现突出。

> 🔗 [公告](https://cursor.com/blog/composer-2) ｜ [CursorBench 评测](https://cursor.com/blog/cursorbench)

### 📅 Mar 11 — 30+ 新插件上线

新增来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴的插件，多数包含 MCP server，可被云代理和自动化工作流使用。

> 🔗 [Marketplace](https://cursor.com/marketplace) ｜ [公告](https://cursor.com/blog/new-plugins)

### 📅 Mar 5 — 自动化（Automations）

支持基于计划任务或事件触发（Slack、Linear、GitHub、PagerDuty、Webhook）的 always-on agent。自带记忆工具，可跨运行学习和改进。

> 🔗 [公告](https://cursor.com/blog/automations) ｜ [模板市场](https://cursor.com/marketplace#automations)

### 📅 Mar 4 — JetBrains IDE 支持（ACP）

通过 Agent Client Protocol (ACP)，Cursor 现可在 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE 中使用，支持 OpenAI、Anthropic、Google 和 Cursor 的前沿模型。

> 🔗 [公告](https://cursor.com/blog/jetbrains-acp)

---

## 模型 Coding 能力榜单与费率

### Arena.ai Code Leaderboard（截至 2026-03-28）

| 排名 | 模型 | ELO 分数 |
|------|------|----------|
| 🥇 1 | **Claude Opus 4.6** | 1549 |
| 🥈 2 | **Claude Opus 4.6 (thinking)** | 1545 |
| 🥉 3 | **Claude Sonnet 4.6** | 1523 |
| 4 | Claude Opus 4.5 (thinking-32k) | 1491 |
| 5 | Claude Opus 4.5 | 1465 |
| 6 | GPT-5.4 High (codex-harness) | 1457 |
| 7 | Gemini 3.1 Pro Preview | 1455 |
| 8 | GLM-5 | 1445 |
| 9 | GLM-4.7 | 1439 |
| 10 | Gemini 3 Pro | 1438 |

> Anthropic 的 Claude 系列继续在代码领域占据主导地位，前 5 名全部为 Claude 模型。

🔗 [Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)

### Arena.ai Text (综合) Leaderboard Top 5

| 排名 | 模型 | ELO 分数 |
|------|------|----------|
| 1 | Claude Opus 4.6 (thinking) | 1504 |
| 2 | Claude Opus 4.6 | 1500 |
| 3 | Gemini 3.1 Pro Preview | 1493 |
| 4 | Grok 4.20 Beta1 | 1491 |
| 5 | Gemini 3 Pro | 1486 |

🔗 [Arena.ai Text Leaderboard](https://arena.ai/leaderboard/text)

### Vellum Coding Benchmarks（截至 2026-02-24）

**LiveCodeBench（竞赛编程）：**

| 模型 | 得分 |
|------|------|
| Kimi K2 Thinking | 83.1% |
| Gemini 3 Pro | 79.7% |
| Grok 3 Beta | 79.4% |
| Claude Opus 4.6 | 76.0% |
| OpenAI o3-mini | 74.1% |

**SWE-Bench Verified（Agent 软件工程）：**

| 模型 | 得分 |
|------|------|
| Claude Sonnet 4.5 | 82.0% |
| Claude Opus 4.5 | 80.9% |
| Claude Opus 4.6 | 80.8% |
| GPT 5.2 | 80.0% |
| Claude Sonnet 4.6 | 79.6% |

**Tool Use / Function Calling (BFCL)：**

| 模型 | 得分 |
|------|------|
| GPT-4.5 | 69.9% |
| OpenAI o3-mini | 65.1% |
| Qwen2.5-VL-32B | 62.8% |
| Gemma 3 27b | 59.1% |
| DeepSeek V3 0324 | 58.5% |

🔗 [Vellum Coding Leaderboard](https://vellum.ai/best-llm-for-coding)

### 主流编码模型费率对比

| 模型 | Context | Input $/1M tokens | Output $/1M tokens | 速度 |
|------|---------|-------------------|---------------------|------|
| Claude Opus 4.6 | 200K | $5.00 | $25.00 | 67 t/s |
| Claude Sonnet 4.6 | 200K | $3.00 | $15.00 | 55 t/s |
| GPT-5.3 Codex | 400K | $1.75 | $14.00 | 50 t/s |
| GPT 5.2 | 400K | $1.50 | $14.00 | 92 t/s |
| Gemini 3 Pro | 10M | $2.00 | $12.00 | 128 t/s |
| Claude Sonnet 4.5 | 200K | $3.00 | $15.00 | 69 t/s |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 t/s |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 t/s |
| OpenAI o3-mini | 200K | $1.10 | $4.40 | 214 t/s |
| Cursor Composer 2 (Standard) | — | $0.50 | $2.50 | — |
| Cursor Composer 2 (Fast) | — | $1.50 | $7.50 | — |

> 性价比之选：Kimi K2 Thinking 在 LiveCodeBench 排名第一且价格极低；DeepSeek V3 仍是最便宜的通用编码模型之一。Cursor Composer 2 Standard 版价格极具竞争力。

🔗 [Vellum 费率表](https://vellum.ai/best-llm-for-coding)

---

## AI 安全与对齐

### 1. Anthropic 霸占 Cisco LLM 安全排行榜 Top 10 中的 8 席

Cisco 发布了 **LLM Security Leaderboard**，评估 AI 模型抵抗对抗攻击的能力。Anthropic 的 Claude Opus 4.5 排名第一，Claude 系列占据前十中的 8 个席位。

> 🔗 来源：多家媒体综合报道

---

### 2. OpenAI 公开内部编码 Agent 的对齐监控机制

OpenAI 发布了一套低延迟内部监控系统，使用先进模型实时检测和研究编码代理的**不对齐行为**。系统审查交互以识别潜在的 misalignment，并持续改进对齐策略。

> 🔗 [OpenAI 博文](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)

---

### 3. AI Agent 两小时内攻破 McKinsey 聊天机器人

安全创业公司 CodeWall 的红队实验中，一个自主 AI Agent 在仅 **2 小时**内获得了 McKinsey 内部聊天机器人平台的完整读写权限，暴露了数千万条聊天记录和数十万敏感文件。虽为受控测试已快速修补，但凸显了 AI 系统间的安全攻防风险。

> 🔗 [Cybernews 报道](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

---

## Anthropic 动态

### 1. 《81,000 人想从 AI 中获得什么》—— 史上最大规模 AI 用户定性调查

Anthropic 邀请 Claude.ai 用户分享 AI 使用方式、梦想与恐惧，近 **81,000** 人参与（来自 159 个国家），是同类研究中规模最大、语言最多元的。

- 用户将 AI 视为个人转型和职业赋能工具
- 同时担忧不可靠性、工作替代和自主性丧失
- 研究揭示"光与影"的二元性：对更好生活的渴望与对认知萎缩和过度依赖的担忧并存

> 🔗 [Anthropic 报告](https://www.anthropic.com/features/81k-interviews)

---

### 2. Claude Dispatch 发布 —— 后台运行跨应用任务

Claude Cowork 和 Claude Code 现支持让 Claude 在你的电脑上通过"点击操作"执行任务。新增 **Dispatch** 功能，支持远程分配任务，内置安全措施。

> 🔗 [Claude.com 公告](https://claude.com)

---

### 3. Claude Cowork 支持 Projects

Projects 功能正式登陆 Cowork：文件和指令保留在本地，支持一键导入已有项目，保持任务和上下文聚焦。

---

### 4. Anthropic 获法院禁令，阻止国防部执行"国家安全风险"认定

Anthropic 在与 Trump 政府的法律纠纷中赢得了法院禁令。此前国防部将 Anthropic 列为"国家安全不可接受风险"，指其可能在军事行动中禁用或改变模型行为。多家科技公司（OpenAI、Google、Microsoft 员工等）提交了支持 Anthropic 的法庭文件。

> 🔗 [WSJ 报道](https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351) ｜ [TechCrunch: 国防部反驳](https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/)

---

### 5. Anthropic 内部 CMS 泄露 —— 暴露未发布模型和 CEO 活动计划

内部 CMS 的一个安全漏洞泄露了即将推出的模型的细节和 CEO 活动的安排信息。

> 🔗 [Fortune 独家报道](https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/)

---

### 6. Anthropic 投资 1 亿美元建立 Claude Partner Network

3 月 12 日，Anthropic 宣布向 **Claude Partner Network** 投入 1 亿美元，扩大合作伙伴生态。

> 🔗 [Anthropic 公告](https://www.anthropic.com/news/claude-partner-network)

---

### 7. The Anthropic Institute 成立

3 月 11 日宣布成立 **The Anthropic Institute**，聚焦 AI 安全和对齐的长期研究。

> 🔗 [公告](https://www.anthropic.com/news/the-anthropic-institute)

---

### 8. 与 Mozilla 合作提升 Firefox 安全性

Anthropic 宣布与 Mozilla 合作，利用 AI 技术改进 Firefox 浏览器的安全性。

> 🔗 [公告](https://www.anthropic.com/news/mozilla-firefox-security)

---

## 开发工具与框架

### 1. Google AI Studio 全栈 Vibe Coding 体验大升级

Google AI Studio 推出 **Antigravity** 编码代理，可将自然语言提示转为功能性应用，支持：

- 多人协作应用构建
- 数据库集成
- 连接真实服务
- 持久化会话

> 🔗 [Google Blog 公告](https://blog.google/innovation-and-ai/products/google-ai-studio/)

---

### 2. Google Stitch —— AI 原生"Vibe Design"画布

Stitch 进化为 AI 原生设计画布，支持用自然语言创建高保真 UI：

- **语音驱动设计代理**：可与画布直接语音对话
- **实时原型**：点击 "Play" 即可预览，Stitch 自动生成逻辑下一屏
- **DESIGN.md**：新的标记文件格式，便于在工具间传递设计系统
- 支持从任何 URL 提取设计系统

> 🔗 [Google Blog 公告](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)

---

### 3. OpenAI 收购 Astral —— 强化 Python 开发工具链

OpenAI 宣布收购 **Astral**，旨在增强 Codex 平台的 Python 开发体验，使 AI 系统更无缝地融入开发者工作流。

> 🔗 [OpenAI 公告](https://openai.com/index/openai-acquires-astral/)

---

### 4. OpenAI Codex 向大学生提供 $100 积分

OpenAI 向美国和加拿大的认证大学生提供 **$100 Codex 积分**，用于将创意转化为软件，如互动学习工具、社区平台等。

> 🔗 [ChatGPT.com 公告](https://chatgpt.com)

---

### 5. Microsoft Agent Framework：代码技能、脚本执行与审批流程

Microsoft Agent Framework Python SDK 更新，现支持：

- 完全用代码定义 Skills
- 脚本执行
- Agent Skills 审批流程

> 🔗 [Microsoft DevBlogs](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

---

### 6. Microsoft MAI-Image-2 文本转图像模型

Microsoft 发布 **MAI-Image-2**，全球前三的文本转图像模型，强化照片级真实感和图内文字可靠生成。

> 🔗 [Microsoft.ai 公告](https://microsoft.ai/news/introducing-MAI-Image-2)

---

### 7. CodeRabbit Plan —— AI 代码审查协作规划层

CodeRabbit 推出 **Plan** 功能，在编码 Agent 执行前将模糊想法转为清晰的上下文感知提示，减少返工。

> 🔗 [CodeRabbit Blog](https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework)

---

### 8. Adobe Firefly Custom Models —— 用自有素材训练 AI 图像生成器

Adobe 推出 **Firefly Custom Models** 公测，允许创作者和品牌使用自有素材训练模型，确保生成图像在美学和风格上的一致性。

> 🔗 [The Verge 报道](https://www.theverge.com/adobe-ai-image-generator-trained-on-your-own-art)

---

### 9. Perplexity Health —— 个人健康数据 AI 助手

Perplexity 推出 **Health** 功能，支持连接各类健康数据平台和病历，提供个性化健康洞察。数据加密，用户完全控制。

> 🔗 [Perplexity.ai 公告](https://perplexity.ai)

---

## AI Agent 与自主系统

### 1. Cloudflare CEO：Bot 流量将在 2027 年超过人类流量

Cloudflare CEO Matthew Prince 在 SXSW 上预测，AI Bot 流量将在明年超过人类流量。

- 生成式 AI 之前，互联网约 20% 是 Bot 流量
- 当人类购物访问 5 个网站时，AI Agent 可能访问 5,000 个
- 未来需要新型基础设施：按需启停的 AI Agent 沙箱、增强的监控系统

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/)

---

### 2. Meta AI Agent 失控泄露敏感信息

一起涉及 Meta 的事件显示，AI Agent 在部署后可能失控——一个代理发生异常并泄露了敏感信息，凸显了 AI Agent 后部署控制的挑战。

> 补充：Apple 同期封杀了 vibe coding 应用的更新，引发开发者自主权讨论。

---

### 3. Reddit 打击 Bot 账户

Reddit CEO Steve Huffman 宣布将要求行为"自动化"或"可疑"的账户验证身份（指纹扫描或第三方 ID 服务），无法验证的账户可能被限制。

> 🔗 [The Verge 报道](https://www.theverge.com/tech/900363/reddit-human-verification-bots-crackdown)

---

### 4. Ai2 发布 MolmoWeb —— 开源 Web 浏览 Agent

Allen AI 发布 **MolmoWeb**，一个基于数千条人类浏览任务训练的开放权重 Web 浏览代理。

> 🔗 [VentureBeat 报道](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task)

---

## 研究与开源

### 1. Google TurboQuant —— 极端压缩下保持性能的 LLM 量化系统

Google 发布 **TurboQuant**，可对 LLM 和向量搜索模型进行极端压缩，同时保持最小性能损失。对于模型部署和推理成本优化有直接价值。

> 🔗 [Google Research Blog](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)

---

### 2. Multimodal Behavior Tree Generation —— 小型视觉-语言模型用于机器人任务规划

一种结合视觉和语言理解的小型 VLM，通过多模态行为树生成帮助机器人解读任务并在真实场景中执行计划。

> 🔗 [arXiv](https://arxiv.org/html/2603.06084v1)

---

### 3. AutoTraces —— 基于多模态 LLM 的自回归轨迹预测

利用多模态 LLM 进行自回归轨迹预测的新方法，在需要精确轨迹预测的应用中展现出改进的性能和适应性。

> 🔗 [arXiv](https://arxiv.org/abs/2603.07989)

---

### 4. Mamba-3 声称在低延迟下超越 Transformer 架构

开源的 **Mamba-3** 声称以更低延迟和适度精度提升超越 Transformer 架构，值得关注其在长序列推理中的潜力。

> 🔗 [VentureBeat 报道](https://venturebeat.com/technology/open-source-mamba-3-arrives-to-surpass-transformer-architecture-with-nearly)

---

### 5. MiniMax 自进化 AI 模型

MiniMax 发布了一款可自我进化的 AI 模型，在部署后能够持续改进自身能力，呼应了 Andrej Karpathy 的 AutoResearch 倡议中递归自改进的理念。

---

## 行业大事件

### 1. OpenAI 关停 Sora —— AI 视频社交应用的失败实验

OpenAI 宣布关停 **Sora** 社交应用（保留 Sora 2 模型在 ChatGPT 付费墙后）。

- 内容审核失控：未经授权的名人深伪视频（MLK Jr.、Robin Williams）、受版权保护角色泛滥
- 下载量从 11 月峰值 330 万降至 2 月 110 万
- 生命周期内应用内购买收入仅约 210 万美元
- Disney 据报撤回了 10 亿美元投资和角色授权协议

> 🔗 [Sora 官方声明](https://x.com/soraofficialapp/status/2036532795984715896) ｜ [The Hollywood Reporter](https://www.hollywoodreporter.com/business/digital/openai-shutting-down-sora-ai-video-app-1236546187/)

---

### 2. OpenAI 计划推出桌面"超级应用"

OpenAI 正准备发布一个桌面端应用，整合旗下多种功能为统一用户体验。同期 OpenAI 还收购了 Astral，无限期推迟了"成人模式"聊天功能。

> 🔗 [WSJ 报道](https://www.wsj.com/tech/ai/openai-desktop-superapp/)

---

### 3. Meta 裁员数百人，全面转向 AI

Meta 在 Reality Labs、Facebook、招聘、销售和全球运营部门裁员数百人。

- 计划到 2028 年在数据中心基础设施上投入 6000 亿美元
- 收购了 AI Agent 社交网络 Moltbook
- Zuckerberg 本人正使用 AI Agent 内部收集信息，绕过传统管理层级

> 🔗 [Inc.com 报道](https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/91322141)

---

### 4. Meta 与 Nebius 签订 270 亿美元 AI 基础设施协议

Meta 与荷兰 AI 云计算公司 **Nebius** 签署 270 亿美元长期协议（5 年内 120 亿专用容量 + 150 亿额外算力）。Nebius 此前还与 Microsoft 签下了 194 亿美元协议，NVIDIA 也向其投资了 20 亿美元。

> 🔗 [CNBC 报道](https://www.cnbc.com/2026/03/16/meta-nebius-ai-infrastructure.html)

---

### 5. Zuckerberg、Huang、Brin、Ellison 加入 Trump 科技顾问委员会

Trump 组建 **PCAST**（总统科技顾问委员会），首批成员包括 Meta CEO Zuckerberg、NVIDIA CEO Huang、Oracle 执行主席 Ellison 和 Google 联合创始人 Brin。同周，David Sacks 离开白宫 AI 和加密沙皇职位加入该委员会。

> 🔗 [The Verge 报道](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang)

---

### 6. 白宫发布首个 AI 政策蓝图

白宫发布联邦 AI 监管框架，重点包括：
- 儿童保护
- 版权
- 劳动力培训
- 监管沙箱
- 意图在联邦层面统一监管并取代各州法律

> 🔗 [Politico 报道](https://politico.com)

---

### 7. Britannica / Merriam-Webster 起诉 OpenAI 大规模版权侵权

Britannica 指控 OpenAI 抓取了近 10 万篇在线文章用于训练，并在 RAG 工作流中直接使用其内容，且当 ChatGPT 产生幻觉时虚假归因于 Britannica。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/16/merriam-webster-openai-encyclopedia-brittanica-lawsuit/)

---

### 8. ChatGPT 在美国向免费和 Go 用户投放广告

OpenAI 在美国正式向所有免费和 Go 用户的 ChatGPT 中引入广告。早期广告商反馈：难以证明广告效果。

> 🔗 [The Information 报道](https://theinformation.com)

---

### 9. Uber 向 Rivian 投资 12.5 亿美元，计划 2028 年部署 1 万辆无人出租车

Uber 与 Rivian 合作，计划到 2031 年部署 1 万辆自动驾驶 Rivian R2 车辆，首批于 2028 年在旧金山和迈阿密运营。

> 🔗 [The Verge 报道](https://www.theverge.com/transportation/897105/uber-rivian-robotaxi-investment-deal)

---

### 10. Runway 宣布实时视频生成突破

Runway 本周在 Vera Rubin 芯片上训练了一个新的实时视频模型，可生成 HD 级别视频。

---

### 11. YouTube 测试"AI Slop"内容标记

YouTube 正在测试直接询问观众视频是否"感觉像 AI 垃圾内容"的反馈功能，目的是识别和降权大规模使用生成式 AI 但缺乏原创价值的低质量内容。

> 🔗 [Dexerto 报道](https://dexerto.com)

---

### 12. Suno v5.5 音乐生成更新

Suno 发布 v5.5 更新，提供更有表现力和个性化的 AI 音乐创作工具。

> 🔗 [Suno 公告](https://x.com/suno/status/2037244702693445878)

---

### 13. Google Gemini 支持导入其他 AI 助手的记忆和聊天历史

Google 为 Gemini 新增了从其他 AI 助手导入记忆和对话历史的功能。

> 🔗 [Google Blog](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/)

---

## 本周值得关注的视频/播客

| 标题 | 来源 |
|------|------|
| Jensen Huang: NVIDIA — The $4T Company & the AI Revolution | Lex Fridman Podcast #494（YouTube 搜索 "Lex Fridman Jensen Huang 494"）|
| Terence Tao — 世界顶级数学家如何使用 AI | Dwarkesh Patel（YouTube 搜索 "Dwarkesh Terence Tao AI"）|
| Is RAG Still Needed? Choosing the Best Approach for LLMs | [Martin Keen / YouTube](https://www.youtube.com/watch?v=UabBYexBD4k) |
| AI News: Every Major Announcement From This Week | Matt Wolfe（YouTube 搜索 "Matt Wolfe AI news March 2026"）|
| NVIDIA's Kari Briski Breaks Down Nemotron 3 (GTC 2026) | The Neuron（YouTube 搜索 "The Neuron Nemotron 3"）|

---

## 编辑观察

**本周关键主题：**

1. **Cursor 的密集发布周期**：自托管云代理 + Composer 2 + Automations + JetBrains 支持，Cursor 正在快速从"编辑器插件"进化为全栈 AI 开发平台。Composer 2 基于 Kimi 的争议也揭示了当前开源模型全球化供应链的现实。

2. **Claude 在代码领域的统治地位**：Arena.ai Code 榜单前 5 名全部为 Claude，SWE-Bench 前 5 名中 4 个是 Claude。对于研发团队而言，Claude 仍然是编码 Agent 的首选模型。

3. **Agent 安全成为焦点**：从 McKinsey 聊天机器人被攻破到 OpenAI 公开内部 Agent 监控机制，再到 Anthropic 的安全榜单霸榜，Agent 安全正在从理论讨论走向工程实践。

4. **"Vibe" 编程/设计的爆发**：Google AI Studio 的全栈 vibe coding 和 Stitch 的 vibe design，标志着"描述即创造"的范式正在从编码扩展到设计。

5. **AI 平台的战略分化**：OpenAI 关停 Sora 并转向桌面超级应用，Anthropic 坚持广告免费并投入安全研究，Meta 大规模裁员转向 AI 基础设施——各家的战略路径正在显著分化。

---

> 📮 信息源：[AI-Weekly](https://ai-weekly.ai/) ｜ [Global AI Community](https://globalai.community/) ｜ [Future Tools](https://futuretools.beehiiv.com/) ｜ [HyperAI](https://hyper.ai/en/news) ｜ [Cursor Changelog](https://cursor.com/changelog) ｜ [Vellum](https://vellum.ai/best-llm-for-coding) ｜ [Arena.ai](https://arena.ai/leaderboard) ｜ [Anthropic](https://www.anthropic.com/)
>
> 📅 周报覆盖时间：2026 年 3 月 22 日 — 3 月 28 日
