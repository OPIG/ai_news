# AI 技术周报 2026-04-15（04.08 – 04.15）

> 面向研发人员的 AI 领域一周要闻精选。覆盖大模型动态、开发工具、研究进展、安全与基础设施等方向。

---

## 目录

1. [重点头条](#1-重点头条)
2. [大模型与 API 动态](#2-大模型与-api-动态)
3. [Cursor Changelog](#3-cursor-changelog)
4. [模型 Coding 能力榜单与费率](#4-模型-coding-能力榜单与费率)
5. [AI 编程与开发工具](#5-ai-编程与开发工具)
6. [AI Agent 与自动化](#6-ai-agent-与自动化)
7. [AI 安全与网络安全](#7-ai-安全与网络安全)
8. [AI for Science / 研究前沿](#8-ai-for-science--研究前沿)
9. [开源模型与数据集](#9-开源模型与数据集)
10. [行业基础设施](#10-行业基础设施)

---

## 1. 重点头条

### Anthropic 发布 Project Glasswing——用 AI 保护全球关键软件

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Linux Foundation、Microsoft、NVIDIA、Palo Alto Networks 等顶级机构，发起 **Project Glasswing** 计划。核心武器是未公开发布的前沿模型 **Claude Mythos Preview**，该模型在漏洞发现方面已超越绝大多数人类安全专家。

**关键发现：**
- 发现了 OpenBSD 中一个存在 **27 年**的远程崩溃漏洞
- 发现了 FFmpeg 中一个存在 **16 年**的漏洞（自动化测试工具对该行代码测试了 500 万次而未发现）
- 在 Linux 内核中自主发现并串联多个漏洞，实现从普通用户到完全控制的提权

**Mythos Preview 性能亮点：**

| 评测 | Mythos Preview | Claude Opus 4.6 |
|------|---------------|-----------------|
| SWE-bench Verified | **93.9%** | 80.8% |
| SWE-bench Pro | **77.8%** | 53.4% |
| Terminal-Bench 2.0 | **82.0%** | 65.4% |
| CyberGym | **83.1%** | 66.6% |
| GPQA Diamond | **94.6%** | 91.3% |
| Humanity's Last Exam (w/ tools) | **64.7%** | 53.1% |

Mythos Preview 不会公开发售，定价 $25/$125 per M tokens（仅限合作伙伴）。Anthropic 承诺提供 $1 亿使用额度 + $400 万开源安全捐赠。

🔗 https://www.anthropic.com/glasswing

### Anthropic 正在准备 Claude Opus 4.7 及 AI 设计工具

据 The Information 报道，Anthropic 正在准备推出 Claude Opus 4.7 以及一款新的 AI 设计工具（用于构建网站和演示文稿）。

🔗 https://www.theinformation.com/briefings/exclusive-anthropic-preps-opus-4-7-model-ai-design-tool

### OpenAI 泄露内部备忘录：全力对抗 Anthropic

OpenAI 首席营收官 Denise Dresser 向员工发送了一份四页战略备忘录。核心观点：

- **平台思维**："多产品采用使我们更难被替代" —— 要从独立产品线转向统一平台
- **直指 Anthropic**："他们的叙事建立在恐惧和限制之上"；指控 Anthropic 通过会计处理夸大了约 $80 亿的营收规模
- **竞争形势**："市场竞争从未如此激烈"，承认 Anthropic 在编程领域的先发优势

🔗 https://www.theverge.com/ai-artificial-intelligence/911118/openai-memo-cro-ai-competition-anthropic

### OpenAI 完成 $1220 亿融资，估值 $8520 亿

OpenAI 完成科技史上最大一轮融资。关键数字：
- ChatGPT **9 亿** 周活跃用户，5000 万付费订户
- 月营收 **$20 亿**（2024 年底每季度才 $10 亿）
- API 每分钟处理超过 **150 亿** token
- 企业收入占比超过 **40%**

🔗 https://openai.com/index/accelerating-the-next-phase-ai/

---

## 2. 大模型与 API 动态

### Meta 发布 Muse Spark 模型

Meta Superintelligence Labs 发布旗下第一个面向自家产品生态的旗舰模型 **Muse Spark**：
- 支持文本和图像输入，可运行多个 AI 子代理并行处理查询
- 提供 "Instant" 快速模式和 "Thinking" 深度推理模式
- 已在 Meta AI 网站 / app 上线，WhatsApp / Instagram / Facebook / Messenger 及智能眼镜后续跟进
- 在 **Arena.ai Text 排行榜中位列第 3**

🔗 https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout

### Google Gemma 4 开源发布

Google 发布 Gemma 4 开源模型家族，专为推理任务和自主 Agent 工作流设计。其中 **Gemma-4-31B-it** 支持高达 256K 上下文，能力对标 Qwen 3.5 397B。

🔗 https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/

### OpenAI 发布 GPT-5.4-Cyber 模型

OpenAI 扩大 Trusted Access 计划，面向获批安全机构发布 **GPT-5.4-Cyber** 模型，专门用于网络安全防御。同时推出 $100/月 的 ChatGPT Pro 方案，大幅提高 Codex 用量限制。

🔗 https://openai.com/index/scaling-trusted-access-for-cyber-defense/

### Alibaba HappyHorse-1.0 视频模型

阿里巴巴（匿名）发布 HappyHorse-1.0 视频生成模型，迅速登顶 text-to-video 和 image-to-video 排行榜。

🔗 https://www.theinformation.com/briefings/alibaba-anonymously-launches-new-ai-video-model

### Cohere 发布开源语音转录模型

Cohere 开源了高精度转录模型；同期 **Chandra-ocr-2** 视觉语言模型在复杂场景 OCR 上取得了精确解析能力。

🔗 https://hyper.ai/en/news/50398

### Mistral Voxtral-4B-TTS-2603 开源

Mistral 开源了 **Voxtral-4B-TTS-2603** 语音合成模型——仅需 3 秒音频即可实现 "voice-over 自由"。

🔗 https://hyper.ai/en/news/50240

---

## 3. Cursor Changelog

### Cursor 3.1（2026-04-13）

**平铺布局（Tiled Layout）：** 将当前视图拆分为多个面板，并行运行和管理多个 Agent。支持拖拽、展开、键盘绑定导航，布局跨会话保持。

**升级语音输入：** 全程录音 + 批量 STT 转录，更可靠、更准确。`Ctrl+M` 按住说话，带波形、计时器和取消/确认按钮。

**空状态分支选择：** 启动 Agent 前可搜索并选择目标分支，减少误操作。

**Diff → 文件导航：** 从 diff 直接跳转到文件精确行号，支持手动编辑、Tab、Go to Definition 等。

**文件搜索过滤：** "Search in Files" 新增 include/exclude 过滤器。

**其他改进：** Plan tab 支持保存/复制/导出 Markdown；大型编辑流畅度提升（丢帧减少 ~87%）；长对话滚动不再卡顿。

🔗 https://cursor.com/changelog/3-1

### Bugbot 大升级（2026-04-08）

- **Learned Rules：** Bugbot 可从 PR 反馈中自动学习规则，提升后续代码审查质量
- **MCP 支持：** Bugbot 现可接入 MCP 服务器获取额外上下文
- 解决率提升至 **78%**
- 新增 "Fix All" 一键修复多个 Bugbot 发现
- Autofix 仅在发现足够严重时才触发，减少噪音

🔗 https://cursor.com/changelog/04-08-26

### Cursor 3.0（2026-04-02）

- **Agents Window：** 全新界面，支持本地 / worktrees / 云端 / 远程 SSH 并行运行多个 Agent
- **Design Mode：** 浏览器中直接标注 UI 元素给 Agent
- `/worktree` 命令创建隔离 git worktree
- `/best-of-n` 命令跨多模型并行运行同一任务并比较结果
- MCP Apps 支持结构化内容输出

🔗 https://cursor.com/changelog/3-0

### 自托管云代理（2026-03-25）

Cursor 支持 **self-hosted cloud agents**：代码、构建产物、密钥全部留在你自己的网络中。

🔗 https://cursor.com/changelog/03-25-26

### Composer 2（2026-03-19）

前沿级别编码性能。定价：
- Standard：$0.50/M input，$2.50/M output
- Fast（默认）：$1.50/M input，$7.50/M output

🔗 https://cursor.com/changelog/composer-2

---

## 4. 模型 Coding 能力榜单与费率

> 数据来源：[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)（更新至 2026-03-23）及 [Arena.ai Code Leaderboard](https://arena.ai/leaderboard/code)（2026-04-14）

### SWE-bench Verified（Agentic Coding 能力）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | Claude Sonnet 4.5 | **82.0%** |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

### LiveCodeBench（竞赛编程 / 代码生成）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | Kimi K2 Thinking | **83.1%** |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### Tool Use（BFCL）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | GPT-4.5 | **69.9%** |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai Code 排行榜 Top 10（ELO 评分）

| 排名 | 模型 | ELO | 费率 (input/output per M) |
|------|------|-----|--------------------------|
| 1 | Claude Opus 4.6 (thinking) | 1548 | $5 / $25 |
| 2 | Claude Opus 4.6 | 1545 | $5 / $25 |
| 3 | Muse Spark (Z.ai/MIT) | 1537 | $0.95 / $3.15 |
| 4 | Claude Sonnet 4.6 | 1524 | $3 / $15 |
| 5 | Claude Opus 4.5 (thinking) | 1490 | $5 / $25 |
| 6 | Claude Opus 4.5 | 1468 | $5 / $25 |
| 7 | GPT-5.3 Codex | 1457 | $2.50 / $15 |
| 8 | Gemini 3 Pro | 1454 | $2 / $12 |
| 9 | Qwen 3.5 Max | 1453 | $0.33 / $1.95 |
| 10 | Kimi K2 Thinking | 1440 | $1 / $3.20 |

### 主流模型费率速查

| 模型 | 上下文窗口 | Input $/M | Output $/M | 速度 (t/s) |
|------|-----------|----------|-----------|-----------|
| Claude Opus 4.6 | 200K (1M beta) | $5 | $25 | 67 |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 |
| GPT 5.2 | 400K | $1.50 | $14 | 92 |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 |
| Gemini 3 Pro | 10M | $2 | $12 | 128 |
| Kimi K2 Thinking | 256K | $0.60 | $2.50 | 79 |
| DeepSeek-R1 | 128K | $0.55 | $2.19 | 24 |
| DeepSeek V3 0324 | 128K | $0.27 | $1.10 | 33 |
| Llama 4 Maverick | 10M | $0.20 | $0.60 | 126 |
| Llama 4 Scout | 10M | $0.11 | $0.34 | 2600 |

**趋势观察：** Anthropic Claude 系列在 agentic coding 榜单上依然占据统治地位；Kimi K2 Thinking 在竞赛编程类评测中表现突出；Gemini 3 Pro 在超长上下文（10M）场景下极具性价比。开源方面 DeepSeek 和 Llama 4 提供了极低成本的选择。

---

## 5. AI 编程与开发工具

### Vibe Coding 引爆 App Store

The Information 报道，2026 Q1 全球新上架 app 数量同比 **增长 84%**——此前 2016–2024 间新 app 一直在下降。Replit 用户在几个月内就发布了近 5,000 个 app。但低质量 app 泛滥和应用发现问题也随之而来。

🔗 https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter

### Atlassian 推出 AI 可视化工具和第三方 Agent

- **Remix（开放 Beta）：** 将 Confluence 数据自动转为图表和可视化资产
- 三个新的第三方 MCP Agent：Lovable（想法→原型）、Replit（技术文档→应用）、Gamma（构建演示文稿）

🔗 https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/

### Microsoft Agent Skills 更新

Microsoft Agent Framework 的 Python SDK 新增：全代码定义 Skills、脚本执行能力、审批流程。

🔗 https://globalai.community/weekly/141/

### dots.mocr：开源 SOTA OCR 模型

华中科技大学与小红书 Hi Lab 联合开源 **dots.mocr** 多模态文档解析工具，突破传统 OCR 限制，支持文本/图表/表格统一结构化处理及 SVG 代码转换。

🔗 https://hyper.ai/en/news/50104

### Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

教程：使用 Qwen3.5-27B 蒸馏 Claude 4.6 Opus 的推理能力，在高质量输出与低门槛部署之间取得平衡。

🔗 https://hyper.ai/en/news/50172

---

## 6. AI Agent 与自动化

### Microsoft 测试 OpenClaw 风格的 Copilot 常驻 Bot

Microsoft 正在测试让 M365 Copilot 全天候自主运行：监控 Outlook 收件箱和日历、每天建议任务列表、后台完成工作。还在探索针对营销/销售/财务的角色专属 Agent。

🔗 https://techcrunch.com/2026/04/13/microsoft-is-working-on-yet-another-openclaw-like-agent/

### Meta 构建 Zuckerberg AI 分身

Meta 正在训练一个 AI 版 Zuckerberg 供员工"和老板对话"。Zuckerberg 本人参与了训练过程，输入了他的风格、语气和战略观点。

🔗 https://www.theguardian.com/technology/2026/apr/13/meta-ai-mark-zuckerberg-staff-talk-to-the-boss

### Claude Cowork 企业功能上线

Claude Cowork 推出企业级控制、使用分析和 Zoom 集成，支持团队工作流。

🔗 https://claude.com/blog/cowork-for-enterprise

### Google Chrome Skills 功能

Chrome 推出 Skills 功能，允许用户保存并即时运行 Gemini AI prompt。

🔗 https://blog.google/products-and-platforms/products/chrome/skills-in-chrome/

### Boston Dynamics Spot + Gemini Robotics

Boston Dynamics 展示 Spot 机器人使用 Google Gemini Robotics-ER 1.5 实现自主家庭清洁。

🔗 https://bostondynamics.com/blog/tools-for-your-to-do-list-with-spot-and-gemini-robotics/

---

## 7. AI 安全与网络安全

### AI Agent 两小时攻破 McKinsey 聊天机器人

安全创业公司 CodeWall 的红队实验中，自主 AI Agent 在两小时内获取了 McKinsey 内部聊天平台的完整读写权限，暴露了数千万条聊天记录和数十万敏感文件。虽然是受控测试已被修补，但揭示了 AI Agent 以机器速度自动化攻击其他 AI 系统的安全隐患。

🔗 https://globalai.community/weekly/141/

### Anthropic 意外泄露 50 万行 Claude Code 源码

一个调试文件被意外打包到 Claude Code 更新中，暴露了完整代码库（近 2,000 个文件、50 万行代码）。泄露内容包含多个未发布功能标记：跨会话学习转移、"持久助手"（用户离线时继续工作）、远程控制能力等。这是一年多来 Claude Code 的第二次泄露。

🔗 https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai

### Vibe Coding 安全风险警告

安全专家警告，vibe coding（AI 辅助开发）生成的代码中高达 **65%** 可能存在安全漏洞，容易被恶意软件利用。

### MIT CompreSSM：降低模型训练计算成本

MIT 研究团队提出基于控制理论的 **CompreSSM** 技术，在训练过程中移除状态空间模型的不必要复杂度，降低计算成本。

---

## 8. AI for Science / 研究前沿

### MIT DRiffusion：扩散模型推理加速 1.4–3.7×

MIT 提出 **DRiffusion** 草稿-精化扩散模型，结合系统级和数学优化，在不牺牲生成质量的前提下实现显著加速。

🔗 https://hyper.ai/en/news/50209

### 韩国 KAIST：AI 从头设计小分子结合蛋白

KAIST 团队利用深度学习以 NTF2 为核心从头设计小分子结合蛋白，开发了能选择性识别皮质醇的 AI 生物传感器。

🔗 https://hyper.ai/en/news/50599

### 法国巴斯德研究所：深度学习预测 239 万抗噬菌体蛋白

开发了 ALBERT_DF、ESM_DF、GeneCLR_DF 三个模型，实现大规模抗噬菌体功能预测。

🔗 https://hyper.ai/en/news/50491

### Cornell EMSeek：多代理电镜图像分析平台

2–5 分钟内将电镜图像转化为材料科学洞察，比专家工作流快约 50 倍。

🔗 https://hyper.ai/en/news/50298

### MIT VibeGen：首个端到端动态蛋白质生成模型

MIT + CMU 提出 **VibeGen**，结合序列生成和振动动力学预测，实现蛋白质从头设计。

🔗 https://hyper.ai/en/news/50061

### HKU DeepTutor：多代理个人学习助手开源

港大团队开源 **DeepTutor**，通过多代理协作实现涵盖理解、推理和生成的交互式学习。

🔗 https://hyper.ai/en/news/50558

### MIT DefectNet：光谱预测半导体缺陷

基于 2,000 种半导体材料的模拟光谱数据，可同时分析六种共存的替代缺陷。

🔗 https://hyper.ai/en/news/50122

---

## 9. 开源模型与数据集

### 开源模型市场预计 2030 年达 $500 亿+

GlobalNewswire 报告：开源 AI 模型市场 2026 年 $230.8 亿 → 2030 年 $500.3 亿。

🔗 https://www.globenewswire.com/news-release/2026/04/14/3273706/0/en/Open-Source-AI-Model-Market-Research-Report-2026-50-Bn-Opportunities-Trends-Competitive-Landscape-Strategies-and-Forecasts-2020-2025-2025-2030F-2035F.html

### Google 开源洪水数据集 Groundsource

基于 Gemini 处理 150 个国家新闻，包含超过 **260 万**条历史洪水记录。

🔗 https://hyper.ai/en/news/49917

### NVIDIA 开源推理数据集汇编

NVIDIA、OpenAI 等多机构联合发布开源推理数据集，涵盖数学、空间推理、Wiki QA、视觉常识等多领域。

🔗 https://hyper.ai/en/news/50029

### Journey：可复用 AI Agent 注册中心

将 system prompts、技能、工具配置和代码打包为可安装的版本化 bundle。支持通过 CLI / MCP / API 安装到 Claude Code、Cursor、Cline 等工具中。

🔗 https://futuretools.beehiiv.com/p/meta-s-ai-comeback-begins

### Hubble：AI 模型"遗忘"研究开源工具

新发布的开源工具，帮助研究人员研究 AI 模型如何"遗忘"敏感训练材料。

---

## 10. 行业基础设施

### Anthropic 与 Google/Broadcom 扩大合作——多 GW 级下一代算力

Anthropic 宣布与 Google 和 Broadcom 扩大合作，获取多千兆瓦级下一代计算能力。

🔗 https://www.anthropic.com/news/google-broadcom-partnership-compute

### Cognichip 融资 $6000 万：用 AI 设计芯片

AI ↔ 芯片闭环：使用深度学习辅助芯片设计，承诺将芯片设计周期缩短一半以上、成本降低 75%+。

🔗 https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/

### NVIDIA 推出 Ising 开源量子模型

NVIDIA 发布 Ising 开源模型，旨在加速量子系统校准和纠错。

🔗 https://nvidianews.nvidia.com/news/nvidia-launches-ising-the-worlds-first-open-ai-models-to-accelerate-the-path-to-useful-quantum-computers

### OpenAI 发布 "Intelligence Age" 政策建议

OpenAI 发布政策文件 "Industrial Policy for the Intelligence Age"，提出：公共财富基金、四天工作周激励、AI 对就业影响自动触发机制、加速电网建设等建议。

🔗 https://share.google/dTkD67r5owqGwIQGs

### Google AI Edge Eloquent：离线 AI 语音转文字 App

Google 静默发布 iOS 离线语音转文字 App，使用 Gemma 模型本地运行。支持实时转录、文本润色（去除"um""ah"）、多种输出风格、Gmail 关键词导入。暗示 Android 版本即将到来。

🔗 https://futuretools.beehiiv.com/p/the-intelligence-age-is-coming

---

## 快讯速览

| 事件 | 链接 |
|------|------|
| Perplexity 深化 Plaid 集成：连接银行/信用卡/贷款 | [链接](https://www.perplexity.ai/hub/blog/plaid-integration-provides-full-view-of-personal-finances) |
| Google Gemini App 加入 Notebook 功能，与 NotebookLM 同步 | [链接](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) |
| Google Gemini App 新增交互式 3D 模型和动态图表 | [链接](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/) |
| Spotify AI Playlist 功能升级，支持 Podcast 混入 | [链接](https://techcrunch.com/2026/04/07/spotifys-prompted-playlist-feature-will-now-work-for-podcasts-too/) |
| OpenAI 发布 Prism（AI 论文评审/可复现性平台）| [链接](https://x.com/kevinweil/status/2041573799775367525) |
| Anthropic Windows 支持 Claude 桌面计算机控制功能 | [链接](https://x.com/claudeai/status/2039836891508261106) |
| OpenAI 收购科技脱口秀 TBPN | [链接](https://openai.com/index/openai-acquires-tbpn/) |
| Microsoft 发布 MAI Transcribe 1 多语言语音转录模型 | [链接](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/) |
| World Labs 发布 Marble 1.1 / 1.1-Plus 模型 | [链接](https://x.com/theworldlabs/status/2041554646561677701) |
| Anthropic 投资 $1 亿成立 Claude Partner Network | [链接](https://www.anthropic.com/news/claude-partner-network) |
| Anthropic 发布 Anthropic Institute | [链接](https://www.anthropic.com/news/the-anthropic-institute) |
| Anthropic 与澳大利亚政府签署 AI 安全 MOU | [链接](https://www.anthropic.com/news/australia-MOU) |
| Anthropic 与 Mozilla 合作改善 Firefox 安全 | [链接](https://www.anthropic.com/news/mozilla-firefox-security) |

---

## 本周观点

1. **安全攻防进入 AI 对 AI 时代：** Project Glasswing 标志着 AI 安全从"人找漏洞"向"AI 找漏洞 + AI 修漏洞"的范式转变。Mythos Preview 在 SWE-bench Verified 上 93.9% 的成绩意味着自动化软件维护已接近实用门槛。
2. **Coding Agent 竞赛白热化：** Anthropic 在 Arena.ai Code 榜单上独占前六，但 OpenAI 内部备忘录显示正从平台战略层面发力反击。Cursor 3.x 快速迭代（并行 Agent、Bugbot 学习规则、Composer 2）说明工具层的演进速度不亚于模型层。
3. **开源模型性价比飙升：** Kimi K2 Thinking ($0.60/$2.50) 在 LiveCodeBench 登顶，DeepSeek V3 / Llama 4 Scout 费率已低至分级以下，对中小团队极具吸引力。

---

*信息源：[AI-Weekly](https://ai-weekly.ai/category/newsletter/)、[Global AI Community Weekly #141](https://globalai.community/weekly/141/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI News](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)、[Arena.ai Leaderboard](https://arena.ai/leaderboard)、[Anthropic Newsroom](https://www.anthropic.com/news)*
