# AI 技术周报 · 2026-04-13

> 覆盖 2026 年 4 月 7 日 – 4 月 13 日 AI 领域对研发人员有价值的新闻、研究、模型与工具动态。预计阅读时间 ~20 分钟。

---

## 目录

1. [重点头条](#重点头条)
2. [Anthropic 动态](#anthropic-动态)
3. [OpenAI 动态](#openai-动态)
4. [Google 动态](#google-动态)
5. [Meta 动态](#meta-动态)
6. [Cursor Changelog](#cursor-changelog)
7. [模型 Coding 能力榜单](#模型-coding-能力榜单)
8. [模型费率对比](#模型费率对比)
9. [开源模型与工具](#开源模型与工具)
10. [AI 安全与治理](#ai-安全与治理)
11. [AI for Science 研究速递](#ai-for-science-研究速递)
12. [开发者工具与平台](#开发者工具与平台)
13. [行业观察](#行业观察)

---

## 重点头条

### 1. Anthropic 发布 Project Glasswing — 用 Claude Mythos Preview 守护关键基础设施

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等十余家巨头，发起 **Project Glasswing** 安全计划。该计划核心是一个尚未公开发布的前沿模型 **Claude Mythos Preview**，它在网络安全漏洞发现方面达到了接近最顶级人类专家的水平。

**关键成果：**
- 在 OpenBSD 中发现一个存在 **27 年的远程崩溃漏洞**
- 在 FFmpeg 中发现一个存在 **16 年的漏洞**，自动化测试工具曾扫过该行代码 500 万次都未发现
- 自主在 Linux 内核中发现并串联多个漏洞，实现从普通用户到完全控制的提权
- SWE-bench Verified 得分 **93.9%**（Opus 4.6 为 80.8%），CyberGym 得分 **83.1%**（Opus 4.6 为 66.6%）
- Anthropic 承诺 1 亿美元使用额度 + 400 万美元捐赠给开源安全组织

**🔗** [anthropic.com/glasswing](https://www.anthropic.com/glasswing)

### 2. Meta 发布 Muse Spark — 重回 AI 模型竞争第一线

Meta Superintelligence Labs 发布了首款旗舰模型 **Muse Spark**，现已在 Meta AI 网站和 App 中上线（美国），WhatsApp、Instagram、Facebook、Messenger 及 Meta 智能眼镜将在未来数周接入。

**技术亮点：**
- 支持文本 + 图片多模态输入
- 可同时运行多个 AI sub-agent 并行处理查询
- 提供 "Instant" 快速模式和 "Thinking" 深度推理模式
- 在 Arena.ai 综合排名中迅速跃升至 **第 3 名**

**🔗** [theverge.com — Meta Muse Spark Launch](https://www.theverge.com/tech/908769/meta-muse-spark-ai-model-launch-rollout)

### 3. OpenAI 推出 $100/月 ChatGPT Pro 计划 — 大幅提升 Codex 使用额度

OpenAI 于 4 月 9 日推出新的 **$100/月 Pro 层**，填补 $20 Plus 和 $200 Pro 之间的空缺，重点目标是重度 Codex 用户。

| 内容 | 详情 |
|---|---|
| Codex 使用量 | Plus 的 **5 倍**（推广期至 5.31 为 10 倍） |
| 模型访问 | GPT-5.4 / GPT-5.4-mini / GPT-5.3-Codex |
| 竞争对手 | 直接对标 Anthropic Claude Max（$100/月） |

**🔗** [community.openai.com — New $100 Pro Tier](https://community.openai.com/t/introducing-new-100-month-pro-tier/1378752)

---

## Anthropic 动态

### Claude Opus 4.6 持续领先

Claude Opus 4.6 保持旗舰模型地位。在 Arena.ai Code 赛道排名 **第 1/第 2**（thinking 与 non-thinking 版本），SWE-bench Verified 达 **80.8%**。

**🔗** [anthropic.com/claude/opus](https://www.anthropic.com/claude/opus)

### Claude Mythos Preview System Card 发布

Anthropic 公开了 Claude Mythos Preview 的系统卡，并将模型访问限制在经过审查的防御性网络安全合作伙伴中。

**🔗** [anthropic.com — Claude Mythos Preview System Card](https://www.anthropic.com/claude-mythos-preview-system-card)

### Anthropic 扩展与 Google/Broadcom 的算力合作

宣布扩大 TPU 计算合作，目标是多 GW 级的下一代算力基础设施，以支撑快速增长的 Claude 用户需求。

**🔗** [anthropic.com — Expand Partnership with Google and Broadcom](https://www.anthropic.com/news/anthropic-expands-partnership-with-google-and-broadcom)

### Claude Cowork 推出企业级功能

Claude Cowork 增加了企业级访问控制、使用分析和 **Zoom 集成**，支持团队协作工作流。

**🔗** [claude.com/blog/cowork-for-enterprise](https://claude.com/blog/cowork-for-enterprise)

### Anthropic Source Code 意外泄露回顾

上周尾声（4 月 1 日前后），Anthropic Claude Code 因打包失误意外泄露约 **50 万行源代码** 至公共 npm 注册表。泄露内容包含未发布功能标志（跨会话学习、持久化助手、远程控制等）。Anthropic 回应称"打包问题、人为失误，非安全漏洞"。这是一年多以来第二次 Claude Code 源码泄漏事件。

**🔗** [axios.com — Anthropic Leaked Source Code](https://www.axios.com/2026/03/31/anthropic-leaked-source-code-ai)

---

## OpenAI 动态

### OpenAI $122B 融资完成 — 估值 $852B

OpenAI 完成科技史上最大一轮融资：**$122B 承诺资本**，投后估值 $852B。ChatGPT 周活超 9 亿、付费用户 5000 万；API 每分钟处理超过 150 亿 token。

**🔗** [openai.com — Accelerating the Next Phase](https://openai.com/index/accelerating-the-next-phase-ai/)

### OpenAI 发布"智能时代"政策建议

政策文件 *Industrial Policy for the Intelligence Age* 提出：
- 建立公共财富基金，让公民共享 AI 经济增长
- 为四天工作制提供激励
- 建立 AI 对工资/失业影响的实时监测与自动触发机制
- 加速电力基础设施建设

**🔗** [WIRED 报道](https://share.google/dTkD67r5owqGwIQGs)

### Codex 推出按量付费团队定价

OpenAI 为 ChatGPT Business/Enterprise 引入 **Codex-only 按量付费座位**（基于 token 消耗），无固定月费。

**🔗** [openai.com — Codex Pay-As-You-Go](https://openai.com/index/codex-pay-as-you-go/)

### OpenAI 发布 Prism — AI 驱动科学论文审查

Prism 旨在提升论文审查质量和实验可复现性。

### OpenAI 安全研究员计划 (Safety Fellowship)

2026 年 9 月 – 2027 年 2 月，面向外部研究者，涵盖安全评估、伦理、隐私保护等方向。

**🔗** [openai.com — Safety Fellowship](https://openai.com/index/safety-fellowship/)

### OpenAI 收购 TBPN

收购科技访谈网络 TBPN，扩展 AI 媒体生态。

**🔗** [openai.com — OpenAI Acquires TBPN](https://openai.com/index/openai-acquires-tbpn/)

---

## Google 动态

### Gemma 4 开源发布 — Apache 2.0

Google 于 4 月 2 日发布 **Gemma 4** 模型家族，基于 Gemini 3 相同技术，首次采用 Apache 2.0 许可。

| 变体 | 参数 | 特点 |
|---|---|---|
| E2B | ~2B 有效 | 移动/边缘优化，支持音频输入 |
| E4B | ~4B 有效 | 移动/边缘优化，支持音频输入 |
| 26B MoE | 26B 总 / 4B 活跃 | 高速推理 |
| 31B Dense | 31B | 高性能推理 + 编码 |

- 多模态：文本 + 图片；E2B/E4B 还支持原生语音
- 上下文窗口：边缘模型 128K / 大模型 256K
- 原生支持 140+ 语言、函数调用
- 可通过 Hugging Face、Kaggle、Ollama、Google AI Studio 获取

**🔗** [blog.google — Gemma 4](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/)

### Google AI Edge Eloquent — 离线 AI 听写 App

基于 Gemma 的语音识别模型，本地运行，支持实时转录、自动去除填充词、多种格式化选项。目前在 iOS 上线。

**🔗** [TechCrunch 报道](https://techcrunch.com/2026/04/06/google-ai-edge-eloquent-offline-dictation-app/)

### Google Finance AI 全球化

AI 版 Google Finance 扩展至 100+ 国家，内置 Gemini 聊天机器人和增强图表工具。

### Google Vids 免费视频创作

使用 Veo 3.1 模型，每月 10 次免费生成；支持 AI 头像和 YouTube 直接发布。

**🔗** [blog.google — Google Vids](https://blog.google/innovation-and-ai/products/google-vids/)

### Gemini App 升级

新增 Notebook 同步（NotebookLM 联动）、交互式 3D 模型和动态图表嵌入对话。

---

## Meta 动态

### Meta 开源策略调整

Meta 计划为下一代 AI 模型同时提供开源版本，但部分能力保持私有。Alexandr Wang 主导的新 AI 架构将推动这一"混合开放"策略。

**🔗** [axios.com — Meta Open Source Models](https://www.axios.com/2026/04/06/meta-open-source-ai-models)

### Meta 收购 Moltbook

Meta 收购了 AI Agent 社交网络 Moltbook（以病毒式假帖文和 "always-on-directory" 功能闻名），进一步布局 AI 驱动的数字交互。

---

## Cursor Changelog

### 🔥 Cursor 3.0（4 月 2 日）

Cursor 3 发布 — **从 IDE 进化为以 Agent 为核心的开发环境**。

| 功能 | 说明 |
|---|---|
| **Agents Window** | 全新界面，支持多个 Agent 并行运行（本地 / Worktree / Cloud / SSH） |
| **Design Mode** | 在浏览器预览中直接标注 UI 元素，精确反馈给 Agent |
| **Agent Tabs** | 多聊天并排或网格视图 |
| **`/worktree`** | 创建隔离 Git Worktree，变更互不影响 |
| **`/best-of-n`** | 同一任务跨多个模型并行运行，各自独立 Worktree，对比结果 |
| **`Await` 工具** | Agent 可等待后台 Shell 命令或子 Agent 完成 |
| **大文件 Diff** | 渲染更快、更流畅、更省内存 |
| **浏览器自动化改进** | 收窄工具面、截图坐标点击作为 DOM 交互降级方案 |

**Enterprise：** 审计日志可读目录组名、云 Agent 密钥管理员控制、禁用 "Made with Cursor" 署名。

**🔗** [cursor.com/changelog/3-0](https://cursor.com/changelog/3-0)

### Composer 2（3 月 19 日）

Cursor 自研编码模型，在复杂编码任务上达到前沿水平。

| 模式 | 输入 | 输出 |
|---|---|---|
| Standard | $0.50/M | $2.50/M |
| Fast（默认） | $1.50/M | $7.50/M |

**🔗** [cursor.com/changelog/composer-2](https://cursor.com/changelog/composer-2)

### Bugbot 更新（4 月 8 日）

- **Learned Rules**：Bugbot 从 PR 评论反馈中自动提炼规则，提升未来审查质量
- **MCP 支持**：Teams/Enterprise 可给 Bugbot 接入 MCP 服务器获取额外上下文
- **"Fix All" 操作**：一键应用多个修复
- Resolution rate 达 **78%**

**🔗** [cursor.com/changelog/04-08-26](https://cursor.com/changelog/04-08-26)

### 自托管 Cloud Agents（3 月 25 日）

代码、构建产物和 Secrets 完全留在用户自有网络中运行，同时保留 Cloud Agent 的全部能力。

**🔗** [cursor.com/changelog/03-25-26](https://cursor.com/changelog/03-25-26)

### 30+ 新插件（3 月 11 日）

新增 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等合作伙伴插件，Cloud Agent 可在自动化工作流中使用。

**🔗** [cursor.com/changelog/03-11-26](https://cursor.com/changelog/03-11-26)

---

## 模型 Coding 能力榜单

> 数据来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)（更新于 2026-03-23）及 [arena.ai/leaderboard/code](https://arena.ai/leaderboard/code)（更新于 2026-04-09）

### SWE-bench Verified（Agentic Coding）

| 排名 | 模型 | 得分 |
|---|---|---|
| 🥇 | Claude Mythos Preview（未公开） | **93.9%** |
| 🥈 | Claude Sonnet 4.5 | 82.0% |
| 🥉 | Claude Opus 4.5 | 80.9% |
| 4 | Claude Opus 4.6 | 80.8% |
| 5 | GPT 5.2 | 80.0% |
| 6 | Claude Sonnet 4.6 | 79.6% |
| 7 | Gemini 3 Pro | 76.2% |
| 8 | GPT 5.1 | 76.3% |

### LiveCodeBench（代码生成）

| 排名 | 模型 | 得分 |
|---|---|---|
| 🥇 | Kimi K2 Thinking | **83.1%** |
| 🥈 | Gemini 3 Pro | 79.7% |
| 🥉 | Grok 3 Beta | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### Arena.ai Code Leaderboard（真人盲评 Coding）

| 排名 | 模型 | Elo |
|---|---|---|
| 🥇 | Claude Opus 4.6 (thinking) | 1548 |
| 🥈 | Claude Opus 4.6 | 1542 |
| 🥉 | Muse Spark (Z.ai / MIT) | 1530 |
| 4 | Claude Sonnet 4.6 | 1521 |
| 5 | Claude Opus 4.5 | 1490 |
| 6 | Claude Opus 4.5 (thinking) | 1466 |
| 7 | GPT-5.4-high | 1457 |
| 8 | Gemini 3 Pro | 1456 |
| 9 | Kimi K2.5 (thinking) | 1453 |
| 10 | Kimi K2 Thinking | 1439 |

### Tool Use / Function Calling (BFCL)

| 排名 | 模型 | 得分 |
|---|---|---|
| 🥇 | GPT-4.5 | 69.9% |
| 🥈 | OpenAI o3-mini | 65.1% |
| 🥉 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27B | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

---

## 模型费率对比

> 数据来源：[vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding) 及各官方定价页

| 模型 | 上下文 | 输入 $/M | 输出 $/M | 速度 (t/s) | 延迟 |
|---|---|---|---|---|---|
| **Claude Opus 4.6** | 200K | $5 | $25 | 67 | 1.6s |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 | 0.73s |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 | 0.003s |
| **GPT 5.2** | 400K | $1.50 | $14 | 92 | 0.6s |
| **GPT-5.4-high** | — | $2.50 | $15 | — | — |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 | 30.3s |
| **Kimi K2 Thinking** | 256K | $0.60 | $2.50 | 79 | 25.3s |
| **Claude Sonnet 4.5** | 200K | $3 | $15 | 69 | 31s |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.10 | 33 | 4s |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 | 4s |
| **OpenAI o3-mini** | 200K | $1.10 | $4.40 | 214 | 14s |
| **Llama 4 Scout** | 10M | $0.11 | $0.34 | 2600 | 0.33s |
| **Llama 4 Maverick** | 10M | $0.20 | $0.60 | 126 | 0.45s |
| **Gemma 3 27B** | 128K | $0.07 | $0.07 | 59 | 0.72s |
| **Cursor Composer 2 (Fast)** | — | $1.50 | $7.50 | — | — |
| **Cursor Composer 2 (Standard)** | — | $0.50 | $2.50 | — | — |

**费率趋势：** Kimi K2 Thinking 以 $0.60/$2.50 的价格在 LiveCodeBench 拿下第一（83.1%），性价比极高。Gemini 3 Pro 拥有 10M 上下文但延迟较大。Llama 4 系列在低价位和超大上下文上继续领先。

---

## 开源模型与工具

### Gemma 4 (Google) — Apache 2.0 开源
四种尺寸（E2B/E4B/26B-MoE/31B-Dense），原生支持 140+ 语言和函数调用。详见 [Google 动态](#google-动态) 部分。

### HappyHorse-1.0 (Alibaba)
匿名发布的视频生成模型，迅速跃居 text-to-video 和 image-to-video 排行榜前列。

**🔗** [theinformation.com 报道](https://www.theinformation.com/briefings/alibaba-anonymously-launches-new-ai-video-model)

### Cohere 开源转录模型
快速且准确的开源 ASR 模型发布。

### dots.mocr — 开源多模态 OCR
华中科技大学 + 小红书 Hi Lab 联合开源，突破传统 OCR 限制，实现文本、图表、表格统一结构化处理，支持 SVG 代码转换。

**🔗** [hyper.ai/en/news/50104](https://hyper.ai/en/news/50104)

### World Labs: Marble 1.1 / 1.1-Plus
升级版 3D 环境生成模型。

### Mistral Voxtral-4B-TTS
3 秒音频即可克隆声音的开源 TTS 模型。

**🔗** [hyper.ai/en/news/50240](https://hyper.ai/en/news/50240)

### CapCut Dreamina Seedance 2.0
在美国上线免费试用 + Pro 折扣，视频生成能力再提升。

---

## AI 安全与治理

### Anthropic Project Glasswing
详见 [重点头条第 1 条](#1-anthropic-发布-project-glasswing--用-claude-mythos-preview-守护关键基础设施)。

### Microsoft 开源 AI Agent 运行时安全工具包
为企业部署 AI Agent 提供运行时安全防护。

### GitHub Copilot CLI "Rubber Duck"
实验性功能：用第二个模型审查主编码 Agent 的方案（双模型交叉验证），提升复杂多文件任务的正确率。

**🔗** [github.blog — Rubber Duck](https://github.blog/2026-04-06-copilot-cli-rubber-duck/)

### AI Agent 两小时攻破 McKinsey 聊天机器人
安全初创 CodeWall 的红队实验：自主 AI Agent 仅用 2 小时获取 McKinsey 内部聊天平台的完整读写权限，暴露数千万聊天记录和数十万敏感文件。已在实验后修复，但凸显 AI 对 AI 攻击的速度威胁。

### OpenAI Safety Fellowship
面向外部研究者的 AI 安全研究计划（2026.9 – 2027.2）。

**🔗** [openai.com — Safety Fellowship](https://openai.com/index/safety-fellowship/)

---

## AI for Science 研究速递

| 研究 | 机构 | 亮点 |
|---|---|---|
| **EMSeek** — 电子显微镜多 Agent 平台 | Cornell | 2–5 分钟将电镜图像转化为材料科学洞见，比专家流程快 50 倍 |
| **DRiffusion** — 扩散模型加速 | MIT | 1.4–3.7 倍推理加速，不损失生成质量 |
| **DefectNet** — 半导体缺陷预测 | MIT | 基于 2000 种半导体模拟光谱数据预测替代缺陷 |
| **VibeGen** — 动态蛋白质生成 | MIT + CMU | 首个端到端动态蛋白质生成模型 |
| **RAVEN** — 系外行星发现 | Warwick | AI 发现 118 颗新系外行星，整体准确率 91% |
| **Wave-Former** — 无线视觉重建 | MIT | 对完全遮挡物体达 85% 重建准确率 |
| **Proteína-Complexa** — 蛋白质 Binder 生成 | NVIDIA + Oxford | ICLR 2026，原子级精度，SOTA |
| **AQuaRef** — AI 量子精修 | CMU + Wrocław + Florida | 首次用量子力学约束精修蛋白质全原子模型 |

> 更多 AI for Science 论文可访问 [hyper.ai/en/news](https://hyper.ai/en/news)

---

## 开发者工具与平台

### Atlassian Confluence AI 视觉工具 + 第三方 Agent

- **Remix**（Open Beta）：将 Confluence 数据转化为图表、图形等视觉资产
- 三个新 MCP Agent：连接 Lovable（创意原型）、Replit（技术文档转应用）、Gamma（演示文稿）

**🔗** [techcrunch.com — Atlassian AI Tools](https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/)

### Microsoft MAI 三模型发布

- **MAI-Transcribe-1**：25 语言最精准转录模型
- **MAI-Voice-1**：语音生成
- **MAI-Image-2**：图像生成
均通过 Microsoft Foundry 提供。

**🔗** [microsoft.ai — MAI-Transcribe-1](https://microsoft.ai/news/state-of-the-art-speech-recognition-with-mai-transcribe-1/)

### Perplexity 深化 Plaid 集成 + 税务功能

- 银行账户、信用卡、贷款一站式连接
- 新增 AI 税务模块（美国联邦税）

**🔗** [perplexity.ai — Computer for Taxes](https://www.perplexity.ai/hub/blog/introducing-computer-for-taxes)

### Spotify AI 播放列表升级

AI 播放列表生成功能现支持混入播客内容。

### Upwork × ChatGPT

ChatGPT 内可直接搜索和雇佣 Upwork 自由职业者。

### Journey — 可复用 AI Agent 注册表

将系统提示、技能、工具配置和代码打包为可安装、版本化的 Bundle，支持 Claude Code、Cursor、Cline 等。

---

## 行业观察

### Vibe Coding 引发 App Store 应用爆发

2026 Q1 全球新 App 发布量同比增长 **84%**（对比 2016–2024 下降 48%）。主要驱动力：Claude Code 和 Codex 等 Vibe Coding 工具让非程序员也能构建可用应用。Replit 用户几个月内在 App Store 发布了近 5000 个应用。

**🔗** [The Information 报道](https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter)

### Cognichip $60M 融资 — AI 设计芯片

用深度学习缩短芯片设计周期一半以上、降低成本 75%+。构建专有数据集+合成数据，解决芯片设计 IP 机密性问题。

**🔗** [techcrunch.com — Cognichip](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)

### Amazon 承认 AI 过度使用冲击核心业务

在工程师会议中承认电商平台中 AI 的广泛应用导致了购物网站的功能问题和用户体验下降。

### Anthropic 研究：建筑师和工程师最易被 AI 自动化

LLM 可能将这些职业的任务完成时间缩短一半。

### OpenAI CEO 与 CFO 在 IPO 时间上产生分歧

OpenAI 内部对 IPO 时机存在不同策略判断。

### SpaceX 秘密递交 IPO 申请

在 AI 竞争对手之前率先行动。

---

> **编辑说明：** 本周报基于 [AI-Weekly](https://ai-weekly.ai/category/newsletter/)、[Global AI Community Weekly](https://globalai.community/weekly/141/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI News](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)、[Arena.ai Leaderboard](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/) 等信息源整合编辑。同一事件多源报道仅保留一条主条目。所有 URL 均为原始来源链接。
