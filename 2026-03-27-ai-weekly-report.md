# AI 技术周报 | 2026.03.21 – 2026.03.27

> 面向研发人员的 AI 领域一周要闻。约 20 分钟阅读。

---

## 目录

- [一、大模型与研究进展](#一大模型与研究进展)
- [二、AI Agent 与开发工具](#二ai-agent-与开发工具)
- [三、Cursor Changelog（本周更新）](#三cursor-changelog本周更新)
- [四、模型 Coding 能力榜单与费率](#四模型-coding-能力榜单与费率)
- [五、AI 安全、治理与法律](#五ai-安全治理与法律)
- [六、行业动态与基础设施](#六行业动态与基础设施)
- [七、值得关注的开源与社区](#七值得关注的开源与社区)

---

## 一、大模型与研究进展

### 1. Cursor 发布 Composer 2 —— 基于 Kimi 2.5 微调的编程模型

Cursor 本周发布了 Composer 2，宣称具备"前沿级编程智能"。但用户很快发现其底层基于月之暗面（Moonshot AI）的开源模型 Kimi 2.5，引发透明度争议。Cursor VP Lee Robinson 回应称仅约 1/4 算力来自 Kimi，其余为 Cursor 自有训练。Moonshot 确认这是授权商业合作。Cursor 联合创始人 Aman Sanger 承认"没有在博客中提及 Kimi 底座是一个失误"。

- 标准版定价：$0.50/M input tokens, $2.50/M output tokens
- Fast 版（默认）：$1.50/M input tokens, $7.50/M output tokens
- 在 Terminal-Bench 2.0 等基准测试中表现突出

> 🔗 [Cursor 官方公告](https://cursor.com/blog/composer-2) | [TechCrunch 报道](https://techcrunch.com/2026/03/22/cursor-admits-its-new-coding-model-was-built-on-top-of-moonshot-ais-kimi/)

### 2. OpenAI 推出 GPT-5.4 Mini 与 Nano —— 大模型的"实习生"

OpenAI 发布 GPT-5.4 Mini 和 Nano，定位为大模型的子代理（subagent），以更低成本和更高速度执行任务。设计理念类似项目管理中的分层委派，大模型负责规划，Mini/Nano 负责执行。

> 🔗 [TheNeuronDaily 报道](https://theneurondaily.com/)

### 3. Google AI Studio 大升级 —— 全栈 Vibe Coding 体验

Google AI Studio 引入 Antigravity 编程 Agent，支持从 Prompt 到功能性应用的全流程生成。新增数据库集成、多人协作、持久化 Session 等功能，可快速从创意到生产级部署。

> 🔗 [Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-ai-studio-full-stack/)

### 4. Google 发布 Stitch —— "Vibe Design" AI 原生设计画布

Stitch 从设计工具进化为 AI 原生设计画布：用自然语言描述需求即可生成高保真 UI，支持语音交互、实时设计评审、即时原型预览。新增 DESIGN.md 导出功能，方便与代码工具联动。

> 🔗 [Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)

### 5. Microsoft 发布 MAI-Image-2 文生图模型

MAI-Image-2 跻身全球文生图前三，在照片真实感和图内文字生成方面有显著提升，面向创意工作者减少后期制作时间。

> 🔗 [Microsoft AI 公告](https://microsoft.ai/news/introducing-MAI-Image-2)

### 6. NVIDIA GTC 2026 亮点：Nemotron 3 Super、NemoClaw、DLSS 5

NVIDIA 在 GTC 2026 上密集发布：

- **Nemotron 3 Super**：采用 MoE 架构，120B 参数（激活 12B），大幅提升多 Agent 系统的 token 效率
- **NemoClaw**：基于 OpenClaw 构建的企业级 AI Agent 平台，内置安全与隐私特性（Alpha 阶段）
- **DLSS 5**：今秋发布，使用生成式 AI 实现实时神经渲染
- **Space-1**：Vera Rubin 模块，AI 算力是 H100 的 25 倍，面向轨道数据中心
- Jensen Huang预测 AI 芯片需求到 2027 年将达 $1 万亿

> 🔗 [TechCrunch - NemoClaw](https://techcrunch.com/2026/03/16/nvidias-version-of-openclaw-could-solve-its-biggest-problem-security/) | [GTC 2026 Highlights](https://deeperinsights.com/ai-blog/nvidia-gtc-2026-highlights/)

### 7. Mistral AI 发布 Forge —— 企业专属模型构建平台

Forge 允许企业基于自有数据和内部准则构建定制 AI 模型，将机构知识融入 AI，提升合规性和运营对齐度。

> 🔗 [Mistral AI 公告](https://mistral.ai/news/forge)

### 8. Midjourney V8 Alpha 开放测试

Midjourney V8 Alpha 带来新的风格化设置、HD 模式和 Style Creator 工具。据测试反馈，在图像生成质量和控制精度上有明显进步。

> 🔗 [Midjourney V8 Alpha](https://alpha.midjourney.com/updates/v8-alpha)

### 9. Google 发布 TurboQuant —— LLM 极端压缩新方案

Google Research 发布 TurboQuant，可对 LLM 和向量搜索模型进行极端压缩，性能损失极小。对部署资源受限场景（移动端、边缘计算）有重要实用价值。

> 🔗 [Google Research 博客](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/)

### 10. Google 发布 Lyria 3 Pro —— AI 音乐生成

Lyria 3 Pro 支持生成最长 3 分钟的音乐（前代仅 30 秒），理解歌曲结构（前奏/主歌/副歌/桥段），可通过 Gemini API、Vertex AI 和 AI Studio 使用。所有音轨使用 SynthID 水印。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/25/google-launches-lyria-3-pro-music-generation-model/)

### 11. Runway 宣布实时视频生成突破

Runway 在 Vera Rubin 上训练了新的实时视频生成模型，可生成 HD 视频。

> 🔗 [Runway 公告](https://x.com/runwayml/)

---

## 二、AI Agent 与开发工具

### 1. Claude Cowork + Computer Use：让 Claude 在你的电脑上操作

Anthropic 推出 Claude Cowork 和 Claude Code 的新功能——Claude 可通过点击方式在用户电脑上执行任务。新增 Dispatch 功能支持远程委派任务，并内置安全防护。Projects 功能也已在 Cowork 中可用，支持文件和上下文集中管理。

> 🔗 [Anthropic Claude 公告](https://claude.ai/) | [Dispatch 研究预览](https://x.com/felixrieseberg/status/2034005731457044577)

### 2. OpenAI 内部编程 Agent 对齐监控系统

OpenAI 公开了其内部编程 Agent 的低延迟监控系统，利用 GPT-5.4 Thinking 实时检测和研究 Agent 的不对齐行为。系统审查交互以识别潜在风险，并持续改进对齐策略。

> 🔗 [OpenAI 官方博客](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)

### 3. OpenAI 收购 Astral，增强 Codex 平台

OpenAI 宣布收购 Astral，旨在提升其 Codex 平台的 Python 开发体验，使 AI 系统能更无缝地嵌入开发者工作流。

> 🔗 [OpenAI 公告](https://openai.com/index/openai-to-acquire-astral/)

### 4. OpenAI Codex 向大学生开放 $100 额度

OpenAI 为美国和加拿大的认证大学生提供 $100 Codex 额度，支持将创意转化为交互式学习工具、社区平台等软件。

> 🔗 [OpenAI Codex 公告](https://chatgpt.com/)

### 5. CodeRabbit Plan：编码前先对齐意图

CodeRabbit 推出 Plan 功能，将模糊想法转化为清晰的、上下文感知的 Prompt，减少 Agent 编码中的返工和误解。

> 🔗 [CodeRabbit 公告](https://www.coderabbit.ai/blog/meet-coderabbit-plan-better-plans-faster-deployments-less-rework)

### 6. Microsoft Agent Framework：Python SDK 新增代码技能与脚本执行

Microsoft Agent Framework 更新了 Agent Skills 的 Python SDK，支持完全以代码定义技能、脚本执行和审批流程。

> 🔗 [Microsoft DevBlogs](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

### 7. Ai2 发布 MolmoWeb：开源 Web 浏览 Agent

Allen AI (Ai2) 发布 MolmoWeb，基于数千个人类浏览任务训练的开权重 Web Agent，可自主完成网页操作任务。

> 🔗 [VentureBeat 报道](https://venturebeat.com/data/ai2-releases-molmoweb-an-open-weight-visual-web-agent-with-30k-human-task)

### 8. Perplexity 推出 Health 模块

Perplexity Health 整合多平台个人健康数据，提供个性化健康信息检索，数据加密且用户可控。

> 🔗 [Perplexity Health](https://perplexity.ai/)

### 9. Adobe Firefly Custom Models 公测

Adobe 推出 Firefly Custom Models，允许创作者和品牌使用自有素材训练 AI 图像生成器，确保生成内容在风格和美学上保持一致。

> 🔗 [The Verge 报道](https://www.theverge.com/2026/03/19/adobe-firefly-custom-models/)

### 10. Lovable 拓展到应用构建之外

Lovable 平台新增文件分析、文档生成、图像与视频创建等能力，不再仅限于应用开发。

> 🔗 [Lovable 博客](https://lovable.dev/blog/go-beyond-building-full-stack-apps-with-lovable)

---

## 三、Cursor Changelog（本周更新）

### Mar 25 — Self-Hosted Cloud Agents

Cursor 支持自托管云 Agent：代码、构建产物和密钥全部保留在用户自有网络中，Agent 在本地基础设施上执行工具调用。提供与 Cursor 托管 Agent 相同的能力：隔离 VM、完整开发环境、多模型编排、插件等。

> 🔗 [Cursor Changelog](https://cursor.com/changelog/03-25-26) | [公告博客](https://cursor.com/blog/self-hosted-cloud-agents)

### Mar 19 — Composer 2 发布

前沿级编程性能，在挑战性编码任务上表现强劲（详见上文第一节）。

> 🔗 [Cursor Changelog](https://cursor.com/changelog/composer-2) | [CursorBench](https://cursor.com/blog/cursorbench)

### Mar 11 — 30+ 新插件上线

新增来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等伙伴的 30+ 插件。大部分包含 MCP，可供 Cloud Agent 在手动或自动触发时使用。

> 🔗 [Cursor Changelog](https://cursor.com/changelog/03-11-26) | [插件市场](https://cursor.com/marketplace)

### Mar 5 — Automations（自动化 Agent）

支持基于触发器和自定义指令构建 always-on Agent。支持定时任务或来自 Slack、Linear、GitHub、PagerDuty、Webhook 的事件触发。Agent 在云沙箱中运行，可配置 MCP 和模型，并具备跨运行的记忆工具。

> 🔗 [Cursor Changelog](https://cursor.com/changelog/03-05-26) | [Automations 文档](https://cursor.com/docs/cloud-agent/automations)

### Mar 4 — JetBrains IDE 支持（ACP）

Cursor 通过 Agent Client Protocol (ACP) 登陆 IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE。开发者可在 JetBrains 中使用 OpenAI、Anthropic、Google、Cursor 等前沿模型进行 Agent 驱动开发。

> 🔗 [Cursor Changelog](https://cursor.com/changelog/03-04-26) | [公告博客](https://cursor.com/blog/jetbrains-acp)

---

## 四、模型 Coding 能力榜单与费率

> 数据来源：[Vellum Coding LLM Leaderboard](https://vellum.ai/best-llm-for-coding)（更新于 2026.02.24）+ [Arena.ai Leaderboard](https://arena.ai/leaderboard)

### Coding 基准测试 Top 排名

#### LiveCodeBench（实时竞赛编程题）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Kimi K2 Thinking** | 83.1% |
| 2 | Gemini 3 Pro | 79.7% |
| 3 | Grok 3 [Beta] | 79.4% |
| 4 | Claude Opus 4.6 | 76.0% |
| 5 | OpenAI o3-mini | 74.1% |

#### SWE-Bench Verified（真实 GitHub Issue 端到端修复）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Sonnet 4.5** | 82.0% |
| 2 | Claude Opus 4.5 | 80.9% |
| 3 | Claude Opus 4.6 | 80.8% |
| 4 | GPT 5.2 | 80.0% |
| 5 | Claude Sonnet 4.6 | 79.6% |

#### BFCL（工具调用 / Function Calling）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **GPT-4.5** | 69.9% |
| 2 | OpenAI o3-mini | 65.1% |
| 3 | Qwen2.5-VL-32B | 62.8% |
| 4 | Gemma 3 27b | 59.1% |
| 5 | DeepSeek V3 0324 | 58.5% |

### Arena.ai 人类偏好排名（Code 类目）

| 排名 | 模型 | ELO |
|------|------|-----|
| 1 | **Claude Opus 4.6** | 1549 |
| 2 | Claude Opus 4.6 (Thinking) | 1545 |
| 3 | Claude Sonnet 4.6 | 1523 |
| 4 | Claude Opus 4.5 (Thinking) | 1491 |
| 5 | Claude Opus 4.5 | 1465 |
| 6 | GPT-5.4-high (Codex) | 1457 |
| 7 | Gemini 3.1 Pro Preview | 1455 |
| 8 | GLM-5 | 1445 |
| 9 | GLM-4.7 | 1439 |
| 10 | Gemini 3 Pro | 1438 |

### 主要编程模型费率对比

| 模型 | 上下文窗口 | Input $/M tokens | Output $/M tokens | 速度 (t/s) |
|------|-----------|-------------------|---------------------|------------|
| **Claude Opus 4.6** | 200K | $5 | $25 | 67 |
| **Claude Sonnet 4.6** | 200K | $3 | $15 | 55 |
| **GPT-5.3 Codex** | 400K | $1.75 | $14 | 50 |
| **GPT 5.2** | 400K | $1.50 | $14 | 92 |
| **Gemini 3 Pro** | 10M | $2 | $12 | 128 |
| **Kimi K2 Thinking** | 256K | $0.60 | $2.50 | 79 |
| **OpenAI o3-mini** | 200K | $1.10 | $4.40 | 214 |
| **DeepSeek-R1** | 128K | $0.55 | $2.19 | 24 |
| **DeepSeek V3 0324** | 128K | $0.27 | $1.10 | 33 |
| **Claude Sonnet 4.5** | 200K | $3 | $15 | 69 |
| **Cursor Composer 2 (Standard)** | — | $0.50 | $2.50 | — |
| **Cursor Composer 2 (Fast)** | — | $1.50 | $7.50 | — |

> 💡 **要点**：Anthropic Claude 系列在 SWE-Bench 和 Arena Code 两个维度均保持领先；Kimi K2 Thinking 以 83.1% 高居 LiveCodeBench 榜首但 SWE-Bench 仅 71.3%；性价比方面 DeepSeek V3 和 Kimi K2 Thinking 最具优势。

---

## 五、AI 安全、治理与法律

### 1. Anthropic 在 Cisco LLM 安全榜单中占据 Top 10 中的 8 席

Cisco 发布 LLM Security Leaderboard，评估模型抗对抗攻击能力。Anthropic 包揽前 10 中的 8 席，Claude Opus 4.5 位居第一。

> 🔗 [TheDeepView 报道](https://thedeepview.com/)

### 2. 五角大楼 vs Anthropic：国家安全风险之争

美国国防部将 Anthropic 列为"不可接受的国家安全风险"，称担心 Anthropic 可能在作战行动中"试图禁用其技术或预防性改变模型行为"。争议源于 Anthropic 拒绝让 AI 用于大规模监控美国人或致命武器瞄准决策。科技巨头 OpenAI、Google、Microsoft 员工已提交支持 Anthropic 的法庭陈述。

**最新进展**：Anthropic 本周赢得法院初步禁令，暂时阻止 DOD 执行其供应链风险认定。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/18/dod-says-anthropics-red-lines-make-it-an-unacceptable-risk-to-national-security/) | [WSJ - 禁令获批](https://www.wsj.com/politics/policy/anthropic-wins-injunction-in-court-battle-with-trump-administration-4cc93351)

### 3. 白宫发布 AI 政策框架

白宫发布首个国家级 AI 政策框架，强调联邦层面监管 AI 并优先于各州法律。框架涵盖儿童安全、版权、劳动力培训，提出监管沙箱供行业试验。州议员反对意见：此举保护了大科技公司免受问责。

> 🔗 [Politico 报道](https://www.whitehouse.gov/)

### 4. 《大英百科全书》和《韦氏词典》起诉 OpenAI

Encyclopedia Britannica（拥有 Merriam-Webster）起诉 OpenAI"大规模版权侵权"，指控 OpenAI 未经授权抓取近 10 万篇文章用于训练，且 ChatGPT 输出中包含逐字复制和错误归因。此前 Anthropic 在类似案件中虽被认定训练使用属"变革性使用"，但因非法下载数百万本书而被判赔 $15 亿。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/16/merriam-webster-openai-encyclopedia-brittanica-lawsuit/)

### 5. Anthropic 内部 CMS 泄漏

据 Fortune 报道，Anthropic 内部 CMS 泄漏暴露了未发布模型的细节和 CEO 活动计划，引发安全关注。

> 🔗 [Fortune 报道](https://fortune.com/2026/03/26/anthropic-leaked-unreleased-model-exclusive-event-security-issues-cybersecurity-unsecured-data-store/)

---

## 六、行业动态与基础设施

### 1. OpenAI 关闭 Sora 社交应用

OpenAI 宣布关闭基于 AI 视频生成器的社交应用 Sora。该应用因审核不力导致 deepfake 泛滥（包括未授权的名人视频和版权角色），Disney 也因此退出 $10 亿投资。Sora 下载量从高峰的 330 万/月降至 110 万/月，累计应用内购买仅约 $210 万。底层 Sora 2 模型仍在 ChatGPT 付费版可用。

> 🔗 [OpenAI 公告 (X)](https://x.com/soraofficialapp/status/2036532795984715896) | [Hollywood Reporter](https://www.hollywoodreporter.com/business/digital/openai-shutting-down-sora-ai-video-app-1236546187/)

### 2. Cloudflare CEO：AI Bot 流量 2027 年将超人类流量

Cloudflare CEO Matthew Prince 预测，AI Agent 产生的 bot 流量将在 2027 年前超过人类流量。过去互联网仅约 20% 是 bot 流量；AI Agent 购物等场景下，一个任务可能访问 5000 个网站（人类仅 5 个），量级将呈爆发式增长。

> 🔗 [TechCrunch 报道](https://techcrunch.com/2026/03/19/online-bot-traffic-will-exceed-human-traffic-by-2027-cloudflare-ceo-says/)

### 3. Musk 宣布在 Austin 建造 Terafab 芯片工厂

Elon Musk 宣布将由 Tesla 和 SpaceX 联合运营"Terafab"芯片制造厂，目标为机器人、AI 和太空数据中心大规模生产芯片。目标算力：地面 200 GW、太空 1 TW。目前没有时间表，且 Musk "没有半导体生产背景，但有过度承诺的历史"。

> 🔗 [The Verge 报道](https://www.theverge.com/ai-artificial-intelligence/898722/musk-terafab-chip-plant)

### 4. Meta 与 Nebius 签署 $270 亿基础设施协议

Meta 与荷兰 AI 云计算公司 Nebius 签署长期协议，5 年内最高支出 $270 亿用于 AI 基础设施。此前 Nebius 已与 Microsoft 达成 $194 亿协议，NVIDIA 投资 $20 亿。Meta 今年 AI 资本支出预计 $1150-1350 亿。

> 🔗 [CNBC 报道](https://www.cnbc.com/2026/03/16/meta-nebius-ai-infrastructure.html)

### 5. OpenAI 与 Altman 旗下 Helion Energy 谈判购电

OpenAI 正与 Sam Altman 支持的聚变能源初创公司 Helion Energy 洽谈购电协议，计划到 2030 年获取 5 GW、2035 年 50 GW 电力供应。

> 🔗 [Axios 报道](https://www.axios.com/)

### 6. Blue Origin 申请发射 51,600 颗数据中心卫星

Jeff Bezos 的 Blue Origin 向 FCC 提交"Project Sunrise"申请，计划发射多达 51,600 颗卫星作为 AI 和云计算的轨道数据中心。

> 🔗 [DataCenterDynamics 报道](https://www.datacenterdynamics.com/)

### 7. Zuckerberg、Jensen Huang、Sergey Brin 加入 Trump 科技顾问委员会

Trump 组建新 PCAST 科技顾问委员会，首批成员包括 Meta CEO Zuckerberg、NVIDIA CEO Jensen Huang、Oracle Larry Ellison、Google 联合创始人 Sergey Brin。

> 🔗 [The Verge 报道](https://www.theverge.com/policy/900340/trump-tech-panel-mark-zuckerberg-jensen-huang)

### 8. Meta 裁员数百人，全面转向 AI

Meta 在 Reality Labs、Facebook、招聘、销售等部门裁员数百人。同期 Zuckerberg 本人已开始使用 AI Agent 绕过传统组织层级获取内部信息。Meta 计划到 2028 年在数据中心投资 $6000 亿。

> 🔗 [Inc. 报道](https://www.inc.com/moses-jeanfrancois/meta-layoffs-shake-up-company-as-ai-reshapes-workforce/91322141) | [WSJ - Zuckerberg AI Agent](https://www.wsj.com/tech/ai/mark-zuckerberg-is-building-an-ai-agent-to-help-him-be-ceo-eddab2d5)

### 9. Uber 投资 $12.5 亿与 Rivian 合作 Robotaxi

Uber 与 Rivian 合作部署 10,000 辆自动驾驶 R2 车辆，2028 年起在旧金山和迈阿密等城市运营。

> 🔗 [The Verge 报道](https://www.theverge.com/transportation/897105/uber-rivian-robotaxi-investment-deal)

### 10. OpenAI 计划推出桌面 Superapp

OpenAI 正准备发布桌面应用，整合多项功能于统一用户体验中，简化用户与 OpenAI 服务的交互。

> 🔗 [WSJ 报道](https://www.wsj.com/)

### 11. Reddit 开始要求可疑账户进行人类验证

Reddit CEO Steve Huffman 宣布将要求有"自动化"或"可疑"行为的账户进行人类验证，无法通过验证的账户将被限制。

> 🔗 [The Verge 报道](https://www.theverge.com/tech/900363/reddit-human-verification-bots-crackdown)

---

## 七、值得关注的开源与社区

### 1. Mamba-3：声称超越 Transformer 架构

开源 Mamba-3 模型发布，宣称以更低延迟和适度精度提升超越 Transformer 架构。值得 NLP 研发团队关注和验证。

> 🔗 [VentureBeat 报道](https://venturebeat.com/technology/open-source-mamba-3-arrives-to-surpass-transformer-architecture-with-nearly)

### 2. Anthropic 研究：81,000 人对 AI 的看法

Anthropic 发布有史以来最大规模的 AI 定性研究——来自 159 个国家的 81,000 人参与。关键发现：用户视 AI 为个人转型和职业赋能工具，同时担忧不可靠性、岗位替代和自主性丧失。

> 🔗 [Anthropic 报告](https://www.anthropic.com/features/81k-interviews)

### 3. Anthropic 74 个产品更新 / 52 天

据 Anthropic 工程师统计，Claude 在过去 52 天内发布了 74 项产品更新，展现极高的迭代节奏。

> 🔗 [Product Compass 统计](https://www.productcompass.pm/p/claude-shipping-calendar)

### 4. 实用教程：用 LLM Embeddings 构建语义搜索引擎

从关键词匹配到语义理解——使用 Python 和 Sentence Transformers 模型生成 Embeddings，实现近邻搜索，是 RAG 应用的实用基础。

> 🔗 [Machine Learning Mastery 教程](https://machinelearningmastery.com/build-semantic-search-with-llm-embeddings/)

### 5. RAG 是否还有必要？长上下文 vs RAG 的选择

Martin Keen 对比了 RAG 和长上下文窗口在不同 LLM 工作流中的优劣，帮助开发者根据场景选择最优方案。

> 🔗 [YouTube 视频](https://www.youtube.com/watch?v=UabBYexBD4k)

### 6. Terence Tao 谈世界顶级数学家如何使用 AI

菲尔兹奖得主 Terence Tao 在 Dwarkesh Patel 播客中分享他如何在研究中使用 AI，探讨理论验证的复杂性以及 AI 在数学发现中的潜力。

> 🔗 [YouTube 视频](https://www.youtube.com/watch?v=placeholder)

### 7. DoorDash 推出 Tasks：为 AI/机器人训练采集真实世界数据

DoorDash 推出 Tasks 功能，让配送员通过拍照和收集信息为企业提供实时数据，这些数据可用于训练 AI 和机器人系统。

> 🔗 [DoorDash 公告](https://about.doordash.com/en-us/news/introducing-doordash-tasks)

---

## Anthropic 近期动态汇总

| 日期 | 事件 |
|------|------|
| Mar 27 | 赢得法院初步禁令，暂阻 DOD 风险认定 |
| Mar 23 | Cisco 安全榜单 Top 10 占 8 席；Claude Cowork 新增 Computer Use |
| Mar 20 | 发布 81,000 人 AI 调研报告 |
| Mar 18 | Claude Dispatch 研究预览发布 |
| Mar 12 | 投资 $1 亿建立 Claude Partner Network |
| Mar 11 | 成立 Anthropic Institute |
| Mar 10 | 宣布悉尼办公室（亚太第四处） |
| Mar 6 | 与 Mozilla 合作增强 Firefox 安全 |
| Mar 5 | 发表声明回应国防部争端 |
| Feb 25 | 收购 Vercept 强化 Computer Use 能力 |
| Feb 24 | 发布 Responsible Scaling Policy v3.0 |
| Feb 17 | 发布 Claude Sonnet 4.6 |
| Feb 5 | 发布 Claude Opus 4.6 |

> 🔗 [Anthropic Newsroom](https://www.anthropic.com/news)

---

*本周报由 AI 自动聚合多信息源生成，部分 URL 可能需要登录或付费访问。如有遗漏或错误，欢迎反馈。*

*生成日期：2026-03-27*
