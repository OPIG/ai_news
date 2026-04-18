# AI 技术周报 2026-04-18

> 本期覆盖 2026 年 4 月 11 日 – 4 月 18 日 AI 领域对研发人员最具价值的动态。  
> 预计阅读时间：约 20 分钟

---

## 目录

1. [本周重磅：Anthropic Claude Opus 4.7 & Claude Design](#1-本周重磅anthropic-claude-opus-47--claude-design)
2. [模型发布与更新](#2-模型发布与更新)
3. [AI Agent 基础设施](#3-ai-agent-基础设施)
4. [Cursor Changelog（4 月更新汇总）](#4-cursor-changelog4-月更新汇总)
5. [模型 Coding 能力榜单与费率](#5-模型-coding-能力榜单与费率)
6. [开发工具与开源项目](#6-开发工具与开源项目)
7. [AI 安全与治理](#7-ai-安全与治理)
8. [AI for Science 论文精选](#8-ai-for-science-论文精选)
9. [行业动态速览](#9-行业动态速览)

---

## 1. 本周重磅：Anthropic Claude Opus 4.7 & Claude Design

### Claude Opus 4.7 — 编码与 Agent 的又一次飞跃

**发布时间**：2026-04-16  
**详情**：https://www.anthropic.com/news/claude-opus-4-7

Anthropic 发布最新旗舰模型 Claude Opus 4.7，在高级软件工程、长时间自主任务处理和指令遵循方面带来显著提升。核心亮点：

- **SWE-Bench Verified**：87.6%（Opus 4.6 为 80.8%），目前为所有公开模型中最高
- **CursorBench**：70%（Opus 4.6 为 58%），由 Cursor 官方评估确认
- **Terminal-Bench 2.0**：82.2%（Opus 4.6 为 78.1%）
- **视觉能力大幅升级**：支持最高 2,576 像素长边（约 375 万像素），是此前 Claude 模型的 3 倍以上，对截图分析、复杂图表理解场景意义重大
- **新增 `xhigh` effort 级别**：在 `high` 和 `max` 之间新增一个精细控制点，Claude Code 默认已调整为 `xhigh`
- **文件系统记忆增强**：跨多会话长任务中能持久记住关键笔记，减少重复上下文提供
- **新 tokenizer**：相同输入可能映射至 1.0–1.35× tokens（需注意费率影响）
- **Claude Code 新增 `/ultrareview` 命令**：启动专门的代码审查会话，像资深评审一样阅读变更并标记 bug 和设计问题
- **Auto Mode** 扩展至 Max 用户，可在权限许可下让 Claude 更长时间自主运行

**定价不变**：$5/M input tokens，$25/M output tokens  
**API 标识**：`claude-opus-4-7`

**早期测试者反馈汇总**（摘自 Anthropic 公告）：
- Cursor："在 CursorBench 上 Opus 4.7 是能力的一次有意义跳跃"
- Devin："将长时间自主推理提升到新水平，能连贯工作数小时"
- Replit："用更低的成本实现同样的质量——更高效、更精确"
- Vercel："在一次性编码任务上表现极佳，比 Opus 4.6 更正确、更完整"
- CodeRabbit："召回率提升 10%+，能发现最复杂 PR 中最难检测的 bug"
- XBOW："计算机视觉准确率从 54.5% 跃升至 98.5%"

### Claude Design — AI 设计工具正式发布

**发布时间**：2026-04-17  
**详情**：https://www.anthropic.com/news/claude-design-anthropic-labs

Anthropic Labs 推出 Claude Design，一款基于 Opus 4.7 视觉能力的 AI 设计工具，面向非设计背景用户也能快速创建原型、幻灯片、单页文档和营销物料。

核心能力：
- **对话式迭代**：通过聊天描述需求，Claude 生成初版，可通过内联批注、直接文字编辑和 Claude 自动生成的调整滑块来精细调整布局/颜色/间距
- **设计系统支持**：Claude 可以读取团队代码库和设计文件，构建并维护定制设计系统，保持品牌一致性
- **导出互通**：支持导出 PDF/PPTX/独立 HTML，可直接发送到 Canva 继续编辑，或通过 Claude Code 生成"交付包"
- **可用性**：Pro/Max/Team/Enterprise 订阅用户可通过 [claude.ai/design](https://claude.ai/design) 访问（研究预览阶段）

> 补充来源：[VentureBeat](https://venturebeat.com/technology/anthropic-just-launched-claude-design-an-ai-tool-that-turns-prompts-into-prototypes-and-challenges-figma)、[TechCrunch](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/)

---

## 2. 模型发布与更新

### Meta Muse Spark — Meta 超级智能实验室首款旗舰模型

**发布时间**：2026-04-08  
**详情**：https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/  
**技术博客**：https://ai.meta.com/blog/introducing-muse-spark-msl/

Meta Superintelligence Labs (MSL) 发布首款 **闭源** 旗舰模型 Muse Spark（内部代号 "Avocado"），标志着 Meta 从 Llama 开源路线向闭源前沿模型的战略转变：

- **原生多模态推理**：支持工具调用、视觉思维链和多 Agent 编排
- **Contemplating Mode**：编排多个 Agent 并行推理来处理科学/数学/健康等复杂问题
- **双模式**：Instant（快速响应）和 Thinking（深度推理）
- **部署范围**：已在 Meta AI 应用和 meta.ai 上线，即将覆盖 WhatsApp/Instagram/Facebook/Messenger/智能眼镜
- **开发者 API**：面向精选合作伙伴的私有预览阶段

在 Arena.ai 排行榜上，Muse Spark 在 Text Arena 中排名第 5（Elo 1496），表现强劲。

### OpenAI GPT-5.4-Cyber — 面向防御性网络安全的专用模型

**发布时间**：2026-04-14  
**详情**：https://openai.com/index/scaling-trusted-access-for-cyber-defense/

OpenAI 基于 GPT-5.4 fine-tune 出防御安全专用变体：
- 具备二进制逆向工程能力，可分析编译后的软件以查找漏洞和恶意软件
- "Cyber-permissive" 设计降低了安全研究场景的拒绝率
- 仅通过 **Trusted Access for Cyber (TAC)** 认证计划授权使用，需身份验证

> 补充来源：[Forbes](https://www.forbes.com/sites/ronschmelzer/2026/04/16/openais-new-gpt-54-cyber-raises-the-stakes-for-ai-and-security/)、[Reuters](https://www.reuters.com/technology/openai-unveils-gpt-54-cyber-week-after-rivals-announcement-ai-model-2026-04-14/)

### OpenAI GPT-Rosalind — 生命科学研究专用模型

**发布时间**：2026-04-16  
**详情**：https://openai.com/index/introducing-gpt-rosalind/

前沿推理模型，专为药物发现、基因组学和蛋白质工程设计：
- 面向经认证的企业客户提供研究预览
- 新增 Codex 研究插件，可连接 50+ 科学数据库和工具

### Google Gemini Mac 原生应用

**发布时间**：2026-04-15  
**详情**：https://www.theverge.com/tech/912638/google-gemini-mac-app

Google 推出 macOS 原生 Gemini 应用，无需切换窗口即可与 AI 助手交互：
- `Option + Space` 呼出浮动聊天气泡，`Option + Shift + Space` 打开完整界面
- 可共享当前窗口为上下文，上传文件/照片/文档
- 支持图片/视频/音乐生成，历史会话跨设备同步
- 需 macOS 15 (Sequoia) + Apple Silicon
- 从 [gemini.google/mac](https://gemini.google/mac/) 下载 `.dmg` 安装

### 开源模型动态

- **Gemma 4 31B**（Google）：支持 256K 上下文，能力可与 Qwen 3.5 397B 相当。HyperAI 已上线一键部署教程。详见：https://hyper.ai/en/news/50253
- **Cohere 开源转录模型**：快速准确的语音转录。详见：https://hyper.ai/en/news/50398
- **Mistral Voxtral-4B-TTS-2603**：开源语音模型，仅需 3 秒音频即可实现声音克隆。详见：https://hyper.ai/en/news/50240
- **OmniVoice 零样本 TTS**：几秒参考音频克隆数百种语言。详见：https://hyper.ai/en/news/50671

---

## 3. AI Agent 基础设施

### OpenAI Agents SDK 重大更新

**详情**：https://openai.com/index/the-next-evolution-of-the-agents-sdk/

面向企业级 Agent 开发的核心升级：
- **原生沙箱执行**：Agent 可在隔离受控环境运行（支持 Cloudflare/E2B/Modal 等供应商）
- **Model-Native Harness**：新编排层对齐 GPT-5.4 等前沿模型，支持可配置记忆、沙箱感知编排和类 Codex 文件系统工具
- **Manifest 抽象**：标准化定义 Agent 工作区，支持从 AWS S3/GCS/Azure Blob/Cloudflare R2 挂载数据
- 当前 Python 可用，TypeScript 和 "code mode" 即将推出

### Cloudflare Agent Cloud & Project Think

**详情**：https://blog.cloudflare.com/project-think/

Cloudflare 在 "Agents Week" 推出的全栈 Agent 基础设施：
- **Project Think**：基于 Actor 模型（Durable Objects），赋予 Agent 身份和持久状态。支持子 Agent、持久会话（树状对话历史含分支搜索）和沙箱代码执行
- **Dynamic Workers**：基于 isolate 的运行时，比传统容器更低延迟和成本地执行 AI 生成代码
- **Artifacts**：Git 兼容的存储原语，大规模管理代码和数据
- **Sandboxes（GA）**：持久隔离 Linux 环境，提供 shell/文件系统/后台进程
- 统一 AI 平台集成 OpenAI 模型（GPT-5.4/Codex）+ 开源模型

> 补充来源：[Cloudflare 新闻稿](https://www.cloudflare.com/press/press-releases/2026/cloudflare-expands-its-agent-cloud-to-power-the-next-generation-of-agents/)

### Atlassian Confluence AI 可视化工具与第三方 Agent

**详情**：https://techcrunch.com/2026/04/08/atlassian-confluence-visual-ai-tools-agents/

- **Remix**（公测）：将 Confluence 数据转化为图表和可视化资产，自动推荐最佳格式
- 三个第三方 Agent 通过 MCP 运行于 Confluence：连接 Lovable（创意→原型）、Replit（技术文档→starter app）、Gamma（构建演示文稿）

---

## 4. Cursor Changelog（4 月更新汇总）

> 来源：https://cursor.com/changelog

### Cursor 3.1（Apr 13, 2026）

**核心新功能**：

- **Canvas 交互画布**（Apr 15）：Cursor 现在可以创建交互式 canvas 响应，包含仪表板和自定义界面——表格、图表、diagrams 等第一方组件以及 diff/todo 列表等现有组件。在 Agents Window 中，canvas 是持久化的侧面板制品
- **分块布局 (Tiled Layout)**：将当前视图拆分为多窗格，并行运行和管理多个 Agent，比较输出无需频繁切换标签
- **升级的语音输入**：批量 STT 带来更高质量语音转文字，`Ctrl+M` 长按说话，新增波形/计时器/取消确认控件
- **分支选择优化**：空状态下可先搜索和选择分支再启动 Cloud Agent，减少误操作
- **Diff 到文件导航**：直接从 diff 跳转到文件精确行，配合 Tab/Go to Definition 等编辑器全功能
- **文件搜索过滤器**："Search in Files" 支持 include/exclude 过滤

**性能改进**：
- 大型编辑流式传输丢帧减少约 87%
- 长对话滚动不再卡顿
- 跟进消息回车发送从超过 1 秒延迟变为即时
- 限制本地 diff 拉取以减少 CPU/网络峰值

### Bugbot 更新（Apr 8, 2026）

- **Bugbot 自学习规则**：从 PR 反馈中自动学习并生成规则，信号积累后自动启用，无用规则自动禁用。管理入口：[Bugbot Dashboard](https://cursor.com/dashboard/bugbot/repository-rules)
- **Bugbot MCP 支持**：Teams/Enterprise 可为 Bugbot 添加 MCP 服务器作为代码审查上下文
- **解决率达 78%**
- **Fix All**：一键批量应用多个 Bugbot 修复
- Autofix 仅在发现足够重要时运行，且只使用相关规则以减少噪声

### Cursor 3.0（Apr 2, 2026）

- **Agents Window**：全新界面，跨 repo/环境并行运行多个 Agent（本地/worktrees/云端/远程 SSH）
- **Design Mode**：在 Agents Window 中直接标注和定位浏览器 UI 元素
- **`/worktree` 命令**：创建独立 git worktree 隔离变更
- **`/best-of-n` 命令**：跨多模型并行运行同一任务各自 worktree 后比较结果
- **Self-hosted Cloud Agents**（Mar 25）：代码和工具执行完全在自己的网络中，详见 https://cursor.com/blog/self-hosted-cloud-agents

---

## 5. 模型 Coding 能力榜单与费率

### SWE-Bench Verified 排行（Agentic Coding）

> 来源：https://vellum.ai/best-llm-for-coding（更新于 2026-03-23）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Opus 4.7** | **87.6%** |
| 2 | Claude Sonnet 4.5 | 82.0% |
| 3 | Claude Opus 4.5 | 80.9% |
| 4 | Claude Opus 4.6 | 80.8% |
| 5 | GPT 5.2 | 80.0% |
| 6 | Claude Sonnet 4.6 | 79.6% |
| 7 | Gemini 3 Pro | 76.2% |
| 8 | GPT 5.1 | 76.3% |
| 9 | GPT-5 | 74.9% |
| 10 | Claude Opus 4.1 | 74.5% |

### LiveCodeBench 排行

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | **83.1%** |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

### Arena.ai Code Arena 排行（Apr 17, 2026 快照）

> 来源：https://arena.ai/leaderboard/code  
> 基于 239,842 次投票，61 个模型

| 排名 | 模型 | Elo 分数 | 费率 (Input/Output per M tokens) |
|------|------|----------|------|
| 1 | **Claude Opus 4.7 (thinking)** | **1583** | $5 / $25 |
| 2 | Claude Opus 4.6 (thinking) | 1549 | $5 / $25 |
| 3 | Claude Opus 4.7 | 1546 | $5 / $25 |
| 4 | Z.ai (MIT) | 1538 | $0.95 / $3.15 |
| 5 | Claude Sonnet 4.6 | 1525 | $3 / $15 |
| 6 | Claude Opus 4.6 | 1491 | $5 / $25 |
| 7 | Claude Opus 4.5 (thinking) | 1468 | $5 / $25 |
| 8 | GPT-5.4 | 1457 | $2.50 / $15 |
| 9 | Alibaba (Proprietary) | 1456 | $0.33 / $1.95 |
| 10 | Gemini 3 Pro | 1455 | $2 / $12 |

### 主流模型费率对比

> 来源：https://vellum.ai/best-llm-for-coding

| 模型 | Context Window | Input $/M | Output $/M | 速度 (t/s) | 延迟 |
|------|-------|-----------|------------|------|------|
| Claude Opus 4.7 | 1,000,000 | $5 | $25 | — | — |
| Claude Opus 4.6 | 200,000 | $5 | $25 | 67 | 1.6s |
| Claude Sonnet 4.6 | 200,000 | $3 | $15 | 55 | 0.73s |
| GPT-5.3 Codex | 400,000 | $1.75 | $14 | 50 | 0.003s |
| GPT 5.2 | 400,000 | $1.50 | $14 | 92 | 0.6s |
| Gemini 3 Pro | 10,000,000 | $2 | $12 | 128 | 30.3s |
| Claude Sonnet 4.5 | 200,000 | $3 | $15 | 69 | 31s |
| Kimi K2 Thinking | 256,000 | $0.60 | $2.50 | 79 | 25.3s |
| OpenAI o3-mini | 200,000 | $1.10 | $4.40 | 214 | 14s |
| DeepSeek-R1 | 128,000 | $0.55 | $2.19 | 24 | 4s |
| DeepSeek V3 0324 | 128,000 | $0.27 | $1.10 | 33 | 4s |
| Llama 4 Scout | 10,000,000 | $0.11 | $0.34 | 2,600 | 0.33s |

**要点**：
- Anthropic 在 SWE-Bench 和 Arena Code 排行榜上全面领先，Opus 4.7 分别以 87.6%（SWE-Bench）和 1583 Elo（Arena Code）占据榜首
- Kimi K2 Thinking 在 LiveCodeBench 上表现出色（83.1%），且价格极具竞争力
- DeepSeek 系列和 Llama 4 Scout 在成本效益方面依然突出

---

## 6. 开发工具与开源项目

### Canva AI 2.0 平台预览

**详情**：https://www.theverge.com/tech/913068/canva-ai-2-update-prompt-based-editing-availability

Canva 推出 AI 2.0 研究预览，将 prompt 驱动的设计和编辑整合到统一工作流中。

### Opera 浏览器整合 Claude 和 ChatGPT

**详情**：https://blogs.opera.com/news/2026/04/opera-new-browser-connector-brings-claude-and-chatgpt-into-the-browser/

Opera 发布 Browser Connector，通过 MCP 支持将 ChatGPT 和 Claude 直接集成到浏览中。

### Perplexity Personal Computer for Mac

**详情**：https://www.perplexity.ai/hub/blog/personal-computer-is-here

Mac 端应用，协调本地文件、应用和 Web 工作流于统一界面。

### Google Chrome Skills

**详情**：https://blog.google/products-and-platforms/products/chrome/skills-in-chrome/

Chrome 新增 Skills 功能，用户可保存 Gemini AI prompt 并一键运行。

### Runsight — 开源 Agent 工作流引擎

自托管、YAML-first 工作流引擎，将 Agent 流水线设计为 Git-native 文件。支持预算上限控制和回归测试。免费。

### dots.mocr — 开源 OCR 多模态文档解析工具

**详情**：https://hyper.ai/en/news/50104

华中科技大学与小红书 Hi Lab 联合开源，突破传统 OCR 限制，实现文本/图表/表格统一结构化处理，支持 SVG 代码转换。

### DeepTutor — 多 Agent 协作学习助手

**详情**：https://hyper.ai/en/news/50558

港大团队开源的个人学习助手，通过多 Agent 协作覆盖理解、推理和生成的交互式学习。

---

## 7. AI 安全与治理

### Anthropic Project Glasswing — 关键软件安全计划

**详情**：https://www.anthropic.com/glasswing

Anthropic 联合 AWS、Apple、Cisco、CrowdStrike、Google、JPMorganChase、Microsoft、NVIDIA 等合作伙伴，使用未公开发布的 Claude Mythos Preview 模型保护关键软件：

- Mythos Preview 已发现 OpenBSD 中 27 年的漏洞和 FFmpeg 中 16 年的缺陷（自动化测试未能发现的）
- Anthropic 不打算公开发布 Mythos Preview，而是利用它开发安全措施
- Opus 4.7 是第一个应用这些安全措施的模型，其网络安全能力被有意差异化降低
- 安全研究人员可通过 [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude) 申请合法使用权限

### OpenAI "Intelligence Age" 政策建议

**详情**：https://openai.com/index/industrial-policy-for-the-intelligence-age/（引用自 FutureTools / WIRED）

OpenAI 发布政策文件 "Industrial Policy for the Intelligence Age"，提案包括：
- 公共财富基金，让公民分享 AI 经济增长收益
- 鼓励四天工作制试验（在产出不下降的前提下）
- 主动测量 AI 对工资和失业的影响，触发阈值后自动增加失业救济/培训
- 加速电网建设以支持 AI 基础设施

### AI Agent 两小时攻破 McKinsey 聊天机器人

> 来源：Global AI Community Weekly #141

安全初创公司 CodeWall 的红队实验中，自主 AI Agent 在两小时内获取了 McKinsey 内部聊天机器人的完整读写权限，暴露了数千万条聊天日志和数十万份敏感文件。测试为白帽且已修复。

---

## 8. AI for Science 论文精选

### MIT DRiffusion — 扩散模型采样延迟瓶颈突破

**详情**：https://hyper.ai/en/news/50209

MIT 提出 DRiffusion 草稿-精炼扩散模型，结合系统级和数学方法，在不牺牲生成质量的情况下实现 1.4-3.7× 推理加速。

### Cornell EMSeek — 多 Agent 电子显微镜图像分析平台

**详情**：https://hyper.ai/en/news/50298

模块化多 Agent 平台，可在 2-5 分钟内将电子显微镜图像转化为材料科学洞察（传统专家工作流约需 50 倍时间）。

### AI 设计小分子结合蛋白

**详情**：https://hyper.ai/en/news/50599

韩国 KAIST 团队使用深度学习从零设计小分子结合蛋白，开发出能选择性识别压力激素（皮质醇）的 AI 生物传感器。

### MIT DefectNet — 半导体缺陷预测

**详情**：https://hyper.ai/en/news/50122

基于 2,000 种半导体材料模拟光谱数据训练的机器学习模型，可直接从振动光谱预测 6 种共存替位缺陷的化学类型和浓度。

### Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

**详情**：https://hyper.ai/en/news/50172

开源推理模型教程，平衡高质量输出和低门槛部署。HyperAI 已上线一键部署。

---

## 9. 行业动态速览

| 事件 | 来源 |
|------|------|
| OpenAI 内部备忘录曝光：CRO 部署平台战略对抗 Anthropic，指控其虚增 ~$8B 营收 | [The Verge](https://www.theverge.com/ai-artificial-intelligence/911118/openai-memo-cro-ai-competition-anthropic) |
| Meta 正在构建 Mark Zuckerberg 的 AI 分身，用于员工沟通 | [The Guardian](https://www.theguardian.com/technology/2026/apr/13/meta-ai-mark-zuckerberg-staff-talk-to-the-boss) |
| Vibe Coding 效应：Apple App Store 新应用数量同比激增 84% | [The Information](https://www.theinformation.com/articles/vibe-coding-effect-apples-app-store-saw-84-jump-new-apps-quarter) |
| AI 初创 Factory 估值达 $1.5B，定位对标 OpenAI/Anthropic/Cursor | [WSJ](https://www.wsj.com/tech/ai/an-investor-dared-him-to-quit-school-now-hes-building-a-1-5-billion-ai-startup-d8663e72) |
| OpenAI 推出 $100/月 ChatGPT Pro 计划，显著提高 Codex 使用配额 | [OpenAI via X](https://x.com/OpenAI/status/2042295688323875316) |
| NVIDIA 推出 Ising 开放模型，加速量子计算机校准和纠错 | [NVIDIA](https://nvidianews.nvidia.com/news/nvidia-launches-ising-the-worlds-first-open-ai-models-to-accelerate-the-path-to-useful-quantum-computers) |
| Google Gemini 应用增加 notebook 功能，与 NotebookLM 同步 | [Google Blog](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/) |
| Anthropic 与 Google/Broadcom 扩大合作，部署多 GW 级下一代算力 | [Anthropic](https://www.anthropic.com/news/claude-opus-4-7) |
| Claude Cowork 推出企业级控制、使用分析和 Zoom 集成 | [claude.com/blog](https://claude.com/blog/cowork-for-enterprise) |
| Perplexity 深化 Plaid 集成，用户可连接银行账户/信用卡/贷款 | [Perplexity](https://www.perplexity.ai/hub/blog/plaid-integration-provides-full-view-of-personal-finances) |
| HappyHorse-1.0 视频生成模型匿名发布，迅速登顶多项排行 | [FutureTools / X](https://x.com/venturetwins/status/2041554747086553093) |
| Boston Dynamics Spot 机器人演示使用 Google Gemini Robotics-ER 1.5 自主清洁 | [Boston Dynamics](https://bostondynamics.com/blog/tools-for-your-to-do-list-with-spot-and-gemini-robotics/) |
| Thunderbolt — 开源自托管 AI 客户端发布，内置 Haystack 集成 | [thunderbolt.io](https://www.thunderbolt.io/announcing-thunderbolt) |

---

## 编辑说明

- 本周报信息来源包括：[AI-Weekly.ai](https://ai-weekly.ai/category/newsletter/)、[Global AI Community Weekly](https://globalai.community/weekly/141/)、[Future Tools](https://futuretools.beehiiv.com/)、[HyperAI](https://hyper.ai/en/news)、[Cursor Changelog](https://cursor.com/changelog)、[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)、[Arena.ai](https://arena.ai/leaderboard)、[Anthropic](https://www.anthropic.com/)
- 同一事件多来源重复报道已合并为单条主条目，补充来源以链接形式列出
- 所有 URL 均为原始新闻/公告来源，非聚合站链接
- 周报编辑日期：2026-04-18
