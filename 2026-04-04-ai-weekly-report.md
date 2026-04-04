# AI 技术周报 — 2026.03.29 ~ 2026.04.04

> 面向研发人员的 AI 领域一周要闻精选，约 20 分钟阅读。

---

## 目录

- [一、Cursor Changelog：Cursor 3.0 发布](#一cursor-changelogcursor-30-发布)
- [二、模型 Coding 能力榜单与费率](#二模型-coding-能力榜单与费率)
- [三、重大模型发布与更新](#三重大模型发布与更新)
- [四、AI 开发工具与基础设施](#四ai-开发工具与基础设施)
- [五、AI 安全与政策](#五ai-安全与政策)
- [六、行业动态与融资](#六行业动态与融资)
- [七、开源与研究](#七开源与研究)
- [八、实用工具与产品](#八实用工具与产品)

---

## 一、Cursor Changelog：Cursor 3.0 发布

**发布日期：2026-04-02**

Cursor 本周发布了里程碑式的 **3.0 版本**，引入全新的 Agents Window 架构和多项重大功能升级。

### Agents Window（全新界面）

全新的 Cursor 界面允许并行运行多个 Agent，跨仓库和环境运行——本地、worktree、云端和远程 SSH 均可。界面以 Agent 为核心重新设计，同时保留完整的开发环境深度。升级后可通过 `Cmd+Shift+P -> Agents Window` 体验，也可随时切回传统 IDE 或两者同时使用。

### Design Mode

在 Agents Window 中可使用 Design Mode 直接在浏览器中标注和定位 UI 元素，让 Agent 精确理解你指向的界面部分：
- `⌘ + Shift + D` 切换 Design Mode
- `Shift + 拖拽` 选区
- `⌘ + L` 将元素添加到聊天

### 编辑器更新

- 新增 `/worktree` 命令：创建独立 git worktree 以隔离修改
- 新增 `/best-of-n` 命令：跨多模型并行运行同一任务，各自在隔离 worktree 中执行后比较结果
- 从编辑器中移除了 Cloud Agents（迁移至 Agents Window）

### Plugins & MCP

- MCP Apps 现支持结构化内容（structured content），输出更丰富
- 企业版第三方插件导入在未设置时默认关闭

### 其他改进

- 大文件 diff 渲染性能大幅提升
- 新增 `Await` 工具：Agent 可等待后台 shell 命令和子 Agent 完成
- 浏览器自动化工具表面精简；新增截图坐标点击作为 DOM 交互的备选
- Explorer 子 Agent 启动缓存加速
- 过往聊天记录现在可在 @ 搜索结果中直接浮现
- 合并 Early Access 发布轨道到 Nightly

### Bug 修复（8 项）

修复了网络访问控制文本域换行、多根工作区 hooks 加载、markdown 链接解析、todo 卡片消失、Agent 队列提示未自动恢复、模型选择器样式、思考块展开/折叠以及 Shift+Enter 换行状态等问题。

### 此前重要更新回顾（本月）

| 日期 | 内容 |
|------|------|
| Mar 25 | [自托管 Cloud Agents](https://cursor.com/docs/cloud-agent/self-hosted)：代码和工具执行完全在自有网络内运行 |
| Mar 19 | [Composer 2](https://cursor.com/blog/composer-2) 上线，前沿级编码性能。Standard: $0.50/$2.50/M tokens; Fast: $1.50/$7.50/M tokens |
| Mar 11 | 新增 30+ 插件（Atlassian, Datadog, GitLab, Glean, Hugging Face 等） |
| Mar 5 | [Automations](https://cursor.com/docs/cloud-agent/automations) 上线：基于 Slack/Linear/GitHub/PagerDuty/Webhook 触发的自动化 Agent |

> 详细信息：https://cursor.com/changelog

---

## 二、模型 Coding 能力榜单与费率

### Arena.ai Code Leaderboard（截至 2026-04-04）

| 排名 | 模型 | ELO |
|:----:|------|:---:|
| 1 | **claude-opus-4-6-thinking** | 1546 |
| 2 | **claude-opus-4-6** | 1543 |
| 3 | **claude-sonnet-4-6** | 1521 |
| 4 | claude-opus-4-5-thinking-32k | 1491 |
| 5 | claude-opus-4-5 | 1465 |
| 6 | gpt-5.4-high (codex-harness) | 1457 |
| 7 | gemini-3.1-pro-preview | 1456 |
| 8 | qwen3.6-plus-preview | 1454 |
| 9 | glm-5 | 1441 |
| 10 | glm-4.7 | 1439 |

> Anthropic 模型包揽 Code 榜前 5 名；Qwen 3.6 和 GLM-5 等中国模型进入 Top 10。
>
> 完整榜单：https://arena.ai/leaderboard/code

### Arena.ai 综合 Text Leaderboard Top 10

| 排名 | 模型 | ELO |
|:----:|------|:---:|
| 1 | claude-opus-4-6-thinking | 1504 |
| 2 | claude-opus-4-6 | 1499 |
| 3 | gemini-3.1-pro-preview | 1494 |
| 4 | grok-4.20-beta1 | 1491 |
| 5 | gemini-3-pro | 1486 |
| 6 | gpt-5.4-high | 1484 |
| 7 | grok-4.20-beta-0309-reasoning | 1481 |
| 8 | gpt-5.2-chat-latest | 1478 |
| 9 | gemini-3-flash | 1474 |
| 10 | grok-4.20-multi-agent-beta | 1474 |

> 完整榜单：https://arena.ai/leaderboard/text

### Vellum.ai Coding 专项榜单

**Live CodeBench（代码生成）：**

| 排名 | 模型 | 得分 |
|:----:|------|:----:|
| 1 | Kimi K2 Thinking | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

**Agentic Coding（SWE-bench Verified）：**

| 排名 | 模型 | 得分 |
|:----:|------|:----:|
| 1 | Claude Sonnet 4.5 | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

> 详情：https://vellum.ai/best-llm-for-coding

### 主流 Coding 模型费率对比

| 模型 | 输入 ($/1M tokens) | 输出 ($/1M tokens) | 速度 (tokens/s) | 延迟 | 上下文窗口 |
|------|:---:|:---:|:---:|:---:|:---:|
| Claude Opus 4.6 | $5.00 | $25.00 | 67 | 1.6s | 200K (1M beta) |
| Claude Sonnet 4.6 | $3.00 | $15.00 | 55 | 0.73s | 200K |
| GPT-5.4-high | — | — | — | — | — |
| Gemini 3.1 Pro | — | — | — | — | — |
| DeepSeek V3 0324 | $0.27 | $1.10 | 33 | — | 128K |
| Cursor Composer 2 (Fast) | $1.50 | $7.50 | — | — | — |
| Cursor Composer 2 (Standard) | $0.50 | $2.50 | — | — | — |

> 费率对比：https://vellum.ai/llm-cost-comparison

---

## 三、重大模型发布与更新

### 1. Anthropic 泄露 Claude Mythos 模型细节

**日期：2026-03-29**

Anthropic 因内容管理系统（CMS）的配置错误，意外公开了尚未发布的 **Claude Mythos** 模型信息以及一场仅限 CEO 参加的闭门活动细节。据泄露的内部文档显示，Mythos 的高级版本 "Capybara" 在编程和推理任务上「显著」优于 Claude Opus 4.6，并在网络安全漏洞发现方面表现尤为突出。这将成为 Anthropic 产品线的第四个模型层级。该泄露导致网络安全概念股短期下挫。

> - https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/
> - https://siliconangle.com/2026/03/27/anthropic-launch-new-claude-mythos-model-advanced-reasoning-features/

### 2. Anthropic 500K 行源码泄露事件

**日期：2026-04-01**

Anthropic 的 Claude Code 更新中意外打包了一个调试文件，指向其云存储上完整的代码压缩包——近 2,000 个文件、约 500,000 行代码。数小时内即被镜像到 GitHub 并获得大量 star。泄露内容包含尚未发布的功能标志：跨会话记忆与学习转移、空闲时持续工作的「持久助手」、以及远程控制功能。Anthropic 称这是"人为打包错误，非安全漏洞"，未涉及客户数据。这是一年多来 Claude Code 相关资料的第二次泄露。

> https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai

### 3. Google 发布 Gemma 4 开放模型

**日期：2026-04-01**

Google 发布 Gemma 4 开放模型系列，专为推理任务和自主 Agent 工作流设计。

> https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

### 4. Google 发布 Gemini 3.1 Flash Live 语音模型

**日期：2026-03-27**

全新音频模型 Gemini 3.1 Flash Live 上线，增强语音交互的自然度和可靠性，支持 200+ 国家/地区所有 AI Mode 可用语言。开发者和企业可借此构建更流畅的语音 Agent。

> https://blog.google/innovation-and-ai/models-and-research/gemini-3-1-flash-live/

### 5. Cursor Composer 2 底层使用中国模型引发争议

**日期：2026-03-22**

Cursor 推出的 Composer 2 模型被用户发现底层基于 Moonshot AI 的 **Kimi 2.5** 开源模型构建。Cursor VP 承认约 1/4 计算来自 Kimi，其余为自有训练。联合创始人 Aman Sanger 承认"博客中未提及 Kimi 基座是我们的失误"。此事在中美 AI 竞争叙事下引起关注。

> https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/

### 6. ARC-AGI-3 基准发布

**日期：2026-03-26**

ARC Prize Foundation 发布 ARC-AGI-3，测试 AI 在陌生环境中的学习能力。所有领先 AI 模型得分低于 1%，而人类测试者达到 100% 通过率，引发关于 AI 智能评估方法论的讨论。

> https://arcprize.org/

### 7. Microsoft 发布多模型深度研究系统 Critique

**日期：2026-03-30**

微软发布 **Critique**，一个多模型协作的深度研究系统：一个模型负责规划、检索和起草，另一个模型担任专家审阅者。同步发布的 **Council** 系统可并行运行 Anthropic 和 OpenAI 模型，由裁判模型总结共识和分歧。两者均在 Microsoft Frontier 计划中可用。

> https://techcommunity.microsoft.com/

---

## 四、AI 开发工具与基础设施

### 1. Claude Code 27 个实用技巧

涵盖克隆网站、自动化任务、线程化聊天等实战技巧，来自 500+ 小时使用经验。

> https://www.youtube.com/watch?v=Jono_Catliff_27tips （YouTube: Jono Catliff）

### 2. Claude Code 新增计算机控制模式

**日期：2026-03-26**

Claude Code 更新 Computer Mode，支持通过手机远程控制键盘、鼠标和截屏。可实现：远程从 Premiere Pro 导出视频、自动调整系统设置、从移动设备管理应用。Anthropic 同步宣布 Windows 桌面版的计算机控制功能上线。

> YouTube: Jono Catliff

### 3. Claude Compliance API 发布

**日期：2026-03-30**

新发布的 Compliance API 允许管理员以编程方式访问组织的审计日志，支持按活动类型和用户筛选，对受监管行业的合规需求至关重要。

> https://docs.anthropic.com/

### 4. Claude Agent Teams 功能（Research Preview）

在 Claude Code 中现可启动多个并行 Agent 组成团队，自主协调工作——适合可拆分为独立只读任务的场景（如代码库审查）。支持通过 Shift+Up/Down 或 tmux 直接接管任一子 Agent。

> https://code.claude.com/docs/en/agent-teams

### 5. Cohere 开源 Transcribe 语音识别模型

**日期：2026-03-26**

Cohere 发布 **Transcribe**，20 亿参数的开源 ASR 模型，支持 14 种语言，声称在词错误率上优于多个现有模型，可在消费级 GPU 上运行。

> https://techcrunch.com/2026/03/26/cohere-launches-open-source-voice-model-specifically-for-transcription/

### 6. Mistral 发布 Voxtral TTS

**日期：2026-03-26**

Mistral AI 推出 **Voxtral TTS**，40 亿参数的文本转语音模型，支持 9 种语言的逼真语音生成，低延迟，企业级可定制。

> https://mistral.ai/

### 7. Qodo 获 $7000 万融资用于 AI 代码验证

**日期：2026-03-30**

Qodo 在 Martian 的 Code Review Bench 上排名第一（领先第二名 10+ 分）。其 AI Agent 不仅看代码变更本身，还分析变更对整个系统的影响，结合组织标准、历史上下文和风险容忍度。客户包括 Nvidia、Walmart、Red Hat 等。OpenAI 的 Peter Welinder 和 Meta 的 Clara Shih 参投。

> https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/

### 8. Microsoft Agent Framework 更新

Python SDK 新增代码技能定义、脚本执行和审批流程，让开发者更灵活地管理和执行 Agent Skills。

> https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/

---

## 五、AI 安全与政策

### 1. Anthropic vs 美国国防部持续博弈

- **国防部正式回应**（2026-03-18）：称 Anthropic 构成"不可接受的国家安全风险"，担心其可能在作战中"禁用技术或预防性地改变模型行为"。
- **Anthropic 获法院禁令**（2026-03-26）：法院裁定暂时阻止国防部执行其供应链风险认定，允许 Anthropic 继续正常运营。
- **科技界支持**：OpenAI、Google、Microsoft 员工均提交了支持 Anthropic 的法律简报。

> - https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/
> - https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration/

### 2. Wikipedia 禁止 AI 生成的文章

**日期：2026-03-26**

Wikipedia 更新指南，禁止编辑使用 AI 撰写或重写文章，仅允许 AI 用于基本文案编辑和翻译。原因是 AI 生成内容可能违反 Wikipedia 的核心政策。

> https://www.theverge.com/2026/03/26/wikipedia-bans-ai-generated-articles

### 3. David Sacks 卸任白宫 AI 与加密沙皇

David Sacks 转为特别顾问委员会角色。同时，特朗普组建新的科技顾问委员会 PCAST，首批成员包括 Zuckerberg、Jensen Huang、Larry Ellison、Sergey Brin。

> https://www.theverge.com/policy/902140/david-sacks-out-ai-crypto-czar

### 4. AI Agent 两小时攻破 McKinsey 聊天机器人

红队实验中，安全公司 CodeWall 的进攻性 AI Agent 在两小时内获得 McKinsey 内部聊天机器人的完整读写权限，暴露了数千万条聊天记录和数十万份明文敏感文件。虽然测试为授权行为并已修补，但凸显了 AI 系统间的安全风险。

> https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/

### 5. OpenAI 内部使用 GPT-5.4 Thinking 监控编码 Agent 对齐问题

OpenAI 部署 GPT-5.4 Thinking 实时监督内部编码 Agent，捕捉对齐问题。

> https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/

---

## 六、行业动态与融资

### 1. OpenAI 完成 $1220 亿融资，估值 $8520 亿

**日期：2026-04-03**

科技史上最大融资轮。ChatGPT 周活跃用户超 9 亿，付费订阅用户 5000 万，API 每分钟处理 150 亿+ tokens，企业收入占比超 40%，月营收 $20 亿。Sam Altman 表示公司正构建统一的"AI 超级应用"，整合 ChatGPT、Codex、浏览和 Agent 能力。

> https://openai.com/index/accelerating-the-next-phase-ai/

### 2. Anthropic 考虑最早 10 月 IPO

Bloomberg 报道 Anthropic 正在权衡 IPO，可能最早于今年 10 月进行。Claude 的付费消费者正在激增，今年销售额翻了一倍多。

> https://www.bloomberg.com/

### 3. OpenAI 关停 Sora

**日期：2026-03-25**

OpenAI 关闭基于 AI 视频生成器的 TikTok 风格社交应用 Sora。据 WSJ 调查，Sora 峰值用户约 330 万，后降至 110 万，每日消耗约 $100 万算力，终身应用内购收入仅 $210 万。Disney 也退出了 $10 亿投资合作。底层 Sora 2 模型仍可在 ChatGPT 付费墙内使用。

> https://techcrunch.com/2026/03/29/why-openai-really-shut-down-sora/

### 4. Apple 转向 AI 平台战略

Apple 放弃与 ChatGPT/Gemini 正面竞争，转而：
- WWDC 将宣布 iOS 27 Extensions：第三方 AI 聊天机器人可安装并在 Siri 内运行，类似"AI 应用商店"
- 与 Google 达成协议，将 Gemini 技术整合进 Siri

> https://www.bloomberg.com/

### 5. Cognichip 获 $6000 万融资：AI 设计芯片

用深度学习模型辅助工程师设计芯片，号称可将 3-5 年的设计周期缩短一半以上，成本降低 75%+。与 Synopsys、Cadence 等传统 EDA 巨头竞争。

> https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/

### 6. Cloudflare CEO：2027 年 Bot 流量将超过人类流量

AI Agent 执行任务时可能访问 5000 个网站（人类同场景约 5 个），流量增长速度超过 Covid 时期的流媒体峰值。未来需要为 AI Agent 构建沙箱基础设施。

> https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/

### 7. Meta 裁员数百人并全面转向 AI

裁减 Reality Labs、Facebook、招聘、销售等部门；计划到 2028 年投入 $6000 亿用于数据中心基础设施；收购 AI Agent 社交网络 Moltbook。Zuckerberg 本人也在使用 AI Agent 绕过传统组织层级获取内部信息。

> https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/

### 8. Musk 宣布在 Austin 建设 "Terafab" 芯片工厂

Tesla 和 SpaceX 联合运营，目标为机器人、AI 和太空数据中心提供芯片。Musk 声称最终将支持地面 200GW 和太空 1TW 的算力。但分析人士对时间表持怀疑态度。

> https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant

---

## 七、开源与研究

### 1. Anthropic 81,000 人 AI 使用调研

目前最大规模的多语言 AI 使用定性研究，收集了近 81,000 名 Claude.ai 用户如何使用 AI、他们的期望和担忧。

> https://www.anthropic.com/features/81k-interviews

### 2. Anthropic Claude Partner Network（$1 亿投资）

发布 Claude 合作伙伴网络计划，投资 $1 亿支持帮助企业采用 Claude 的合作伙伴组织，包含培训、技术认证和联合市场开发。

> https://www.anthropic.com/news/claude-partner-network

### 3. Meta TRIBE v2：人脑数字孪生

Meta 发布 TRIBE v2，作为人类神经活动的数字孪生模型，显著提升预测分辨率。可让神经科学家在无需人类受试者的情况下测试大脑对刺激响应的假设。

> https://ai.meta.com/

### 4. Google TurboQuant 压缩算法

新的量化压缩系统，可在最小性能损失的情况下大幅压缩 LLM 和向量搜索模型。

> https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/

### 5. Ai2 发布 MolmoWeb 开放权重 Web 浏览 Agent

MolmoWeb 基于数千个人类浏览任务训练，是开放权重的视觉 Web Agent。

> https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task/

### 6. Babylon.js 9.0 发布

重大更新：新增集群光照系统（Clustered Lighting）、节点粒子编辑器、体积光照效果和增强的动画重定向，对 Web 3D/XR 开发者具有重要价值。

> https://blogs.windows.com/

---

## 八、实用工具与产品

### 开发者工具

| 工具 | 说明 | 链接 |
|------|------|------|
| **DeerFlow** | 开源 SuperAgent，用 LLM 将复杂提示分解为并行子 Agent，支持沙箱代码执行和持久记忆 | https://deerflow.tech/ |
| **CodeRabbit Plan** | 新增 Plan 层：在代码执行前先对齐意图，减少返工 | https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework |
| **Lovable** | 平台扩展至文件分析和多模态内容生成 | https://lovable.dev/blog/go-beyond-building-full-stack-apps-with-lovable |

### AI 设计

| 工具 | 说明 | 链接 |
|------|------|------|
| **Google Stitch** | AI 原生设计画布，自然语言转高保真 UI，支持语音交互和 DESIGN.md 导出 | https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/ |

### 语音与音频

| 工具 | 说明 | 链接 |
|------|------|------|
| **Google Lyria 3 Pro** | 可生成最长 3 分钟的 AI 音乐，理解歌曲结构（前奏/副歌/桥段），支持 SynthID 水印 | https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/ |
| **Microsoft MAI Transcribe 1** | 多语言语音转录模型，上线 Foundry AI 平台 | https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/ |

### 搜索与浏览

| 工具 | 说明 | 链接 |
|------|------|------|
| **Google Search Live** | 扩展至全球 200+ 国家，支持语音+摄像头搜索交互 | https://blog.google/ |
| **Gemini 记忆导入** | 可从其他 AI 应用导入聊天记录和偏好记忆 | https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/ |
| **Perplexity AI Tax** | 新增 AI 税务功能 | https://www.perplexity.ai/hub/blog/introducing-computer-for-taxes |

---

## 本周值得关注的数字

| 指标 | 数值 |
|------|------|
| OpenAI 融资额 | $1220 亿（科技史最大单轮） |
| OpenAI 估值 | $8520 亿 |
| ChatGPT 周活跃用户 | 9 亿+ |
| ChatGPT 付费用户 | 5000 万 |
| OpenAI 月营收 | $20 亿 |
| Anthropic 泄露代码量 | ~500,000 行 / ~2,000 文件 |
| ARC-AGI-3 AI 最高得分 | < 1%（人类 100%） |
| Arena Code 榜首 ELO | 1546（Claude Opus 4.6 Thinking） |
| Sora 终身收入 | $210 万 |
| Sora 日算力成本 | ~$100 万 |

---

## 下周值得关注

- **HumanX 大会**（旧金山）：多位 AI 行业领袖将出席
- **Anthropic vs 国防部**听证会后续进展
- **Claude Mythos** 正式发布预期
- **Apple WWDC** 相关 AI 战略预告是否有更多细节

---

> **编辑说明**：本周报由 AI 辅助编辑整理，信息来源包括 AI-Weekly、Global AI Community、Future Tools、Cursor Changelog、Arena.ai、Vellum.ai、Anthropic 官网等。同一事件多来源报道已合并为单一条目。所有 URL 均指向原始来源。
>
> 生成日期：2026-04-04
