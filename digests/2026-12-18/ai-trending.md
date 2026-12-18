# AI 开源趋势日报 2026-12-18

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-18 03:15 UTC

---

# 📈 AI 开源趋势日报 | 2026-12-18

---

## 1. 今日速览
- **Agent 技能化与工程化成主流**：GitHub Trending 榜单前 5 名中有 4 个为 AI 智能体技能框架或最佳实践（OpenAI Plugins、Skills、Claude Code Best Practice、Gemini Skills），单日新增 Stars 均超 1200，标志着开发者关注点从“造 Agent”转向“如何规范化、工程化地落地 Agent 技能”。
- **自主攻防型 Agent 爆发**：`BitterSecurity/Decepticon`（自主红队黑客 Agent）单日狂揽 1419 Stars 登顶 Trending，安全场景成为 Agent 落地的最新高光时刻。
- **RAG 基建向“记忆层”与“上下文压缩”深化**：`mem0`、`claude-mem`、`headroom` 等长期记忆与 Token 压缩项目在主题榜高居不下，解决长上下文成本与幻觉成为当前 RAG 竞争核心。
- **垂直场景 Agent 井喷**：股票分析、PPT 生成、求职投递、编程助手等垂直应用型 Agent 在 `ai-agent` 标签下集中涌现，且多基于 Claude Code / Codex 等 CLI 环境原生开发。
- **向量数据库进入“存算一体/极致压缩”新阶段**：`LEANN`（MLSys 2026 Best Paper）、`OpenViking`、`PageIndex` 等新项目主打无向量/极致压缩/自进化上下文，挑战传统 ANN 检索范式。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）
| 项目 | Stars (总量 / 今日新增) | 一句话说明 |
| :--- | :--- | :--- |
| **[openai/plugins](https://github.com/openai/plugins)** | 0 / **+1,248** | OpenAI 官方插件规范库，今日 Trending 榜首，标志着 Agent 工具调用标准化进入规模推广期。 |
| **[ollama/ollama](https://github.com/ollama/ollama)** | 190,541 / - | 本地大模型运行事实标准，新增支持 Inkling、Kimi、GLM 等国产模型，离线推理首选。 |
| **[huggingface/transformers](https://github.com/huggingface/transformers)** | 169,981 / - | 模型定义与加载的通用基座，近期持续适配最新 MoE 与多模态架构。 |
| **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** | 150,927 / - | 定位“Agent 工程平台”，v0.3 重构后显著增强流式、人工介入与生产级可观测性。 |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | 324,410 / - | Agent 硬件加速与性能优化系统，为 Claude Code、Cursor 等提供技能、记忆、安全一体化加速层。 |
| **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** | 127,311 / - | 编码 Agent 的本地代理与技能框架，主打“少 Token、短回答、全可恢复”，极致压缩上下文成本。 |
| **[Zaneris/passenger](https://github.com/Zaneris/passenger)** | 0 / **+386** | 免费开源 C#/.NET IDE，内置步回调试、热重载、AI 编码 Agent 工具链，原生支持 Agent 协作开发。 |
| **[ultralytics/ultralytics](https://github.com/ultralytics/ultralytics)** | 64,343 / - | YOLO 系列最新版（v11/27）发布，统一了检测、分割、姿态、追踪、分类全任务流程。 |

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体、技能体系）
| 项目 | Stars (总量 / 今日新增) | 一句话说明 |
| :--- | :--- | :--- |
| **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** | 0 / **+1,419** | **今日 Trending 冠军**。全自主红队渗透测试 Agent，具备侦察、漏洞利用、横向移动全链路自动化能力。 |
| **[mattpocock/skills](https://github.com/mattpocock/skills)** | 0 / **+1,347** | 面向真实工程师的技能库，直接来源于 `.agents` 目录，主张“技能即代码、版本化管理”。 |
| **[shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** | 0 / **+1,265** | 从 Vibe Coding 走向 Agentic Engineering 的实战指南，沉淀 Claude Code 落地的工程化范式。 |
| **[obra/superpowers](https://github.com/obra/superpowers)** | 0 / **+571** | Agentic 技能框架与软件开发方法论，强调技能的可组合性、可测试性与跨 Agent 复用。 |
| **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** | 0 / **+265** | Gemini 官方技能规范与示例库，覆盖 API、SDK、模型交互与 Agent 协作全链路。 |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | 273,970 / - | “与你共同成长”的个性化 Agent，强调长期记忆、自我进化与用户偏好对齐。 |
| **[langgenius/dify](https://github.com/langgenius/dify)** | 163,255 / - | 低代码构建 Agentic Workflow 与 RAG 管线，支持云原生部署与协作工作区，企业级落地首选。 |
| **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** | 121,747 / - | 赋予 Agent “全网可见”的眼睛，零 API 费用聚合 Twitter、Reddit、YouTube、GitHub 等多源实时数据。 |

### 📦 AI 应用（垂直场景解决方案、具体产品）
| 项目 | Stars (总量 / 今日新增) | 一句话说明 |
| :--- | :--- | :--- |
| **[commaai/openpilot](https://github.com/commaai/openpilot)** | 0 / **+218** | 机器人操作系统，已支持 300+ 车型的辅助驾驶升级，端到端自动驾驶开源标杆。 |
| **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** | 85,358 / - | 文档/主题一键生成原生 PPT（形状、动画、图表、母版、语音），Agentic Office 典范。 |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | 89,218 / - | 开源 AI 求职 Agent：百万级岗位抓取、简历定制、面试预演、投递跟踪全流程自动化。 |
| **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** | 77,499 / - | 多市场股票智能分析系统：多源行情+实时新闻+决策看板+自动推送，零成本定时运行。 |
| **[open-webui/open-webui](https://github.com/open-webui/open-webui)** | 161,387 / - | 支持 Ollama/OpenAI API 的通用 AI 交互界面，插件化、多模态、RAG 集成开箱即用。 |
| **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** | 149,591 / - | 一键从关键词生成高清短视频（脚本、素材、配音、字幕、剪辑全自动），内容创作效率工具。 |
| **[CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)** | 54,516 / - | 模型、Agent、生产力工具一体化的 AI 工作空间，支持多模型对比、知识库、提示词管理。 |
| **[codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale)** | 41,271 / - | Rust 编写的原生编码 Agent，支持终端/桌面/Web、多 Agent 编队、MCP 插件、OS 沙箱隔离。 |

### 🧠 大模型/训练（模型权重、训练框架、微调工具、评测）
| 项目 | Stars (总量 / 今日新增) | 一句话说明 |
| :--- | :--- | :--- |
| **[pytorch/pytorch](https://github.com/pytorch/pytorch)** | 1

---
*本日报由 [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar) 自动生成。*