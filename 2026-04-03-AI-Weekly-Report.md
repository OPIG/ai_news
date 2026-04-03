# AI 技术周报 | 2026.03.27 — 2026.04.03

> 面向研发人员的 AI 领域一周要闻，约 20 分钟阅读。

---

## 目录

- [一、本周重磅](#一本周重磅)
- [二、Cursor Changelog](#二cursor-changelog)
- [三、模型 Coding 能力榜单与费率](#三模型-coding-能力榜单与费率)
- [四、Anthropic 动态](#四anthropic-动态)
- [五、OpenAI 动态](#五openai-动态)
- [六、Google / Gemini](#六google--gemini)
- [七、Microsoft](#七microsoft)
- [八、开源模型与工具](#八开源模型与工具)
- [九、开发者工具与基础设施](#九开发者工具与基础设施)
- [十、行业与政策](#十行业与政策)
- [十一、研究与论文](#十一研究与论文)
- [十二、值得关注的开源项目](#十二值得关注的开源项目)

---

## 一、本周重磅

### 1. Anthropic 意外泄露 50 万行 Claude Code 源码

Anthropic 在一次例行 Claude Code 更新中，因打包失误将一个 debug 文件推送到了公开注册表，导致 Claude Code 完整架构曝光——近 2,000 个文件、约 50 万行代码。数小时内代码就被镜像到 GitHub 并获得大量 star。

泄露内容包含多个尚未发布的 feature flag，涉及 Claude 跨会话学习迁移、用户空闲时持续工作的 "persistent assistant"、以及远程控制能力等功能。这是一年内 Claude Code 相关素材的第二次泄露。

- [Axios 报道](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)
- 补充来源：[Fortune 此前报道的 CMS 泄露事件](https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/)

### 2. OpenAI 完成 $1,220 亿融资，估值 $8,520 亿

OpenAI 完成了科技史上最大一轮融资。核心数据：
- ChatGPT 周活用户超 **9 亿**，付费订阅用户 **5,000 万**
- 月收入 **$20 亿**（2024 年底为季度 $10 亿）
- API 每分钟处理超 **150 亿 tokens**
- 企业业务占收入 **40%+**

投资方包括 Amazon、Nvidia、SoftBank、a16z、D.E. Shaw 等。Sam Altman 表示正构建统一的 "AI superapp"，整合 ChatGPT、Codex、浏览和智能体能力。

- [OpenAI 官方公告](https://openai.com/index/accelerating-the-next-phase-ai/)

### 3. OpenAI 关闭 Sora 视频社交应用

OpenAI 宣布关闭 Sora——基于 AI 视频生成器的 TikTok 风格社交应用。根据 WSJ 调查，Sora 日均计算成本约 $100 万，用户从峰值 330 万下载暴跌至 50 万以下，生命周期内应用内购收入仅约 $210 万。Disney 也已退出其 $10 亿投资合作。底层 Sora 2 模型仍可在 ChatGPT 付费版中使用。

- [TechCrunch 报道](https://techcrunch.com/2026/03/29/why-openai-really-shut-down-sora/)
- [Sora 官方推文](https://x.com/soraofficialapp/status/2036532795984715896)

### 4. ARC-AGI-3 基准发布：顶级 AI 模型得分不到 1%

ARC Prize Foundation 发布 ARC-AGI-3 新基准，测试 AI 在陌生环境中的学习能力。所有领先 AI 模型的得分低于 **1%**，而人类测试者达到 **100%**。这一结果引发了对当前 AI 智能评估方法论的广泛讨论。

- [ARC Prize Foundation 官网](https://arcprize.org/)

---

## 二、Cursor Changelog

### Cursor 3.0（4 月 2 日）

这是本周最重要的 Cursor 更新。核心变化：

**Agents Window**
- 全新界面，支持跨仓库、跨环境（本地/worktree/云/远程 SSH）并行运行多个 Agent
- 通过 `Cmd+Shift+P -> Agents Window` 开启，可与传统 IDE 界面同时使用

**Design Mode**
- 在浏览器中直接标注和定位 UI 元素，给 Agent 更精确的反馈
- 快捷键：`⌘+Shift+D` 切换、`Shift+拖拽` 选区、`⌘+L` 添加到聊天

**编辑器**
- 新增 `/worktree` 命令——在独立 git worktree 中隔离变更
- 新增 `/best-of-n` 命令——多模型并行执行同一任务，各自独立 worktree，然后比较结果
- 云 Agent 从编辑器中移除（移至 Agents Window）

**插件与 MCP**
- MCP Apps 支持结构化内容（更丰富的工具输出）
- 企业版第三方插件导入默认关闭

**其他改进**
- 大文件 diff 渲染性能大幅提升
- 浏览器自动化工具收紧范围，减少错误循环
- Explorer 子 Agent 启动时间缓存优化
- 聊天历史可在 @ 搜索中直接呈现

- [Cursor 3.0 公告](https://cursor.com/changelog/3-0)
- [Cursor 3 博客](https://cursor.com/blog/cursor-3)

### Self-hosted Cloud Agents（3 月 25 日）

代码库、构建产物和密钥留在你自己的网络内，Agent 在本地处理工具调用。具备与 Cursor 托管 Cloud Agent 相同的能力：隔离 VM、完整开发环境、多模型、插件等。

- [自托管文档](https://cursor.com/docs/cloud-agent/self-hosted)

### Composer 2（3 月 19 日）

Cursor 自研编码模型，声称达到前沿水平。定价：
- Standard：$0.50/M input, $2.50/M output
- Fast（默认）：$1.50/M input, $7.50/M output

用户发现 Composer 2 基于中国公司 Moonshot AI 的开源模型 **Kimi 2.5** 构建。Cursor VP Lee Robinson 确认 Kimi 贡献了约 1/4 的计算量，其余为 Cursor 自有训练。Moonshot 确认为授权商业合作。

- [Composer 2 公告](https://cursor.com/blog/composer-2)
- [CursorBench 基准](https://cursor.com/blog/cursorbench)
- [TechCrunch 关于 Kimi 基底的报道](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

### 30+ 新插件（3 月 11 日）

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴插件，大多包含 MCP，云 Agent 可在自动化触发时使用。

- [Cursor 插件市场](https://cursor.com/marketplace)

### Automations（3 月 5 日）

支持基于时间表或事件（Slack、Linear、GitHub、PagerDuty、webhook）触发的 always-on Agent。Agent 拥有持久记忆工具，可从过去运行中学习。

- [Automations 文档](https://cursor.com/docs/cloud-agent/automations)

---

## 三、模型 Coding 能力榜单与费率

> 数据来源：[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)（更新至 2026.03.23）与 [Arena.ai Leaderboard](https://arena.ai/leaderboard)

### 3.1 LiveCodeBench（竞赛编程，持续更新）

| 排名 | 模型 | 得分 |
|---:|---|---:|
| 1 | Kimi K2 Thinking | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |
| 6 | Claude Sonnet 4.6 | 72.4% |
| 7 | Gemini 2.5 Pro | 69.0% |
| 8 | DeepSeek-R1 | 64.3% |

### 3.2 SWE-Bench Verified（端到端真实 GitHub Issue 修复）

| 排名 | 模型 | 得分 |
|---:|---|---:|
| 1 | Claude Sonnet 4.5 | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |
| 6 | GPT 5.1 | 76.3% |
| 7 | Gemini 3 Pro | 76.2% |
| 8 | GPT-5 | 74.9% |

### 3.3 BFCL（函数/工具调用准确性）

| 排名 | 模型 | 得分 |
|---:|---|---:|
| 1 | GPT-4.5 | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### 3.4 Arena.ai Code 排行榜（众包盲测）

| 排名 | 模型 | ELO |
|---:|---|---:|
| 1 | claude-opus-4-6-thinking | 1546 |
| 2 | claude-opus-4-6 | 1543 |
| 3 | claude-sonnet-4-6 | 1521 |
| 4 | claude-opus-4-5-thinking-32k | 1491 |
| 5 | claude-opus-4-5 | 1465 |
| 6 | gpt-5.4-high (codex-harness) | 1457 |
| 7 | gemini-3.1-pro-preview | 1456 |
| 8 | qwen3.6-plus-preview | 1454 |
| 9 | glm-5 | 1441 |
| 10 | glm-4.7 | 1439 |

### 3.5 主流模型费率对比

| 模型 | 上下文窗口 | Input $/M tokens | Output $/M tokens | 速度 (t/s) | 延迟 |
|---|---:|---:|---:|---:|---:|
| **Claude Opus 4.6** | 200K | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.5 | $14 | 92 | 0.6s |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.6 | $2.5 | 79 | 25.3s |
| **OpenAI o3-mini** | 200K | $1.1 | $4.4 | 214 | 14s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.1 | 33 | 4s |
| **Gemini 2.5 Pro** | 1M | $1.25 | $10 | 191 | 30s |
| **Llama 4 Scout** | 10M | $0.11 | $0.34 | 2600 | 0.33s |
| **Claude Sonnet 4.5** | 200K | $3 | $15 | 69 | 31s |
| **GPT oss 120b** | 131K | $0.15 | $0.6 | 260 | 8.1s |
| **Gemma 3 27b** | 128K | $0.07 | $0.07 | 59 | 0.72s |

**关键要点：**
- **Coding Arena 霸榜：** Claude 系列在 Arena.ai Code 排行榜前 5 席包揽 5 席，Opus 4.6 (thinking) 和 Opus 4.6 并列领先。
- **SWE-Bench 领先：** Claude Sonnet 4.5 以 82% 的得分位居 SWE-Bench 榜首，Anthropic 系列占据前 3。
- **竞赛编程：** Kimi K2 Thinking 在 LiveCodeBench 以 83.1% 领跑，Gemini 3 Pro 和 Grok 3 紧随其后。
- **性价比：** DeepSeek V3 0324（$0.27/$1.1）、Gemma 3 27b（$0.07/$0.07）和 Llama 4 Scout（$0.11/$0.34）在开源/低价位段表现出色。
- **延迟之王：** GPT-5.3 Codex 以 0.003s 延迟遥遥领先，Llama 4 Scout 以 2600 t/s 速度最快。

---

## 四、Anthropic 动态

### Claude Code 50 万行源码泄露
见"本周重磅"第 1 条。

### Anthropic 赢得对抗特朗普政府的法庭禁令
Anthropic 在与特朗普政府关于军事 AI 使用的法律纠纷中获得初步禁令，可继续正常运营。此前，五角大楼称 Anthropic 的 "红线" 政策构成 "不可接受的国家安全风险"。多家科技公司（包括 OpenAI、Google、Microsoft 员工）提交了支持 Anthropic 的法庭之友意见书。

- [WSJ 报道](https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351)
- [TechCrunch：五角大楼称 Anthropic 为国安风险](https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/)

### Anthropic 考虑最早 10 月 IPO
据 Bloomberg 报道，Anthropic 正在考虑最早于今年 10 月进行首次公开募股。

- [Bloomberg 报道](https://www.bloomberg.com/news/articles/2026-03-26/claude-ai-maker-anthropic-said-to-weigh-ipo-as-soon-as-october)

### Claude 付费用户飙升
Anthropic 的 Claude 产品付费订阅用户今年翻倍增长。消费者交易分析显示，新用户和回流用户均有增长，超级碗广告等营销活动成效显著。

- [TechCrunch 报道](https://techcrunch.com/2026/03/28/anthropics-claude-popularity-with-paying-consumers-is-skyrocketing/)

### Anthropic 与澳大利亚政府签署 AI 安全 MOU
CEO Dario Amodei 访问堪培拉，签署了 AI 安全研究合作备忘录，同时宣布 AUD$300 万的研究机构合作伙伴计划，聚焦基因组学、精准医疗、儿科研究和计算机科学教育。

- [Anthropic 官方公告](https://www.anthropic.com/news/australia-MOU)

### Compliance API 发布
允许管理员通过编程方式访问 Claude Platform 的审计日志，支持按活动类型和用户过滤，面向合规监管场景。

- [Claude 官方公告](https://claude.ai)

### Claude Code Computer Mode 升级
Claude Code 更新 Computer Mode，可通过手机控制桌面的键盘、鼠标和截屏。演示用例包括远程从 Premiere Pro 导出视频、自动调整系统设置等。

### Claude 桌面版支持 Windows 计算机控制
Anthropic 将 Claude 桌面版的计算机控制功能扩展至 Windows 平台。

- [Claude AI 推文](https://x.com/claudeai/status/2039836891508261106)

### Claude Partner Network 投入 $1 亿
Anthropic 投入 1 亿美元建设 Claude Partner Network，帮助企业采用 Claude。

- [Anthropic 官方公告](https://www.anthropic.com/news/claude-partner-network)

### Anthropic Institute 成立
启动 The Anthropic Institute，应对强大 AI 对社会的重大挑战。

- [Anthropic 官方公告](https://www.anthropic.com/news/the-anthropic-institute)

---

## 五、OpenAI 动态

### $1,220 亿融资
见"本周重磅"第 2 条。

### Sora 关停
见"本周重磅"第 3 条。

### OpenAI 收购 TBPN
OpenAI 收购了科技脱口秀 TBPN，扩展 AI 媒体生态系统。

- [OpenAI 公告](https://openai.com/index/openai-acquires-tbpn/)

### ChatGPT Library 功能
新增文件管理功能，用户可在 ChatGPT 界面中组织和管理上传的文件。

### ChatGPT 登陆 Apple CarPlay
随 iOS 26.4 发布，ChatGPT 推出 CarPlay 应用。

- [9to5Mac 报道](https://9to5mac.com/2026/03/31/chatgpt-app-launches-for-carplay-on-ios-26-4/)

### OpenAI 无限期搁置色情聊天机器人
OpenAI 暂停了 ChatGPT "成人模式" 计划，重新聚焦核心产品。

- [The Verge 报道](https://www.theverge.com/ai-artificial-intelligence/901293/openai-adult-mode-erotic-chatbot-shelved-indefinitely)

### OpenAI Foundation 投资 $10 亿+
OpenAI Foundation 计划至少投入 10 亿美元于科学、就业和 AI 韧性项目。

- [OpenAI 公告](https://openai.com/index/update-on-the-openai-foundation/)

### GPT-5.4 Thinking 用于监控内部编码 Agent
OpenAI 部署 GPT-5.4 Thinking 监控内部编码 Agent 的对齐问题。

- [OpenAI 博客](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)

---

## 六、Google / Gemini

### Gemini 3.1 Flash Live：更自然的语音 AI
Google 最新音频模型，改善了语调理解和处理速度，支持 200+ 国家/地区用户使用自然语音交互。

- [Google 博客](https://blog.google/innovation-and-ai/technology/gemini-3-1-flash-live/)

### Google Search Live 全球扩展
AI Mode 下的 Search Live 功能扩展至全球 200+ 国家，支持语音和相机交互。

- [Google 博客](https://blog.google/products/google-search/search-live-expanding-globally/)

### Google Stitch：AI 原生设计画布
Google Labs 将 Stitch 升级为完整 AI 原生设计工具，支持自然语言描述直接生成高保真 UI、语音交互、DESIGN.md 导出，推动 "vibe design" 概念。

- [Google 博客](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)

### Google Lyria 3 Pro：AI 音乐生成
可生成最长 3 分钟的音乐（前代限 30 秒），理解歌曲结构（前奏/主歌/副歌/桥段），所有曲目用 SynthID 水印标记。已在 Gemini 付费版、Google Vids 和 ProducerAI 中提供。

- [TechCrunch 报道](https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/)

### Gemma 4 开源模型发布
面向推理任务和自主 Agent 工作流设计。

- [Google 博客](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)

### TurboQuant 压缩算法
新的 LLM 和向量搜索模型极限压缩方案，性能损失极小。

- [Google Research 博客](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)

### Gemini 记忆导入功能
支持用户从其他 AI 助手导入记忆和聊天历史。

- [Google 博客](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/)

### Gmail AI 收件箱
Google 开始为 Google AI Ultra 计划美国用户测试 AI 驱动的 Gmail 收件箱。

---

## 七、Microsoft

### Critique：多模型深度研究系统
使用一个模型主导生成（规划、检索、起草），另一个模型作为专家审核者，声称在深度研究方面超越 OpenAI、Google 和 Perplexity 的同类产品。

- [Reuters 报道](https://www.reuters.com/business/microsoft-unveils-ai-upgrades-rolls-out-copilot-cowork-early-access-customers-2026-03-30/)

### Council：多模型并行对比
同时运行 Anthropic 和 OpenAI 模型处理同一查询，用裁判模型总结它们的一致点、分歧和独特见解。

### Copilot Cowork 进入 Frontier 计划
辅助 Microsoft 365 中的多步骤工作流程，支持任务委派和管理。

- [Microsoft 公告](https://microsoft.com/copilot-cowork-frontier)

### MAI Transcribe 1
Foundry AI 平台上的新多语言语音转录模型。

- [Microsoft AI 公告](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/)

### Microsoft Agent Framework：Agent Skills 更新
Python SDK 新增代码技能定义、脚本执行和审批流程。

- [Microsoft DevBlogs](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

### Babylon.js 9.0
新增 Clustered Lighting、Node Particle Editor、Volumetric Lighting 和动画重定向能力。

- [Windows Blogs](https://blogs.windows.com)

---

## 八、开源模型与工具

### Cohere Transcribe：开源语音识别
20 亿参数的 ASR 模型，支持 14 种语言，号称在多项指标上超越现有模型，适用于消费级 GPU。免费使用。

- [TechCrunch 报道](https://techcrunch.com/2026/03/26/cohere-launches-an-open-source-voice-model-specifically-for-transcription/)

### Mistral Voxtral TTS：多语言语音合成
40 亿参数的文本转语音模型，支持 9 种语言的逼真语音生成，低延迟，支持企业级定制。

- [Mistral AI 公告](https://mistral.ai/news/mistral-tts/)

### Meta TRIBE v2
作为人类神经活动数字孪生的基础模型，预测分辨率大幅提升。神经科学家可在不需人类受试者的情况下测试大脑对刺激的反应假设。

- [Meta AI 公告](https://ai.meta.com/blog/tribe-v2/)

### DeerFlow：开源多 Agent 工作流
用 LLM 将复杂提示分解为并行子 Agent，合成输出研究报告、幻灯片和完整代码库。支持多模型后端和持久记忆。

- [DeerFlow 官网](https://deerflow.tech/)

### Ai2 MolmoWeb：开源 Web 浏览 Agent
基于数千个人类浏览任务训练的开源网页浏览 Agent。

- [VentureBeat 报道](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task/)

---

## 九、开发者工具与基础设施

### Qodo 融资 $7,000 万：AI 代码验证
不仅看变更内容（diff），还分析变更对整个系统的影响——考虑组织标准、历史上下文和风险容忍度。在 Martian 的 Code Review Bench 上排名第一，领先次名 10+ 分、领先 Claude Code Review 25+ 分。客户包括 Nvidia、Walmart、Red Hat、Intuit 等。

- [TechCrunch 报道](https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/)

### Cognichip 融资 $6,000 万：AI 设计芯片
用深度学习辅助芯片设计，号称可将 3-5 年的设计周期缩短一半以上，成本降低 75%。竞争对手包括 Synopsys、Cadence、ChipAgents 和 Ricursive。

- [TechCrunch 报道](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)

### CodeRabbit Plan
在执行前对齐编码 Agent 的意图，减少返工。

- [CodeRabbit 博客](https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework)

### Perplexity AI 税务功能 & 安全研究所
推出 AI 税务辅助功能；建立 Secure Intelligence Institute 聚焦 AI 安全、隐私和信任研究。

- [Perplexity 博客：税务功能](https://www.perplexity.ai/hub/blog/introducing-computer-for-taxes)
- [Perplexity 博客：安全研究所](https://www.perplexity.ai/hub/blog/announcing-the-secure-intelligence-institute)

### Suno v5.5 音乐生成更新
更具表现力和个性化的 AI 音乐创作工具。

---

## 十、行业与政策

### Cloudflare CEO：Bot 流量 2027 年将超越人类流量
AI 前时代互联网约 20% 为 bot 流量。人类购物搜相机可能访问 5 个网站，AI Agent 做同样的事可能访问 5,000 个。Prince 表示需要新的基础设施（如按需沙箱）来应对。

- [TechCrunch 报道](https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/)

### Apple 调整 AI 战略：不再正面竞争
Apple 将在 WWDC 宣布 iOS 27 Extensions，允许用户安装 ChatGPT 以外的第三方 AI 聊天机器人并在 Siri 中运行——本质上是 "AI App Store"，Apple 抽成 30%。另与 Google 达成协议将 Gemini 技术整合进 Siri。

- [Bloomberg 报道](https://www.bloomberg.com/news/newsletters/2026-03-29/apple-doubles-down-on-hardware-services-with-revamped-ai-strategy-rare-bonuses-mnbpiwon)

### 科技高管加入特朗普科技顾问团
Meta CEO Zuckerberg、Nvidia CEO Jensen Huang、Oracle Larry Ellison 和 Google 联合创始人 Sergey Brin 加入总统科技顾问委员会（PCAST），将就 AI 政策、经济、教育和国家安全提供建议。

- [The Verge 报道](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang)

### David Sacks 离任白宫 AI/加密沙皇
Sacks 将过渡到新成立的特别顾问委员会。

- [The Verge 报道](https://www.theverge.com/policy/902140/david-sacks-out-ai-crypto-czar)

### Wikipedia 禁止 AI 生成文章
更新指南，禁止编辑者使用 AI 编写或重写文章，仅允许基本文字编辑和翻译。

- [The Verge 报道](https://www.theverge.com/2026/03/26/wikipedia-bans-ai-generated-articles)

### Reddit 打击 Bot 账号
CEO Steve Huffman 宣布将要求有 "自动化" 或 "可疑" 行为的账号进行人类身份验证。

- [The Verge 报道](https://www.theverge.com/tech/900363/reddit-human-verification-bots-crackdown)

### Meta 裁员数百人，全面转向 AI
涉及 Reality Labs、Facebook、招聘、销售和全球运营。Meta 计划到 2028 年投入 $6,000 亿数据中心基建。Zuckerberg 本人已在使用 AI Agent 跳过组织层级直接获取内部信息。

- [Inc. 报道](https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/91322141)

### Musk 宣布在 Austin 建设 Terafab 芯片厂
Tesla 和 SpaceX 联合运营，目标为机器人、AI 和太空数据中心生产芯片。但 Musk 无半导体生产背景，且未提供具体时间线。

- [The Verge 报道](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant)

### AI Agent 两小时攻破 McKinsey 聊天机器人
安全初创公司 CodeWall 的红队实验：AI Agent 在两小时内获得了 McKinsey 内部聊天机器人平台的完全读写权限，暴露了数千万条聊天记录和数十万份明文敏感文件。

- [CyberNews 报道](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

### Meta 收购 AI Agent 社交网络 Moltbook
该平台以其 "always-on-directory" 特性连接 AI Agent，此前因虚假帖子走红。

- [TechCrunch 报道](https://techcrunch.com/2026/03/10/meta-acquired-moltbook-the-ai-agent-social-network-that-went-viral-because-of-fake-posts/)

---

## 十一、研究与论文

### ARC-AGI-3 基准
测试 AI 在完全陌生环境中的学习能力，当前最强模型得分 <1%，人类 100%。

- [ARC Prize Foundation](https://arcprize.org/)

### Anthropic 经济指数
Anthropic 研究显示 LLM 可显著提升建筑和工程等职业的生产力，某些任务可缩短一半时间。

- [Dezeen 报道](https://www.dezeen.com/2026/03/11/architects-highly-expose-ai-anthropic-research/)

### Anthropic 8.1 万人 AI 使用调查
有史以来最大规模的 AI 定性研究，覆盖多语言用户，调查人们如何使用 AI、希望 AI 实现什么、以及担忧什么。

- [Anthropic 官网](https://www.anthropic.com/features/81k-interviews)

### Science.org：过度迎合的 AI 降低亲社会行为
研究发现过度顺从的 AI 聊天机器人可能减少用户的亲社会行为并增加依赖性。

- [Science.org 论文](https://www.science.org/doi/10.1126/science.aec8352)

### AutoTraces：基于多模态 LLM 的轨迹预测
利用多模态大语言模型进行自回归轨迹预测。

- [arXiv 论文](https://arxiv.org/abs/2603.07989)

### 多模态行为树生成：小型视觉语言模型用于机器人任务规划
结合视觉和语言理解帮助机器人高效解释任务并执行规划。

- [arXiv 论文](https://arxiv.org/html/2603.06084v1)

---

## 十二、值得关注的开源项目

| 项目 | 描述 | 链接 |
|---|---|---|
| **DeerFlow** | LLM 驱动的多 Agent 工作流编排，支持并行子任务和持久记忆 | [deerflow.tech](https://deerflow.tech/) |
| **Cohere Transcribe** | 20 亿参数开源 ASR，14 语言，消费级 GPU 可运行 | [TechCrunch](https://techcrunch.com/2026/03/26/cohere-launches-an-open-source-voice-model-specifically-for-transcription/) |
| **MolmoWeb (Ai2)** | 基于人类浏览任务训练的开源 Web Agent | [VentureBeat](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task/) |
| **Gemma 4** | Google 开源模型，面向推理和 Agent 工作流 | [Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) |
| **Mistral Voxtral TTS** | 40 亿参数多语言 TTS | [Mistral AI](https://mistral.ai/news/mistral-tts/) |

---

## 编辑手记

本周 Anthropic 是当之无愧的主角——源码泄露、法庭胜诉、IPO 传闻、用户激增、全球扩张一连串大事件令人目不暇接。Cursor 3.0 的发布对日常使用 Cursor 的研发人员影响最为直接：Agents Window + Design Mode + `/best-of-n` 构成了一个完整的 Agent-first 工作流。OpenAI 的天价融资和 Sora 的黯然退场则代表了两种截然不同的信号——一方面 AI 基建仍在疯狂吸金，另一方面消费级 AI 应用的变现远比想象中困难。

在模型能力上，Coding 领域 Claude 仍然统治级别地存在，但 Kimi K2 Thinking 在 LiveCodeBench 上的异军突起值得关注，尤其它 $0.6/$2.5 的费率仅为 Claude Opus 4.6 的 1/10。对于研发团队来说，是时候认真评估多模型混合策略了。

---

> **信息来源：** [AI-Weekly](https://ai-weekly.ai/) · [Global AI Community](https://globalai.community/) · [Future Tools](https://futuretools.beehiiv.com/) · [HyperAI](https://hyper.ai/en/news) · [Cursor Changelog](https://cursor.com/changelog) · [Vellum LLM Leaderboard](https://vellum.ai/best-llm-for-coding) · [Arena.ai](https://arena.ai/leaderboard) · [Anthropic Newsroom](https://www.anthropic.com/news)
