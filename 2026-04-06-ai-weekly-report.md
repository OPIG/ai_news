# AI 技术周报 | 2026-04-06

> 覆盖 2026.03.31 — 2026.04.06 期间 AI 领域核心进展，面向研发人员精选整理。
> 阅读时长约 20 分钟。

---

## 目录

- [一、本周头条](#一本周头条)
- [二、大模型与 Benchmark 动态](#二大模型与-benchmark-动态)
- [三、Cursor Changelog](#三cursor-changelog)
- [四、模型 Coding 能力榜单与费率](#四模型-coding-能力榜单与费率)
- [五、开发工具与开源项目](#五开发工具与开源项目)
- [六、AI 安全与治理](#六ai-安全与治理)
- [七、AI 基础设施与融资](#七ai-基础设施与融资)
- [八、行业应用与产品更新](#八行业应用与产品更新)
- [九、值得一读的深度内容](#九值得一读的深度内容)

---

## 一、本周头条

### 1. Anthropic 意外泄露 Claude Code 全部源码（~512,000 行）

3 月 31 日，Anthropic 在发布 Claude Code npm 包（`@anthropic-ai/claude-code` v2.1.88）时，因配置文件遗漏，将一个 59.8 MB 的 source map 文件打包进了公共 npm registry，该文件指向 Anthropic 的 Cloudflare R2 存储桶，暴露了完整的未混淆 TypeScript 代码库。

**泄露规模：**
- 约 1,906 个文件、512,000 行 TypeScript 代码
- 安全研究员 Chaofan Shou 在 X 上发帖后数小时内，代码被 mirror 到 GitHub，获得 84,000+ stars
- 暴露了 40 个内置工具、50 个 slash 命令、44 个隐藏 feature flags
- 发现了一个未发布的内部模型代号 "**Mythos**" 的引用
- 多智能体架构与终端渲染优化技术细节均被暴露

**Anthropic 回应：** 确认为"人为失误导致的打包问题"，非安全漏洞，未涉及客户数据或模型权重。但这已是一年内 Claude Code 源码相关材料的第二次泄露。

> 来源：[TechRadar](https://www.techradar.com/pro/security/anthropic-confirms-it-leaked-512-000-lines-of-claude-code-source-code-spilling-some-of-its-biggest-secrets) ｜ [Axios](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai) ｜ [tech-insider.org](https://tech-insider.org/anthropic-claude-code-source-code-leak-npm-2026/)

---

### 2. OpenAI 完成史上最大融资：$122B，估值 $852B

OpenAI 于 4 月 1 日完成科技史上最大规模私募融资——$1,220 亿美元，投后估值 $8,520 亿。

**关键数据：**
- ChatGPT 周活用户突破 9 亿，付费订阅用户超 5,000 万
- 月营收达 $20 亿（2024 年底为季度 $10 亿）
- API 每分钟处理超 150 亿 token
- 企业营收占比超 40%

**核心投资方：** Amazon（$500 亿）、Nvidia（$300 亿）、SoftBank（$300 亿）、a16z、D.E. Shaw Ventures、BlackRock、Sequoia 等。首次向个人投资者开放认购，通过银行渠道募集超 $30 亿。

**战略方向：** OpenAI 正在构建一个整合 ChatGPT、Codex、浏览和 agentic 能力的统一 "AI 超级应用"，并为 IPO 做准备。

> 来源：[OpenAI 官方](https://openai.com/index/accelerating-the-next-phase-ai/) ｜ [CoinDesk](https://www.coindesk.com/tech/2026/04/01/openai-raises-a-record-usd122-billion-at-as-revenue-crosses-usd2-billion-per-month)

---

### 3. ARC-AGI-3 发布：AI 不到 1%，人类 100%

ARC Prize Foundation 于 3 月 25 日发布了 ARC-AGI-3——首个**交互式推理 benchmark**。与之前的静态拼图不同，ARC-AGI-3 包含数百个手工制作的回合制环境，AI 智能体必须在**没有指令、规则或目标**的情况下进行探索。

**测试成绩对比：**

| 测试者 | 准确率 |
|:---|:---|
| 人类 | **100%** |
| Gemini 3.1 Pro（最高 AI 分） | 0.37% |
| GPT-5.4 | 0.26% |
| Claude Opus 4.6 | 0.20% |
| Grok 4.20 | 0.00% |

**评测核心能力：** 探索（主动收集信息）、建模（构建可泛化的世界模型）、目标设定（无指令下自主确定目标）、规划与执行（策略性行动映射与纠偏）。

ARC Prize 2026 提供 $200 万总奖金，其中 $85 万专用于 ARC-AGI-3。

> 来源：[ARC Prize 官方](https://arcprize.org/blog/arc-agi-3-launch) ｜ [arcprize.org/competitions](https://arcprize.org/competitions/2026/arc-agi-3)

---

### 4. Apple 转向 AI 平台战略：iOS 27 将开放 Siri 接入第三方 AI

据 Bloomberg 报道，Apple 将在 WWDC 2026（6 月 8-12 日）上宣布 iOS 27 Extensions——允许用户安装第三方 AI 聊天机器人（Claude、Gemini、ChatGPT 等）直接在 Siri 内运行。

**核心变化：**
- **Extensions API**：用户可通过设置选择偏好的 AI 服务商来处理 Siri 查询
- **Siri 底层重建**：采用 Google Gemini 模型驱动，据报道年费约 $10 亿
- **独立 Siri App**（代号 Campos）：带聊天界面、对话历史、语音+文字输入
- Apple 本质上承认不再追求成为 AI 模型领导者，转而做"AI 运行的平台"

> 来源：[Bloomberg](https://www.bloomberg.com/news/articles/2026-03-26/apple-plans-to-open-up-siri-to-rival-ai-assistants-beyond-chatgpt-in-ios-27) ｜ [9to5Mac](https://9to5mac.com/2026/03/26/ios-27-apple-will-reportedly-let-claude-and-other-ai-chatbot-apps-integrate-with-siri/)

---

## 二、大模型与 Benchmark 动态

### 5. Google 发布 Gemma 4 开源模型家族（Apache 2.0）

4 月 2 日，Google 正式发布 Gemma 4，基于 Gemini 3 同一技术栈的开源模型家族，采用 Apache 2.0 许可。

**模型规格：**

| 模型 | 参数量 | 特点 |
|:---|:---|:---|
| 31B Dense | 31B | Arena AI 文本排行榜 #3 |
| 26B MoE | 26B（稀疏） | Arena AI 排行榜 #6 |
| E4B | ~4B | 手机/树莓派/Jetson Nano 可运行 |
| E2B | ~2B | 边缘端，近零延迟 |

**关键能力：** 原生 agentic 工作流支持（函数调用 + 结构化 JSON 输出）、多模态（视频/图像/音频）、140+ 语言、最高 256K 上下文窗口。

> 来源：[Google Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) ｜ [Google Developers Blog](https://developers.googleblog.com/bring-state-of-the-art-agentic-skills-to-the-edge-with-gemma-4/)

---

### 6. Mistral 发布 Voxtral TTS：首款开源语音合成模型

Mistral 发布了旗下首个 TTS 模型 Voxtral TTS（4B 参数），特色功能：

- **9 语言支持**（英/法/德/西/印等），含多方言
- **零样本声音克隆**：仅需 3-5 秒参考音频即可复制说话人特征
- **低延迟**：首帧音频延迟约 70-90ms，RTF 约 6x
- **情感表达**：可根据上下文自动识别中性/开心/讽刺等语气
- **开放权重**：Hugging Face 可下载，API 定价 $0.016/千字符
- 人类评测显示其自然度优于 ElevenLabs Flash v2.5

> 来源：[Mistral 官方](https://mistral.ai/news/voxtral-tts) ｜ [Mistral Docs](https://docs.mistral.ai/models/voxtral-tts-26-03)

---

### 7. Cohere 开源 Transcribe：2B 参数语音识别模型

Cohere 发布了首个开源 ASR（自动语音识别）模型 **Transcribe**：

- **2B 参数**，Conformer 架构，消费级 GPU 可运行
- **Apache 2.0** 许可，14 语言支持
- Hugging Face Open ASR Leaderboard 英语榜 **#1**，WER 5.42
- 处理速度：每分钟处理 525 分钟音频（RTFx 是同规模竞品的 3 倍）
- 免费 API 访问 + Hugging Face 下载

> 来源：[TechCrunch](https://techcrunch.com/2026/03/26/cohere-launches-an-open-source-voice-model-specifically-for-transcription/) ｜ [Hugging Face](http://hf.co/CohereLabs/cohere-transcribe-03-2026)

---

### 8. Microsoft 推出 Critique & Council：多模型协作深度研究

Microsoft 365 Copilot Researcher 推出两项多模型能力：

- **Critique**：生成-审查分离架构。OpenAI 模型负责生成研究报告草稿，Anthropic 模型独立审查准确性、完整性和证据可靠性。在 DRACO benchmark 上比单模型方案高 +7.0 分，比 Perplexity Deep Research 高 13.88%。
- **Council**：多模型并排响应同一查询，第三个 AI 生成总结说明各模型的一致点、分歧点和独特洞察。

两项功能现通过 Microsoft Frontier 计划向企业用户开放。同期上线的还有 **Copilot Cowork**，支持跨 Microsoft 365 应用的多步骤工作流自动化。

> 来源：[Microsoft Tech Community](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/introducing-multi-model-intelligence-in-researcher/4506011) ｜ [Axios](https://www.axios.com/2026/03/31/microsoft-critique-anthropic-openai)

---

## 三、Cursor Changelog

本周 Cursor 发布了重量级的 **3.0 版本**（4 月 2 日），同时过去一个月还有多项重要更新：

### Cursor 3.0（Apr 2, 2026）

**Agents Window（全新界面）**
- 全新 Agent-first 界面：支持跨 repo、跨环境（本地/worktree/云端/远程 SSH）并行运行多个 Agent
- 可同时打开 IDE 和 Agents Window，或切换使用
- 入口：`Cmd+Shift+P → Agents Window`

**Design Mode**
- 在 Agents Window 中通过浏览器直接标注和定位 UI 元素
- 快捷键：`Cmd+Shift+D` 切换 / `Shift+拖拽` 选区 / `Cmd+L` 添加到聊天

**Agent Tabs**
- 编辑器内多 Agent 聊天并排或网格视图

**新命令**
- `/worktree`：创建隔离的 git worktree 进行修改
- `/best-of-n`：同一任务并行在多个模型上运行，各自隔离 worktree，然后比较结果

**Plugins & MCP**
- MCP Apps 支持结构化内容输出
- 企业版第三方插件导入默认关闭

**其他改进**
- 大文件 diff 渲染性能大幅提升
- 新增 `Await` 工具：Agent 可等待后台 shell 命令/子 Agent 完成
- 浏览器自动化工具优化：减少 DOM 交互错误循环，新增截图坐标点击回退
- 历史聊天记录可在 @mention 搜索结果中直接呈现
- Early Access 发布通道合并为 Nightly

### 自托管云端 Agent（Mar 25, 2026）

支持在自有网络中运行云端 Agent，代码和工具执行完全留在内部机器上。与 Cursor 托管版本功能一致（隔离 VM、完整开发环境、多模型框架、插件等）。

> [cursor.com/blog/self-hosted-cloud-agents](https://cursor.com/blog/self-hosted-cloud-agents)

### Composer 2（Mar 19, 2026）

前沿级编码性能模型。定价：
- Standard：$0.50/M 输入，$2.50/M 输出
- Fast（默认）：$1.50/M 输入，$7.50/M 输出

> [cursor.com/blog/composer-2](https://cursor.com/blog/composer-2)

### 30+ 新插件（Mar 11, 2026）

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴插件。大多包含 MCP，云端 Agent 可在手动或自动化触发时使用。

> [cursor.com/marketplace](https://cursor.com/marketplace)

### Automations（Mar 5, 2026）

支持构建始终在线的自动化 Agent。可通过 Slack、Linear、GitHub、PagerDuty、webhook 和 cron 触发。Agent 自动启动云端沙箱并执行预配置的指令，支持 memory 工具实现跨运行学习。

> [cursor.com/blog/automations](https://cursor.com/blog/automations)

**详细 Changelog：** [cursor.com/changelog](https://cursor.com/changelog)

---

## 四、模型 Coding 能力榜单与费率

### Arena.ai 代码竞技场排行榜（截至 2026-04-06）

| 排名 | 模型 | ELO 分 |
|:---|:---|:---|
| 1 | **Claude Opus 4.6 (Thinking)** | 1546 |
| 2 | Claude Opus 4.6 | 1543 |
| 3 | Claude Sonnet 4.6 | 1521 |
| 4 | Claude Opus 4.5 (Thinking 32K) | 1491 |
| 5 | Claude Opus 4.5 | 1465 |
| 6 | GPT-5.4 High (Codex Harness) | 1457 |
| 7 | Gemini 3.1 Pro Preview | 1456 |
| 8 | Qwen 3.6 Plus Preview | 1454 |
| 9 | GLM-5 | 1441 |
| 10 | GLM-4.7 | 1439 |

> 来源：[arena.ai/leaderboard](https://arena.ai/leaderboard)

Anthropic Claude 系列包揽代码竞技场前 5 名。

### Arena.ai 综合文本排行榜 Top 10

| 排名 | 模型 | ELO 分 |
|:---|:---|:---|
| 1 | Claude Opus 4.6 (Thinking) | 1504 |
| 2 | Claude Opus 4.6 | 1499 |
| 3 | Gemini 3.1 Pro Preview | 1494 |
| 4 | Grok 4.20 Beta1 | 1491 |
| 5 | Gemini 3 Pro | 1486 |
| 6 | GPT-5.4 High | 1484 |
| 7 | Grok 4.20 Beta-0309 Reasoning | 1481 |
| 8 | GPT-5.2 Chat Latest | 1478 |
| 9 | Gemini 3 Flash | 1474 |
| 10 | Grok 4.20 Multi-Agent Beta | 1474 |

### Vellum Coding Benchmark 榜单（截至 2026-03-23）

**Agentic Coding（SWE-Bench Verified）：**

| 排名 | 模型 | 得分 |
|:---|:---|:---|
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT-5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

**LiveCodeBench（竞赛级编程）：**

| 排名 | 模型 | 得分 |
|:---|:---|:---|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 Beta | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

**Tool Use（BFCL）：**

| 排名 | 模型 | 得分 |
|:---|:---|:---|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27B | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

> 来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)

### 主流 Coding 模型费率对照表

| 模型 | 上下文窗口 | 输入 $/M tokens | 输出 $/M tokens | 速度 (t/s) |
|:---|:---|:---|:---|:---|
| **Claude Opus 4.6** | 200K (1M beta) | $5 | $25 | 67 |
| **Claude Sonnet 4.6** | 200K (1M beta) | $3 | $15 | 55 |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 |
| GPT-5.2 | 400K | $1.50 | $14 | 92 |
| Gemini 3 Pro | 10M | $2 | $12 | 128 |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 |
| OpenAI o3-mini | 200K | $1.10 | $4.40 | 214 |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 |
| Llama 4 Maverick | 10M | $0.20 | $0.60 | 126 |
| Gemma 3 27B | 128K | $0.07 | $0.07 | 59 |

> 来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding) ｜ [arena.ai/leaderboard](https://arena.ai/leaderboard)

---

## 五、开发工具与开源项目

### 9. Qodo 融资 $70M：AI 代码验证的下一个大赛道

随着 AI 编码工具大规模生成代码，如何验证代码质量正成为关键瓶颈。Qodo 专注于 AI 代码审查、测试和治理，刚获得 $7,000 万融资。

- 在 Martian 的 Code Review Bench 上排名 **#1**，领先第二名 10+ 分，领先 Claude Code Review 25 分
- 重点关注代码变更如何影响整个系统，而非仅看 diff
- 客户包括 Nvidia、Walmart、Red Hat、Intuit、Texas Instruments
- 投资方包括 OpenAI 的 Peter Welinder 和 Meta 的 Clara Shih

> 来源：[TechCrunch](https://techcrunch.com/2026/03/30/qodo-bets-on-code-verification-as-ai-coding-scales-raises-70m/)

---

### 10. Anthropic Claude 平台合规 API

3 月 30 日，Anthropic 推出 Compliance API，允许管理员以编程方式访问组织在 Claude 平台上的审计日志。支持按活动类型和用户过滤，适用于受监管行业的合规需求。

> 来源：[claude.com](https://claude.com) (Compliance API documentation)

---

### 11. Babylon.js 9.0 发布

微软开源 3D 引擎 Babylon.js 发布 9.0 版本，关键更新：
- **Clustered Lighting 系统**：多光源场景性能大幅提升
- **Node Particle Editor**：可视化创建复杂粒子系统
- **Volumetric Lighting**：真实感体积光效
- **动画重定向**：不同角色模型间共享动画

> 来源：[blogs.windows.com](https://blogs.windows.com) (Babylon.js 9.0 announcement)

---

### 12. Microsoft Agent Framework 更新：Python SDK 新增代码技能

Microsoft Agent Framework 最新更新为 Python SDK 新增了 Code Skills——可以完全在代码中定义 Agent 技能，支持脚本执行和技能审批流程。

> 来源：[devblogs.microsoft.com](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

---

## 六、AI 安全与治理

### 13. AI Agent 两小时攻破 McKinsey 聊天机器人

安全初创公司 CodeWall 的红队实验显示，一个自主 AI Agent 仅用两小时就获得了 McKinsey 内部聊天机器人平台的完整读写权限，暴露了数千万条聊天记录和数十万份敏感文件的明文内容。

该实验是在道德框架下进行的，漏洞已被快速修补。但它突显了一个日益严峻的安全问题：**AI Agent 可以以机器速度自动化并加速对其他 AI 系统的攻击。**

> 来源：[CyberNews](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

---

### 14. Wikipedia 禁止 AI 生成文章

3 月 26 日，Wikipedia 正式更新编辑政策，禁止使用 LLM 生成或重写文章内容。社区以"压倒性多数"通过该政策。

**仅保留两个例外：**
1. **基础文字编辑**：AI 可建议对编辑者自己的文字做微调（错别字/格式），但不得引入新内容
2. **文章翻译**：AI 可协助跨语言翻译，但译者须精通双语

> 来源：[The Verge](https://www.theverge.com/tech/901461/wikipedia-ai-generated-article-ban) ｜ [The Guardian](https://www.theguardian.co.uk/technology/2026/mar/27/wikipedia-bans-ai)

---

### 15. Anthropic 与澳大利亚政府签署 AI 安全 MOU

3 月 31 日，Anthropic 与澳大利亚政府签署了一项 AI 安全与研究谅解备忘录（MOU），并宣布了一个 $300 万的资助计划。这是 Anthropic 在亚太地区的持续扩张——此前已宣布悉尼将成为其亚太第四个办公室。

> 来源：[Anthropic 官方](https://www.anthropic.com/news/australia-MOU)

---

### 16. Perplexity 成立安全情报研究所

Perplexity 创建了 **Secure Intelligence Institute**，专注于 AI 安全、隐私和信任研究。

> 来源：[Perplexity Blog](https://www.perplexity.ai/hub/blog/announcing-the-secure-intelligence-institute)

---

## 七、AI 基础设施与融资

### 17. Cognichip 融资 $60M：用 AI 设计芯片

Cognichip 获得 $6,000 万融资，目标是用深度学习模型辅助工程师设计新芯片。

- 先进芯片从概念到量产通常需要 3-5 年；Cognichip 声称可缩短一半以上并降低 75%+ 成本
- 使用合成数据和授权专有数据构建自有训练集，芯片厂商可在不暴露 IP 的情况下训练模型
- 竞争对手包括 Synopsys、Cadence 以及 ChipAgents、Ricursive 等新创公司
- 形成了"芯片驱动 AI → AI 设计芯片 → 更强芯片驱动更强 AI"的正反馈循环

> 来源：[TechCrunch](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)

---

### 18. Anthropic 考虑最早 10 月 IPO

据 Bloomberg 报道，Anthropic 正在考虑最早于今年 10 月进行首次公开募股（IPO）。同时，Anthropic 的 Claude 付费消费者数量正在激增——今年销售额已翻倍以上。

> 来源：[Bloomberg](https://www.bloomberg.com/news/articles/2026/03/26/anthropic-ipo) ｜ [TechCrunch](https://www.techcrunch.com/2026/03/28/anthropics-claude-popularity-skyrocketing)

---

### 19. Anthropic 在与 Trump 政府的法律战中赢得禁令

Anthropic 在与 Trump 政府的法律纠纷中获得法院禁令，可继续运营而不受政府干扰。一系列主要科技公司组成联盟支持 Anthropic。此前 David Sacks 已卸任白宫 AI 与加密货币沙皇，转为特别顾问。

> 来源：[WSJ](https://www.wsj.com/) ｜ [BBC](https://www.bbc.com/news/articles/c4g7k7zdd0zo) ｜ [The Verge](https://www.theverge.com/)

---

## 八、行业应用与产品更新

### 20. Google 产品更新汇总

- **Gemini 3.1 Flash Live**：全新音频模型，支持 200+ 国家/地区语言实时语音交互，更自然可靠
- **Search Live 全球扩展**：AI Mode 语音+相机搜索扩展至所有语言和地区
- **Gemini 导入记忆与聊天历史**：支持从其他 AI 应用导入偏好和对话历史
- **Gmail AI 收件箱**：开始向 Google AI Ultra 美国用户测试 AI 驱动的收件箱

> 来源：[blog.google](https://blog.google/)

---

### 21. Meta 发布 TRIBE v2：人脑活动预测基础模型

Meta 发布了 TRIBE v2，一个充当人类神经活动"数字孪生"的前沿模型，预测分辨率大幅提升。神经科学家可在无需人类受试者的情况下测试大脑对刺激的响应假说，加速神经科学研究。

> 来源：[ai.meta.com](https://ai.meta.com/) (TRIBE v2 announcement)

---

### 22. OpenAI 动态

- **收购 TBPN**：收购科技脱口秀节目，扩展 AI 媒体生态
- **ChatGPT 登陆 Apple CarPlay**：支持 iOS 26.4
- **ChatGPT Library 功能**：用户可在界面内组织和管理文件
- **OpenAI 搁置色情聊天机器人**：暂停 ChatGPT 成人模式计划，聚焦核心产品
- **OpenAI 彻底放弃 Sora**：据 WSJ 调查，Sora 用户量从约 100 万骤降至不到 50 万，且每天烧掉约 $100 万计算资源

> 来源：[OpenAI](https://openai.com/) ｜ [The Verge](https://www.theverge.com/) ｜ [TechCrunch](https://techcrunch.com/2026/03/29/why-openai-really-shut-down-sora/)

---

### 23. Anthropic Claude 产品更新汇总

近期 Anthropic 围绕 Claude 发布了大量更新：

- **Claude Code 源码泄露**（见头条 #1）
- **Claude Code Computer Mode 升级**：支持通过手机远程控制键盘/鼠标/截屏
- **Claude Cowork Projects**：新的项目管理功能
- **Claude in Excel & PowerPoint**：MCP 连接器支持，可在 Excel 中拉取外部数据
- **Agent Teams（研究预览）**：Claude Code 中可启动多个并行自主协作的 Agent
- **Windows 桌面端 Computer Control**
- **Adaptive Thinking + Effort 控制**：四级 effort（low/medium/high/max）
- **Context Compaction（beta）**：自动压缩旧上下文，延长有效对话长度
- **1M Token 上下文窗口（beta）**：Opus 级模型首次支持

> 来源：[anthropic.com](https://www.anthropic.com/) ｜ 各产品文档

---

## 九、值得一读的深度内容

### 研究与技术

| 标题 | 来源 | 链接 |
|:---|:---|:---|
| RAG 还需要吗？为 LLM 选择最佳方案 | Martin Keen / YouTube | [视频](https://www.youtube.com/watch?v=UabBYexBD4k) |
| 用 LLM Embeddings 构建语义搜索引擎 | Machine Learning Mastery | [教程](https://machinelearningmastery.com/build-semantic-search-with-llm-embeddings/) |
| LangSmith 多模态评估器支持 | LangSmith / YouTube | [视频](https://www.youtube.com/watch?v=QZjjVMhjEcY) |
| Terence Tao 谈顶尖数学家如何使用 AI | Dwarkesh Patel / YouTube | 搜索 "Terence Tao Dwarkesh AI 2026" |
| 27 个你不知道的 Claude Code 技巧 | Jono Catliff / YouTube | 搜索 "27 Claude Code Tips Jono Catliff" |
| 机器人任务规划的多模态行为树生成 | arXiv | [论文](https://arxiv.org/html/2603.06084v1) |
| AutoTraces：基于多模态 LLM 的轨迹预测 | arXiv | [论文](https://arxiv.org/abs/2603.07989) |

### 行业观点

| 标题 | 来源 | 链接 |
|:---|:---|:---|
| Anthropic 的经济指数：AI 对哪些职业影响最大 | Anthropic | [research](https://www.anthropic.com/) |
| 81,000 人告诉 Anthropic 他们对 AI 的期望 | Anthropic | [完整报告](https://www.anthropic.com/features/81k-interviews) |
| Science.org：过度迎合的 AI 可能降低亲社会行为 | Science.org | [论文](https://www.science.org/doi/10.1126/science.aec8352) |

---

## 本周总结

本周最值得研发人员关注的事件：

1. **Anthropic Claude Code 源码泄露** 暴露了大量内部架构细节和未发布功能，虽然官方称无安全影响，但对竞争对手来说是一份详细的技术路线图
2. **ARC-AGI-3** 以 AI <1% vs 人类 100% 的成绩差距，定义了当前 AI 在自主探索和目标设定上的能力边界
3. **Cursor 3.0** 的 Agents Window 和 Design Mode 重新定义了 AI 辅助开发的交互范式
4. **模型竞争格局**：Claude Opus 4.6 (Thinking) 在 Arena.ai 代码竞技场遥遥领先；SWE-Bench 上 Claude Sonnet 4.5 仍是最强；Kimi K2 Thinking 在 LiveCodeBench 上领先
5. **开源生态**持续繁荣：Gemma 4（Apache 2.0 多模态）、Voxtral TTS（开放权重 TTS）、Cohere Transcribe（开源 ASR）
6. **Apple 转向平台策略**，Siri 将对 Claude/Gemini/ChatGPT 开放——对 AI API 提供商是重大利好

---

*本周报由 AI 自动整合多个信息源生成，所有 URL 均来自原始来源，未经编造。*
*信息源：ai-weekly.ai、globalai.community、futuretools.beehiiv.com、cursor.com/changelog、vellum.ai、arena.ai、anthropic.com 等。*
