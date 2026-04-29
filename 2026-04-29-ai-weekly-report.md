# AI 技术周报 2026-04-29（4.22 — 4.29）

> 面向研发人员的 AI 领域一周精选，约 20 分钟阅读。

---

## 目录

1. [本周要闻速览](#本周要闻速览)
2. [大模型发布与更新](#大模型发布与更新)
3. [Coding 模型榜单与费率](#coding-模型榜单与费率)
4. [Cursor Changelog](#cursor-changelog)
5. [AI 开发工具与框架](#ai-开发工具与框架)
6. [AI 安全与治理](#ai-安全与治理)
7. [AI 研究与开源](#ai-研究与开源)
8. [行业动态](#行业动态)

---

## 本周要闻速览

| 事件 | 一句话摘要 |
|------|-----------|
| OpenAI 发布 GPT-5.5 | 全新重训模型，coding/research/agent 全面提升，API $5/$30 per 1M tokens |
| DeepSeek V4 Preview | 1.6T 开源 MoE，1M context，性价比碾压级 |
| Anthropic Claude Opus 4.7 | SWE-bench 87.6%，Cursor 评测 +12%，视觉分辨率 3x 提升 |
| Cursor SDK 发布 | TypeScript SDK 公测，与 Cloud Agent API 重构 |
| Poolside Laguna M.1 & XS.2 | 开源 agentic coding MoE，XS.2 Apache 2.0 可本地跑 |
| NVIDIA Nemotron 3 Nano Omni | 30B-A3B 多模态开源，9x 推理效率 |
| OpenAI & Microsoft 解除独占 | OpenAI 模型可上 AWS/GCP，不再 Azure 独占 |
| DeepSeek V4 超低价 | Flash: $0.14/$0.28, Pro: $0.145/$3.48 per 1M tokens |

---

## 大模型发布与更新

### 1. OpenAI GPT-5.5（4/23）

OpenAI 发布全新一代模型 GPT-5.5（代号 "Spud"），为完全重训（非迭代微调）的大模型。

**核心能力提升：**
- **Terminal-Bench 2.0**: 82.7%（命令行工作流）
- **SWE-Bench Pro**: 58.6%（GitHub issue 自动修复）
- **Expert-SWE**: 73.1%（内部评测，20h 级工程任务）
- **GeneBench**: 25.0%（多阶段科学数据分析）
- **BixBench**: 领先（生物信息学）
- **GDPval**: 84.9%（44 种职业知识工作）

**研发要点：**
- 更强的 agentic 能力：无需手动拆解步骤即可自主完成多步任务
- 与 GPT-5.4 相同的 per-token latency，但完成相似任务消耗更少 tokens
- 使用 NVIDIA GB200/GB300 NVL72 训练
- 上下文窗口：1M tokens
- 网络安全风险评级 "High"，需通过 Trusted Access for Cyber 获取安全研究权限

**API 定价：**
- GPT-5.5: $5 / 1M input, $30 / 1M output
- GPT-5.5 Pro: $30 / 1M input, $180 / 1M output

🔗 https://openai.com/index/introducing-gpt-5-5/

---

### 2. Anthropic Claude Opus 4.7（4/16）

Claude Opus 4.7 正式 GA，是 Opus 4.6 的直接升级，在复杂软件工程任务上有显著进步。

**Benchmark 成绩：**
- **SWE-bench Verified**: 87.6%（SOTA，超越所有竞品）
- **CursorBench**: 70%（Opus 4.6 为 58%，+12%）
- **Terminal-Bench 2.0**: 通过多个 Opus 4.6 无法解决的任务
- **GDPval-AA**: SOTA（跨领域知识工作）

**研发要点：**
- 指令遵循能力大幅提升（注意：旧 prompt 可能需要重新调优）
- 视觉分辨率 3x 提升：图片最长边 2,576px（~3.75MP），利好 computer-use agents
- 文件系统记忆能力增强：跨 session 记住重要笔记
- 新增 `xhigh` effort level（介于 high 与 max 之间）
- Task budgets（公测）：开发者可控制 token 预算
- Claude Code 新增 `/ultrareview` 命令
- 更新的 tokenizer：相同输入约 1.0–1.35x token 数，但整体 token 效率提升

**安全：**
- 对 Mythos Preview 的网络安全能力做了差异化削减
- 新增 Cyber Verification Program（安全研究人员可申请）

**定价不变：** $5 / 1M input, $25 / 1M output

🔗 https://www.anthropic.com/news/claude-opus-4-7

---

### 3. DeepSeek V4 Preview（4/24）

DeepSeek 发布两款开源 MoE 模型，支持原生 100 万 token 上下文：

| 模型 | 总参数 | 激活参数 | 上下文 | Input 价格 | Output 价格 |
|------|--------|----------|--------|-----------|------------|
| V4-Pro | 1.6T | 49B | 1M | $0.145/M | $3.48/M |
| V4-Flash | 284B | 13B | 1M | $0.14/M | $0.28/M |

**核心创新：**
- 混合注意力架构：在 1M context 下仅需 V3.2 的 27% FLOPs + 10% KV cache（Pro），Flash 更低
- 三种推理模式：Non-Think / High / Max
- SWE-bench Verified: V4-Pro Max 80.6%，接近 Claude Opus 4.6
- LiveCodeBench: V4-Pro Max 93.5%
- 开源权重在 Hugging Face，支持 deepseek-v4-pro / deepseek-v4-flash API

**研发要点：**
- V4-Flash 性价比极高，适合大量 inference 场景
- 与 Claude Code / OpenClaw / OpenCode 等 agent 工具已集成
- deepseek-chat & deepseek-reasoner 将于 2026-07-24 退役

🔗 https://api-docs.deepseek.com/news/news260424
🔗 https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro

---

### 4. Poolside Laguna M.1 & XS.2（4/28）

新兴 AI lab Poolside 首次公开发布两款 agentic coding 模型：

| 模型 | 总参数 | 激活参数 | SWE-bench Verified | 许可证 |
|------|--------|----------|-------------------|--------|
| Laguna M.1 | 225B | 23B | 72.5% | 限时免费 API |
| Laguna XS.2 | 33B | 3B | 68.2% | Apache 2.0 |

**亮点：**
- XS.2 是开源权重、Apache 2.0 许可，可在 36GB RAM Mac 上本地运行
- 使用 Ollama: `ollama run laguna-xs.2`
- 自带 `pool` 终端编码 agent + Shimmer 云端 dev 环境
- SWE-bench Pro: XS.2 44.5%, M.1 46.9%
- 架构：MoE + 滑动窗口注意力 + FP8 KV cache + 原生推理模式
- 上下文窗口 131K tokens

**同时发布：**
- `pool`：轻量终端 coding agent（研究预览）
- Agent Client Protocol (ACP)：dual client-server

🔗 https://poolside.ai/blog/introducing-laguna-xs2-m1
🔗 https://huggingface.co/poolside/Laguna-XS.2

---

### 5. NVIDIA Nemotron 3 Nano Omni（4/28）

NVIDIA 发布开源多模态模型，统一文本/图像/视频/音频理解于一体。

**参数：** 30B 总参数，3B 激活（MoE）
**架构：** 混合 Mamba-Transformer MoE + C-RADIOv4-H 视觉编码器 + Parakeet-TDT 音频编码器

**核心特点：**
- 效率 SOTA：相比同等交互性的开源 omni 模型，视频场景 9x 吞吐
- 霸榜 6 个 benchmark：OCRBenchV2, MMLongBench-Doc, WorldSense, DailyOmni, VoiceBench 等
- 专为 agentic computer use 优化（GUI 导航、截图推理）
- 256K 上下文，音频输入支持 20 分钟+
- 发布 BF16/FP8/FP4 权重 + 部分训练数据 + 代码

**部署：** Hugging Face / OpenRouter / NVIDIA NIM / Jetson / DGX Spark

🔗 https://blogs.nvidia.com/blog/nemotron-3-nano-omni-multimodal-ai-agents/
🔗 https://huggingface.co/blog/nvidia/nemotron-3-nano-omni-multimodal-intelligence

---

### 6. OpenAI Privacy Filter（开源 PII 检测模型）

OpenAI 发布 1.5B 参数的开源隐私过滤模型：

- 双向架构（非自回归），检测上下文更精准
- 128K token 上下文窗口，可处理完整法律文件/邮件链
- 每次仅激活 50M 参数，高吞吐低成本
- 识别类型：姓名、地址、邮箱、电话、URL、账号、API keys、密码等
- 可在笔记本/浏览器本地运行
- Apache 2.0 许可，Hugging Face 可下载

**应用场景：** 在发送数据到云端大模型前本地脱敏，保持 GDPR/HIPAA 合规

🔗 https://venturebeat.com/data/openai-launches-privacy-filter-an-open-source-on-device-data-sanitization-model-that-removes-personal-information-from-enterprise-datasets

---

## Coding 模型榜单与费率

> 数据来源：[Vellum Best LLM for Coding](https://vellum.ai/best-llm-for-coding)（更新至 2026-04），[Arena.ai Leaderboard](https://arena.ai/leaderboard)

### Agentic Coding（SWE-bench Verified）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | **Claude Opus 4.7** | 87.6% |
| 2 | Claude Sonnet 4.5 | 82.0% |
| 3 | Claude Opus 4.5 | 80.9% |
| 4 | Claude Opus 4.6 | 80.8% |
| 5 | DeepSeek V4-Pro Max | 80.6% |
| 6 | GPT 5.2 | 80.0% |
| 7 | Claude Sonnet 4.6 | 79.6% |
| 8 | Gemini 3 Pro | 76.2% |
| 9 | GPT 5.1 | 76.3% |
| 10 | Claude Opus 4.1 | 74.5% |

### Live CodeBench（竞赛编程）

| 排名 | 模型 | 得分 |
|------|------|------|
| 1 | DeepSeek V4-Pro Max | 93.5% |
| 2 | Kimi K2 Thinking | 83.1% |
| 3 | Gemini 3 Pro | 79.7% |
| 4 | Grok 3 [Beta] | 79.4% |
| 5 | Claude Opus 4.6 | 76.0% |
| 6 | OpenAI o3-mini | 74.1% |

### Arena.ai Code Leaderboard（用户盲评 Elo）

| 排名 | 模型 | 分数 |
|------|------|------|
| 1 | claude-opus-4-7-thinking | #1 |
| 2 | claude-opus-4-6-thinking | #2 |
| 3 | claude-opus-4-6 | #3 |
| 4 | claude-opus-4-7 | #4 |
| 5 | gemini-3.1-pro-preview | #5 |
| 6 | gpt-5.5-high | #7 |
| 7 | gpt-5.4-high | #8 |

### 主流模型费率对比（2026 年 4 月）

| 模型 | 上下文 | Input $/M | Output $/M | 速度 |
|------|--------|-----------|------------|------|
| **Claude Opus 4.7** | 1M | $5 | $25 | - |
| Claude Opus 4.6 | 200K | $5 | $25 | 67 t/s |
| Claude Sonnet 4.6 | 200K | $3 | $15 | 55 t/s |
| **GPT-5.5** | 1M | $5 | $30 | - |
| GPT-5.5 Pro | 1M | $30 | $180 | - |
| GPT-5.3 Codex | 400K | $1.75 | $14 | 50 t/s |
| **DeepSeek V4-Pro** | 1M | $0.145 | $3.48 | - |
| **DeepSeek V4-Flash** | 1M | $0.14 | $0.28 | - |
| Gemini 3 Pro | 10M | $2 | $12 | 128 t/s |
| Kimi K2 Thinking | 256K | $0.6 | $2.5 | 79 t/s |
| GPT 5.2 | 400K | $1.5 | $14 | 92 t/s |
| OpenAI o3-mini | 200K | $1.1 | $4.4 | 214 t/s |

**本周价格观察：**
- DeepSeek V4-Flash 的 $0.14/$0.28 已成为目前最低价的百万 token context 模型
- Claude Opus 4.7 与 GPT-5.5 定价持平（$5 input），但 output Claude 便宜 $5/M
- Poolside Laguna 系列限时免费

---

## Cursor Changelog

### Cursor SDK 发布（4/29）

Cursor 推出 TypeScript SDK 公测，开发者可用几行代码调用与 Cursor 桌面端/CLI/Web 相同的 agent runtime：

```typescript
import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2" },
  local: { cwd: process.cwd() },
});

const run = await agent.send("Summarize what this repository does");
for await (const event of run.stream()) {
  console.log(event);
}
```

- 安装：`npm install @cursor/sdk`
- 可本地运行或使用 Cursor Cloud VM
- 支持任意 frontier model
- 示例项目：https://github.com/cursor/cookbook

**Cloud Agents API 重构：**
- 围绕 durable agents + per-prompt runs 重新设计
- SSE 流式事件 + `Last-Event-ID` 断线重连
- 新增 agent 生命周期管理（archive/unarchive/delete）
- 标准化 v1 响应和错误格式

🔗 https://cursor.com/changelog/sdk-release
🔗 https://cursor.com/docs/sdk/typescript

---

### Cursor 3.2（4/24）

- **`/multitask` 异步子 agent：** 并行化请求处理，自动拆解大任务
- **Worktrees in Agents Window：** 在后台隔离运行任务，一键切换到本地前台
- **Multi-root 工作区：** 单个 agent session 可跨多个 repo 修改（前端+后端+共享库）

🔗 https://cursor.com/changelog/04-24-26

---

### Cursor 3.1 + CLI 更新（4/13 — 4/15）

**Agents Window：**
- Tiled layout：分屏并行管理多个 agent
- 语音输入升级：按住 Ctrl+M 录制，batch STT 转录
- Empty state 分支选择
- Diff → 文件跳转定位

**CLI 新功能：**
- `/debug` 模式：自动生成假设、添加日志、定位根因
- `/btw`：不中断主任务的快速提问
- `/config`：CLI 内交互式配置面板
- 自定义 status bar

**Canvas（4/15）：**
- Agent 可创建交互式可视化：仪表盘、图表、表格、diagram
- 持久化 artifact，存于侧面板

🔗 https://cursor.com/changelog/04-15-26
🔗 https://cursor.com/changelog/04-14-26
🔗 https://cursor.com/changelog/3-1

---

### Cursor 融资 & 潜在收购

- 正在以 $50B+ 估值融资 $2B（a16z/NVIDIA/Thrive 领投）
- SpaceX 宣布获得以 $60B 收购 Cursor 或 $10B 合作的权利
- 不到一年内第三次大规模融资

🔗 https://www.cnbc.com/2026/04/19/cursor-ai-2-billion-funding-round.html

---

## AI 开发工具与框架

### OpenAI Agents SDK + Cloudflare Project Think（4/17）

两大平台同时发布 AI Agent 基础设施：

**OpenAI Agents SDK 更新：**
- 沙箱环境：agent 只能访问指定文件和工具
- 支持 "long-horizon" agent 安全运行

**Cloudflare Project Think：**
- 持久化执行：agent 可存档/恢复（crash-safe）
- Sub-agents：隔离子 agent，独立存储
- 树结构对话历史（分支 + 搜索）
- Dynamic Workers 沙箱代码执行

🔗 https://blog.cloudflare.com/project-think/

---

### Microsoft Foundry Agent Service（公测）

微软推出 Foundry Agent Service，提供安全部署和扩展托管 AI Agent 的能力。

🔗 https://devblogs.microsoft.com/foundry/introducing-the-new-hosted-agents-in-foundry-agent-service-secure-scalable-compute-built-for-agents/

---

### Anthropic MCP 集成模式

Anthropic 发布 MCP 集成指南，描述如何将 Claude-based agents 连接到生产系统。

🔗 https://claude.com/blog/building-agents-that-reach-production-systems-with-mcp

---

### Google Gemini Mac App（4/17）

Google 发布 Mac 端 Gemini 应用：
- Option+Space 快捷键唤起浮动聊天
- 可共享当前窗口上下文
- 支持文件/图片/Google Drive 上传

🔗 https://www.theverge.com/tech/912638/google-gemini-mac-app

---

### Perplexity Personal Computer for Mac

本地文件 + 应用 + Web 工作流的统一协调界面。

🔗 https://www.perplexity.ai/hub/blog/personal-computer-is-here

---

### HKU 开源 Nanobot（4.1K Stars）

香港大学开源超轻量 AI 助手，不到 4000 行代码实现 OpenClaw 核心功能：
- 集成多模型、长记忆、动态工具
- 极简框架，适合构建数字员工

🔗 https://hyper.ai/en/news/50961

---

## AI 安全与治理

### Anthropic Mythos 模型泄露事件

Anthropic 最强的网络安全模型 Mythos（通过 Project Glasswing 限制发布）被未授权用户通过第三方承包商访问：
- 泄露发生在 4/7（Glasswing 宣布的同一天）
- 官方合作方仅限 NVIDIA、Google、AWS、Apple、Microsoft
- Anthropic 正在调查，暂无证据表明泄露超出第三方环境
- CISA（美国网络安全局）尚未获得 Mythos 访问权

🔗 https://www.bloomberg.com/news/articles/2026-04-21/anthropic-s-mythos-model-is-being-accessed-by-unauthorized-users

---

### OpenAI & Microsoft 解除独占协议（4/27）

- 微软不再独占 OpenAI 模型（原协议至 2032）
- OpenAI 可直接通过 AWS、GCP 等销售模型
- Amazon 已将 OpenAI 最新模型集成到 Bedrock
- 微软停止向 OpenAI 支付收入分成；OpenAI 继续向微软支付部分收入至 2030

🔗 https://www.reuters.com/legal/litigation/microsoft-end-exclusive-license-openais-technology-2026-04-27/
🔗 https://openai.com/index/openai-on-aws/

---

### Musk v. Altman 开庭

开庭审理，Musk 诉讼缩减为两项：不当得利 + 违反慈善信托
- 索赔最高 $134B + 恢复 OpenAI 非营利地位 + 移除 Altman/Brockman

🔗 https://www.cnbc.com/2026/04/27/musk-altman-trial-openai-jury-selection.html

---

### 中国否决 Meta 收购 Manus（$2B）

- 中国发改委禁止 Meta 收购 AI Agent 创业公司 Manus
- 约 100 名 Manus 员工已迁往 Meta 新加坡办公室
- Manus CEO 和首席科学家据报处于出境限制状态

🔗 https://techcrunch.com/2026/04/27/china-vetoes-metas-2b-manus-deal-after-months-long-probe/

---

## AI 研究与开源

### Qwen3.6-27B（通义千问）

Qwen3.6-27B 实现旗舰级编程能力，HyperAI 提供一键部署。

🔗 https://hyper.ai/en/news/50881

---

### Qwen 3.5 27B 蒸馏 Claude 4.6 Opus 推理能力

通过知识蒸馏实现高质量输出与低部署门槛的平衡。

🔗 https://hyper.ai/en/news/50172

---

### ICLR 2026: Task Tokens（具身智能）

以色列理工提出 Task Tokens，每个任务仅需 1/125 可训练参数即可显著提升机器人复杂任务能力，同时保持 zero-shot 泛化。

🔗 https://hyper.ai/en/news/50788

---

### MIT DRiffusion（扩散模型加速）

MIT 提出 draft-refined diffusion model，无损质量实现 1.4–3.7x 推理加速。

🔗 https://hyper.ai/en/news/50209

---

### Cohere 开源转录模型

Cohere 发布快速精准的开源转录模型。

🔗 https://hyper.ai/en/news/50398

---

### dots.mocr：SOTA OCR 模型

华中科技大学 + 小红书 hi lab 开源多模态文档解析工具：
- 统一处理文本/图表/表格
- 支持 SVG 代码转换

🔗 https://hyper.ai/en/news/50104

---

### Cornell EMSeek：多 Agent 电子显微镜分析

模块化多 Agent 平台，将电子显微镜图像转化为材料科学洞察（2-5 分钟/图，比专家快 50x）。

🔗 https://hyper.ai/en/news/50298

---

## 行业动态

### Google Cloud Next 亮点（4/22-24）

- **第八代 TPU**：分为 TPU 8t（训练）和 TPU 8i（推理），号称 3x 训练加速、80% 性价比提升、可集群 100 万+ TPU
- **Chrome AI 助手**：Enterprise Chrome 获得 Gemini 驱动的 "auto browse" 能力
- **Gmail AI Overviews**：搜索摘要功能扩展到企业 Gmail
- Google 与 Marvell 讨论开发新推理芯片（非 NVIDIA 依赖）

🔗 https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/eighth-generation-tpu-agentic-era/

---

### 其他行业简讯

| 事件 | 来源 |
|------|------|
| Spotify 集成 Anthropic Claude 做个性化推荐 | [newsroom.spotify.com](https://newsroom.spotify.com/2026-04-23/claude-integration/) |
| Anthropic 发布 Claude + Adobe/Autodesk 创意工具连接器 | [anthropic.com](https://www.anthropic.com/news/claude-for-creative-work) |
| Meta & Amazon 签约 AWS AI 芯片大单 | [CNBC](https://www.cnbc.com/video/2026/04/24/amazon-to-provide-meta-with-hundreds-of-thousands-of-aws-ai-chips-in-new-deal.html) |
| Claude 新增 Cowork live artifacts（自动更新 dashboard + 版本历史）| [claude.ai](https://x.com/claudeai/status/2046328619249684989) |
| Kimi K2.6 发布，4000+ long-horizon 能力 | [Kimi](https://x.com/Kimi_Moonshot/status/2046249571882500354) |
| Canva AI 2.0 研究预览（prompt-driven 设计） | [theverge.com](https://www.theverge.com/tech/913068/canva-ai-2-update-prompt-based-editing-availability) |
| Factory AI 估值达 $1.5B | [wsj.com](https://www.wsj.com/tech/ai/an-investor-dared-him-to-quit-school-now-hes-building-a-1-5-billion-ai-startup-d8663e72) |
| OpenAI ChatGPT Images 2.0（更好文字渲染 + 视觉推理） | [openai.com](https://openai.com/index/introducing-chatgpt-images-2-0/) |
| Opera 浏览器集成 ChatGPT/Claude（MCP）| [blogs.opera.com](https://blogs.opera.com/news/2026/04/opera-new-browser-connector-brings-claude-and-chatgpt-into-the-browser/) |
| Deezer：44% 日上传歌曲为 AI 生成（约 7.5 万首/天）| [techcrunch.com](https://techcrunch.com/2026/04/20/deezer-says-44-of-songs-uploaded-to-its-platform-daily-are-ai-generated/) |
| Google Pentagon AI 合同引发员工反弹 | [theinformation.com](https://www.theinformation.com/articles/google-signs-classified-ai-deal-pentagon-amid-employee-opposition) |
| Snap 推出 AI Sponsored Snaps（对话式广告）| [newsroom.snap.com](https://newsroom.snap.com/ai-sponsored-snaps) |
| Sony 乒乓球机器人击败职业选手 | [apnews.com](https://apnews.com/article/ai-table-tennis-robot-ping-pong-sony-995b239945e0dc8d7bea918a850969dc) |

---

## 编辑手记

本周是 2026 年以来模型密度最高的一周之一：

1. **三大头部模型同时迭代**：GPT-5.5、Claude Opus 4.7、DeepSeek V4，各有侧重——OpenAI 走全能路线，Anthropic 在 coding/agentic 持续领跑，DeepSeek 以极致性价比和开源策略追赶。
2. **开源 coding 模型爆发**：Poolside Laguna XS.2（Apache 2.0, 本地可跑）、DeepSeek V4（开源权重）、NVIDIA Nemotron 3 Nano Omni，开发者选择空前丰富。
3. **Cursor 生态化**：SDK 的发布标志着 Cursor 从 IDE 向开发者平台的转型，Cloud Agents API 的重构暗示着 CI/CD 级的 agent 编排即将成为标配。
4. **安全成为焦点**：Anthropic Mythos 泄露、OpenAI 的隐私过滤模型、GPT-5.5 的 "High" 网络安全评级，都在提醒——能力越强，防护越关键。

---

*本周报由 AI 辅助生成，信息截至 2026-04-29。如有遗漏或错误，欢迎反馈。*
