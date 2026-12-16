# AI CLI 工具社区动态日报 2026-12-16

> 生成时间: 2026-12-16 10:37 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

## 横向对比分析报告（2026-12-16）

### 1. 生态全景

当前 AI CLI 工具生态呈现“成熟封装 + 开源迭代”的双轨并行态势。GitHub Copilot CLI 等集成化工具发布连续版本（如 v1.0.128-2/-1/-0），显示其随产品迭代快速稳定；OpenCode 与 DeepSeek TUI 作为开源工具，活跃合并多个修复 PR，并聚焦推理模型适配、工具调度一致性、Windows 兼容性等底层问题。整体趋势指向 **模型无关的 Provider 抽象、推理能力标准化、跨平台稳定性** 三大方向，且 ACP 等协议成为多工具互通的关键支点。

---

### 2. 各工具活跃度对比

| 工具 | Issues 数 | PR 数 | Release 情况 |
|------|----------|------|------------|
| Claude Code | 无数据 | 无数据 | 无数据 |
| OpenAI Codex | 无数据 | 无数据 | 无数据 |
| Gemini CLI | 无数据 | 无数据 | 无数据 |
| GitHub Copilot CLI | 未知（未统计） | 0 | 发布 v1.0.128-2、v1.0.128-1、v1.0.128-0（3 个版本） |
| Kimi Code CLI | 0 | 0 | 无 |
| OpenCode | 10 | 10 | 无新发布 |
| Pi | 无数据 | 无数据 | 无数据 |
| Qwen Code | 无数据 | 无数据 | 无数据 |
| DeepSeek TUI | 6 | 8 | 无新发布 |

---

### 3. 共同关注的功能方向

多个工具社区围绕以下四大方向展开：

- **推理模型原生支持与稳定性**  
  涉及 OpenCode（#55378、#71591、#71585 等）、GitHub Copilot CLI（GPT-6.3 Astra 支持、模型自动回退机制）。诉求：统一 Provider 层对 `reasoning` 字段归一化、可配置 reasoning effort、思维链输出可视化。

- **工具调度与权限一致性**  
  涉及 OpenCode（#56288 `external_directory` 权限对 `shell` 不生效）和 DeepSeek TUI（#7770、#7810 `prune_context` loader/runner 状态不一致、缓存前缀污染）。诉求：工具元数据、调度策略、缓存副作用显式契约化。

- **Windows 平台兼容性**  
  主要出现在 DeepSeek TUI（#7809 300+ git.exe 进程导致 CPU 饱和、#7804 修复 Windows 阻塞：快照只读、PowerShell 路径、Python 校验器）。其他工具无公开数据。

- **Agent 运行时确定性**  
  涉及 OpenCode（#55378 reasoning 且 finish=stop 时 Agent 静默停止）和 DeepSeek TUI（#7812 v0.10.5 重复回答、重复规划）。诉求：修复模型适配层导致的循环失效，确保 Agent 可预测执行。

---

### 4. 差异化定位分析

- **GitHub Copilot CLI**：深度集成 GitHub 生态（Copilot、Agent Plugins、音频附件），目标用户偏企业/团队；技术路线采用模型厂商 API + 自定义自动回退机制，版本发布较频繁，显示较高成熟度。
- **OpenCode**：开源社区驱动，支持 Gateway 模型发现、LiteLLM 迁移、ACP

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-16）

---

## 1. 热门 Skills 排行（按讨论热度与生态影响力综合评估）

| 排名 | Skill / PR | 核心功能 | 社区讨论热点 | 状态 |
|------|------------|----------|--------------|------|
| 1 | **mcp-builder** [#1742](https://github.com/anthropics/skills/pull/1742) | 修复 MCP≥2.0 兼容性：`streamable_http_client` 重命名、自定义 HTTP Header 支持 | 关键基础设施阻塞；多数依赖 MCP 的 Skill 无法工作 | 🟢 Open |
| 2 | **skill-creator 触发评估修复** [#1298](https://github.com/anthropics/skills/pull/1298) | 隔离触发评估、修复 Windows 管道 select 失败、运行时故障误判 | 直接影响 Skill 质量把关；误报率高导致优化失效 | 🟢 Open |
| 3 | **notion-spec-to-implementation** [#1245](https://github.com/anthropics/skills/pull/1245) | 将 Notion 规格文档自动拆解为可执行任务，含验收标准与进度追踪 | 企业级需求旺盛；连接「文档→代码」全链路 | 🟢 Open |
| 4 | **quantitative-resume-auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | 简历量化审计：提取指标、对标岗位 JD、输出改进建议 | HR/招聘场景高频；展示 Skill 处理结构化文档能力 | 🟢 Open |
| 5 | **md2video-audio** [#1703](https://github.com/anthropics/skills/pull/1703) | Markdown 零成本生成专业级 MP4 视频（Marp + 真人语音） | 内容创作刚需；「文档即视频」工作流新范式 | 🟢 Open |
| 6 | **proofcore-contract-auditor** [#1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 智能合约静态分析 + TON 链上锚定审计证明 | Web3 安全刚需；引入零存储 Merkle 证明新范式 | 🟢 Open |
| 7 | **pyxel** [#525](https://github.com/anthropics/skills/pull/525) | 复古像素游戏开发全链路：像素画、精灵、Tilemap、音效、输入时序 | 教育/独立游戏社区活跃；长期维护（更新至 12-13） | 🟢 Open |
| 8 | **document-typography** [#514](https://github.com/anthropics/skills/pull/514) | AI 生成文档排版质量把关：孤行/寡行、标题断页、编号错位 | 文档专业度痛点通用；「隐形需求」高频被忽略 | 🟢 Open |

> 💡 所有列表 PR 均为 **Open** 状态，说明核心功能仍在社区打磨，暂未进入官方分发。

---

## 2. 社区需求趋势（从 Top 15 Issues 提炼）

| 趋势方向 | 代表 Issue | 核心诉求 | 热度指标 |
|----------|------------|----------|----------|
| **安全与信任边界** | [#492](https://github.com/anthropics/skills/issues/492) | 社区 Skill 冒用 `anthropic/` 命名空间，导致权限滥用风险 | 🔥 46 评论 / 3 👍 |
| **组织级协作分发** | [#228](https://github.com/anthropics/skills/issues/228) | 技能库需支持组织内一键共享，替代「下载→发送→手动上传」 | 17 评论 / 8 👍 |
| **评估体系可靠性** | [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352) | `run_eval.py` 触发率长期 0%、并行 Worker UUID 冲突导致假阴性 | 13/6 评论，7/3 👍 |
| **跨平台稳定性** | [#1120](https://github.com/anthropics/skills/issues/1120)、[#1980](https://github.com/anthropics/skills/pull/1980) | Windows 缺 `AF_UNIX` 导致崩溃；`shell=True` 注入风险 | 多 Issue 持续跟进 |
| **Agent 治理与推理质量** | [#1385](https://github.com/anthropics/skills/issues/1385)、[#412](https://github.com/anthropics/skills/issues/412) | 三阶段质量闸（预校准→对抗审查→交付验证）；Agent 系统安全模式 | 8/6 评论 |
| **技能发现与去重** | [#189](https://github.com/anthropics/skills/issues/189) | `document-skills` 与 `example-skills` 插件内容重复污染上下文 | 6 评论 / 9 👍 |
| **上下文窗口管理** | [#1487](https://github.com/anthropics/skills/issues/1487) | `claude-api` 单次注入 156k tokens 耗尽上下文 | 5 评论 |

---

## 3. 高潜力待合并 Skills（讨论活跃、解决明确痛点、近期有更新）

| PR | Skill | 解决痛点 | 合并可能性理由 |
|----|-------|----------|----------------|
| [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder 兼容性修复** | MCP 2.0 破坏性变更导致全链路不可用 | 基础设施级阻塞，官方必修 |
| [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator 评估引擎修复** | 触发率误报导致 Skill 迭代失效 | 质量把关核心工具，直接影响生态健康度 |
| [#1980](https://github.com/anthropics/skills/pull/1980) | **webapp-testing 安全加固** | `shell=True` 命令注入 (CWE-78) | 安全漏洞，合规要求必合 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | **docx LibreOffice 超时修正** | 超时误报成功、未校验修订痕迹 | 文档处理高频场景，数据正确性硬指标 |
| [#2019](https://github.com/anthropics/skills/pull/2019) | **xlsx 外部链接解析增强** | 工作表级定义名/别名导致漏报 | 企业级表格自动化核心依赖 |
| [#1997](https://github.com/anthropics/skills/pull/1997) | **skill-creator YAML 前置解析修复** | 手工剥离引号导致元数据丢失 | 工具链基础设施，影响所有 Skill 打包 |

---

## 4. Skills 生态洞察（一句话总结）

> **社区正从「堆砌功能性 Skill」转向「夯实基础设施与信任体系」：MCP 兼容性、评估引擎可靠性、命名空间安全、跨平台稳定性、组织级分发——这五大基建缺口必须先闭环，Skill 生态才能从「个人实验」走向「企业级生产力」。**

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报 (2026-12-16)

## 今日速览
GitHub Copilot CLI 今日连续发布 v1.0.128-2、v1.0.128-1 和 v1.0.128-0，重点引入 Agent Plugins 1.1 支持、音频录音附件及模型自动回退机制。与此同时，Windows 平台的凭证管理器泄漏与 Microsoft Entra 登录失败问题持续发酵，多个高优先级 Issue 在 12 月 16 日更新。过去 24 小时内仓库无新拉取请求（PR）提交，社区活动主要集中在 Issue 反馈与版本发布。

---

## 版本发布

### v1.0.128-2
[发布页面](https://github.com/github/copilot-cli/releases/tag/v1.0.128-2)
- **新增**：Agent Plugins 1.1 支持，包括可移植 Hooks 和 Skills，以及 MCP Profiles 和 Extensions。
- **新增**：使用 GPT-6.3 Astra 时，可将 WAV、MP3、M4A、WebM 和 Ogg 录音附加到提示中。
- **改进**：启用设备策略后，Copilot 在设置加载完成后进入备用屏幕。

### v1.0.128-1
[发布页面](https://github.com/github/copilot-cli/releases/tag/v1.0.128-1)
- **修复**：当当前 Copilot 模型被退役或禁用时，自动切换至可用模型。
- **修复

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 2026-12-16

---

## 1. 今日速览

今日无新版本发布，社区活动集中在 **Provider/模型集成稳定性**、**Desktop/TUI 交互体验修复** 与 **Gateway 模型发现功能落地** 三大方向。核心维护者合并了多个关键修复 PR（Gateway 发现、AI SDK 错误重试、undici 超时、Copilot Auto 启动），并推进了 Desktop 端视频任务可视化、会话速度记忆等用户感知功能。Issue 端高热度话题聚焦于推理模型异常终止、Shell 权限绕过、ACP 流式传输中断等阻塞性问题。

---

## 2. 版本发布

> 过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（Top 10）

| # | Issue | 核心问题 | 热度指标 | 关注理由 |
|---|-------|----------|----------|----------|
| 1 | [#55378](https://github.com/anomalyco/opencode/issues/55378) | **Assistant 仅输出 reasoning 且 finish=stop 时，Agent 静默停止** | 20 评论 · 4 👍 | 继 v1 遗留问题，v2 复现；导致多轮工具调用后无最终回复，严重影响 DeepSeek V4.1 Flash 等推理模型可用性 |
| 2 | [#8689](https://github.com/anomalyco/opencode/issues/8689) | **Feature：支持从 AI 消息（而非仅用户消息） revert/fork** | 17 评论 · 29 👍 | 社区呼声最高的交互增强；当前只能从用户消息分叉，限制了探索式编码工作流 |
| 3 | [#53914](https://github.com/anomalyco/opencode/issues/53914) | **ACP 注册命令流式传输在后续执行周期完成前被提前切断** | 15 评论 · 4 👍 | 阻塞 Zed 等 ACP 客户端长任务场景；流式协议兼容性核心缺陷 |
| 4 | [#56288](https://github.com/anomalyco/opencode/issues/56288) | **`external_directory` 权限规则对 `shell` 工具不生效（绕过 ask）** | 8 评论 · 4 👍 | 安全边界绕过：文件工具受控但 shell 可直接写入外部目录，企业级部署风险 |
| 5 | [#68861](https://github.com/anomalyco/opencode/issues/68861) | **Gateway：`subq-savant-1.4-free` 在带 tool_calls 的对话中报 400 验证错误** | 6 评论 · 2 👍 | 免费模型工具调用链路断裂，影响成本敏感型用户群 |
| 6 | [#71591](https://github.com/anomalyco/opencode/issues/71591) | **Provider 报错 "unknown finish reason"，DeepSeek V4.1 Flash 1214 全天不可用** | 5 评论 | 生产环境突发故障，Windows 用户集中反馈，需紧急修复模型适配层 |
| 7 | [#71600](https://github.com/anomalyco/opencode/issues/71600) | **Diff 审查标签页缺失语法高亮，可读性极差** | 5 评论 | 核心 Review 体验缺失，对标 VS Code git diff 为基准需求明确 |
| 8 | [#71585](https://github.com/anomalyco/opencode/issues/71585) | **Azure `gpt-6.3-astra`：tools + reasoning_effort 组合在 chat/completions 失败，无 Responses API 回退** | 4 评论 | 新模型集成阻塞，暴露 Provider 抽象层对推理参数组合的兼容性不足 |
| 9 | [#71626](https://github.com/anomalyco/opencode/issues/71626) | **Core：确定性 AI SDK 错误被误判为 unknown provider error 并重试** | 2 评论 | 错误分类缺陷导致本应快速失败的错误（如 UnsupportedFunctionalityError）触发无意义重试，浪费配额 |
| 10 | [#70361](https://github.com/anomalyco/opencode/issues/70361) | **`/goal` 插件 30 分钟空闲看门狗硬编码不可配** | 2 评论 | 长周期后台任务（数小时）被误判暂停，需暴露配置项支持企业级工作流 |

---

## 4. 重要 PR 进展（Top 10）

| # | PR | 类型 | 核心变更 | 关联 Issue |
|---|----|------|----------|------------|
| 1 | [#71655](https://github.com/anomalyco/opencode/pull/71655) | ✨ Feature | **移除 `gateway_discovery` 特性标志，正式发布 Gateway 模型发现**；任意自定义网关均可自动拉取模型列表 | #70197, #40524, #55354 |
| 2 | [#71652](https://github.com/anomalyco/opencode/pull/71652) | ♻️ Refactor | **LiteLLM 迁移至共享网关发现实现**，消除重复代码 | #70197 |
| 3 | [#71630](https://github.com/anomalyco/opencode/pull/71630) | 🐛 Fix | **`aisdk.ts` 中 `failure()` 仅处理 `APICallError`，其余确定性错误直接失败不再重试** | #71626 |
| 4 | [#71617](https://github.com/anomalyco/opencode/pull/71617) | 🐛 Fix | **移除 Node/undici 5 分钟空闲超时**，避免长流式请求被中途切断（路由层自有 900s chunkTimeout） | #71171 |
| 5 | [#71639](https://github.com/anomalyco/opencode/pull/71639) | 🐛 Fix | **Copilot Auto 启动即可用（无需等模型列表加载），会话标题清理** | #63331 |
| 6 | [#71648](https://github.com/anomalyco/opencode/pull/71648) / [#71654](https://github.com/anomalyco/opencode/pull/71654) | ✨ Feature | **TUI / Desktop 同步新增：Composer/Activity Capsule 实时显示运行中的图像/视频生成任务** | #71648 (session report) |
| 7 | [#71651](https://github.com/anomalyco/opencode/pull/71651) | 🐛 Fix | **Desktop 新会话自动应用该模型上次选择的速度（Fast/Standard）** | #71645 |
| 8 | [#71656](https://github.com/anomalyco/opencode/pull/71656) | 🐛 Fix | **Desktop 通用工具触发行可展开为卡片，显示完整输入/输出**，对齐 TUI 行为 | — |
| 9 | [#71647](https://github.com/anomalyco/opencode/pull/71647) | 🐛 Fix | **独立/托管 Server 重启后恢复视频生成任务**，匹配 `ServerFetch.serve` 行为 | #71646 |
| 10 | [#71635](https://github.com/anomalyco/opencode/pull/71635) | ✨ Feature | **Desktop 导出日志脱敏增强：覆盖带空格 Windows 路径、shell 参数、引擎版本** | #71533, #71544 |

---

## 5. 功能需求趋势

从 Issue 与 PR 双向信号提炼，社区当前最关注的四大方向：

1. **推理模型原生支持与稳定性**  
   - DeepSeek V4.1 Flash、Qwen3、gpt-6.3-astra 等新模型的 `reasoning_effort`、工具调用、finish_reason 适配问题高频出现（#55378, #71591, #71585, #71609）  
   - 需求：统一 Provider 层对 `reasoning` 字段的归一化、可配置 reasoning effort、思维链输出可视化

2. **Gateway / 多 Provider 聚合能力**  
   - #70197 / #71655 正式落地通用网关模型发现，后续诉求指向：  
     - 机密推理标准化（E2EE, OHTTP, Attestation）#71548  
     - 统一模型元数据（OpenRouter/HF 兼容）  
     - 免费/低成本模型工具调用链路打通 #68861

3. **Desktop / TUI 专业级交互体验**  
   - Diff 语法高亮 #71600、中文标点渲染 #7160

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI (Codewhale) 社区动态日报 | 2026-12-16

> 数据来源：`github.com/codewhale-hq/Codewhale` | 统计周期：过去 24 小时（截至 2026-12-16）

---

## 1. 今日速览
- **核心回归与严重性能问题并存**：v0.10.5 版本出现 **Agent 重复响应、重复规划** 严重回归（#7812），同时 Windows 平台曝出 **300+ `git.exe` 进程导致 CPU 饱和、桌面假死** 的致命性能问题（#7809）。
- **工具链一致性修复进入收尾**：针对 `prune_context` 工具“可发现但不可调度”及“污染缓存前缀”的核心缺陷（#7770, #7810），修复 PR #7797 已合入，工具调度与缓存安全隐患基本清理完毕。
- **Windows 兼容性专项交付**：#7804 修复插件快照只读、PowerShell 路径、Python 校验器等 3 项 Windows 阻塞性问题，已合并入主分支。

---

## 2. 版本发布
**无新版本发布**。当前主分支正在整合 v0.10.5 后的热修复与回归修复，建议关注后续 `v0.10.6` 或 `v0.11.0` 预发布。

---

## 3. 社区热点 Issues（Top 6 全收录，按严重度与关注度排序）

| # | Issue | 核心内容 | 重要性 & 社区反应 | 链接 |
|---|-------|----------|-------------------|------|
| **1** | **#7809** `300+ concurrent git.exe child processes saturate CPU on Windows` | Windows 下会话打开时狂刷 `git.exe` 子进程，CPU 1000%+，鼠标冻结，需手动杀进程恢复。 | 🔴 **P0 阻塞级**：可用性毁灭性打击，影响所有 Windows 用户。仅 1 条评论但极度紧急。 | [#7809](https://github.com/codewhale-hq/Codewhale/issues/7809) |
| **2** | **#7812** `v0.10.5 answers a single request multiple times and re-derives its plan on every step` | v0.10.5 回归：单次请求被多次回答，模型在工具调用间反复输出确认语并重新推理规划。 | 🔴 **P0 回归**：核心 Agent 循环逻辑失效，严重破坏用户体验与 Token 效率。新建即热。 | [#7812](https://github.com/codewhale-hq/Codewhale/issues/7812) |
| **3** | **#7770** `prune_context is discoverable but never dispatchable — loader/runner disagree on loaded state` | `prune_context` 工具元数据加载与运行时调度状态不一致，模型调用必报错并建议调用自己。 | 🟠 **P1 核心工具链**：上下文管理关键工具失效，已持续 5 天，4 条评论深度讨论，修复 PR #7797 已合。 | [#7770](https://github.com/codewhale-hq/Codewhale/issues/7770) |
| **4** | **#7810** `prune_context can invalidate the cached prefix and has no opt-out` | `prune_context` 无退出机制且会破坏缓存稳定前缀，导致上下文压缩后状态不一致。 | 🟠 **P1 架构隐患**：配合 #7770 看，暴露工具设计缺乏幂等性与缓存感知。新建 0 评论。 | [#7810](https://github.com/codewhale-hq/Codewhale/issues/7810) |
| **5** | **#7808** `Preview which messages /purge will remove` | `/purge` 命令随机移除确认消息（5次中5次/2次），需预览机制避免误删关键上下文。 | 🟡 **P2 体验优化**：用户反馈明确，涉及上下文控制可靠性，2 条评论讨论实现方案。 | [#7808](https://github.com/codewhale-hq/Codewhale/issues/7808) |
| **6** | **#7811** `security sweep 2026-12-16` (Bot) | 夜ly 安全扫描因缺少 `GITHUB_CODEWHALE_SECURITY_PAT` 受阻，CodeQL 告警未读取。 | 🟢 **运维风险**：安全管线断裂，需补全凭证恢复自动化扫描。 | [#7811](https://github.com/codewhale-hq/Codewhale/issues/7811) |

---

## 4. 重要 PR 进展（精选 8 个，已合并/关闭为主，反映当前交付重心）

| # | PR | 类型 | 核心变更 | 状态 | 链接 |
|---|----|------|----------|------|------|
| **1** | **#7804** | **Fix (Windows)** | 修复 3 项 Win 阻塞：插件快照只读 ACL 导致退役失败、PowerShell 不在 PATH 导致启动失败、Python 版本检查器兼容性。 | ✅ **Closed/Merged** | [#7804](https://github.com/codewhale-hq/Codewhale/pull/7804) |
| **2** | **#7801** | **Fix (Runtime/ACP)** | ACP 轮次现接收工作区绑定的线程 Hook 执行器，阻塞式 `tool_call_before` Hook 可在文件变更前拦截调用。 | ✅ **Closed/Merged** | [#7801](https://github.com/codewhale-hq/Codewhale/pull/7801) |
| **3** | **#7799** | **Fix (Engine)** | 子会话继承父会话的特性与工具控制：禁用 `write` 同步移除别名，`shell_tool=false` 递归生效。 | ✅ **Closed/Merged** | [#7799](https://github.com/codewhale-hq/Codewhale/pull/7799) |
| **4** | **#7797** | **Fix (Tools)** | **修复 #7770 后遗症**：模糊建议排除精确匹配的目录工具名，防止“工具存在但被策略拦截”却被建议重试的自引用循环。 | ✅ **Closed/Merged** | [#7797](https://github.com/codewhale-hq/Codewhale/pull/7797) |
| **5** | **#7805** | **Fix (TUI)** | 区分“技能历史”上下文与“目录预览”Token 计数，Doctor 诊断明确无实时会话历史，文档同步更新。 | ✅ **Closed/Merged** | [#7805](https://github.com/codewhale-hq/Codewhale/pull/7805) |
| **6** | **#7800** | **Docs (i18n/zh)** | 更新 19 个中文文档页：覆盖桌面应用、术语统一（智能体/提供商/工作流/运行时）、AI 互校+人工审阅流程。 | ✅ **Closed/Merged** | [#7800](https://github.com/codewhale-hq/Codewhale/pull/7800) |
| **7** | **#7764** | **Feat (Session)** | **会话级角色**：会话可启动时注入命名身份（如“代码评审员”），固化于缓存稳定前缀 `Blocks[0]`，不赋予权威。 | 🟢 **Open/Review** | [#7764](https://github.com/codewhale-hq/Codewhale/pull/7764) |
| **8** | **#7683/7773/7681/7644/7645** | **Chore (Deps)** | 批量依赖升级：Rust toolchain 1.100→1.120、Wrangler 4.161→4.169、GT 翻译库、发布 Action 等。 | ✅ **Closed/Merged** | [搜索 dependabot](https://github.com/codewhale-hq/Codewhale/pulls?q=author%3Adependabot%5Bbot%5D+is%3Aclosed) |

---

## 5. 功能需求趋势（从 Issues & PR 提炼）

1.  **会话与上下文精细化控制**  
    - `#7764` Session Roles（会话角色）、`#7808` Purge Preview（清理预览）、`#7805` Skills History 可视化分离。  
    - **趋势**：从“自动管理”转向“可观测、可干预、可审计”的上下文工程能力。

2.  **多平台原生稳定性（Windows 优先补课）**  
    - `#7809` 进程泄漏、 `#7804` 文件锁/PATH/解释器三连击。  
    - **趋势**：Windows 不再是二等公民，CI/CD 需包含真实 Windows 环境压测。

3.  **Agent 运行时确定性与可组合性**  
    - `#7812` 重复规划回归、 `#7801` ACP Hook 阻塞能力、 `#7799` 子会话策略继承。  
    - **趋势**：构建可预测、可拦截、可嵌套的 Agent 执行模型。

4.  **工具系统契约化**  
    - `#7770`/`#7810`/`#7797` 围绕 `prune_context` 的 Loader/Runner 状态一致、缓存安全、建议去重。  
    - **趋势**：工具元数据、调度策略、缓存副作用需显式契约化，避免隐性耦合。

5.  **文档与本地化工程化**  
    - `#7800` 19 页中文文档 AI 起草+AI 校验+人工审阅流程固化。  
    - **趋势**：多语言文档维护纳入标准化流水线。

---

## 6. 开发者关注点与痛点总结

| 痛点/需求 | 典型证据 | 影响面 | 建议行动 |
|-----------|----------|--------|----------|
| **Windows 可用性危机** | #7809 桌面级假死、#7804 连环修复 | 所有 Windows 开发者 | 1. 立即回滚/热修复 git 进程管理逻辑 2. 增加 Windows 压测门禁 |
| **v0.10.5 核心回归** | #7812 重复回答/重复规划 | 全平台最新版用户 | 定位为 `v0.10.5` Blocker，需发布 `v0.10.6` 紧急修复版 |
| **工具调度与缓存不一致** | #7770/#7810 `#7797` 修复链 | 依赖上下文压缩的长任务用户 | 引入工具注册表状态机测试，强制 Loader/Runner 共享单一真相源 |
| **ACP/Hook 扩展能力落地** | #7801 阻塞 Hook、#7799 策略继承 | 插件/IDE 集成开发者 | 完善 ACP Hook 文档与最佳实践，提供子会话隔离示例 |
| **安全管线断裂** | #7811 CodeQL 扫描受阻 | 供应链安全

</details>

---
*本日报由 [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar) 自动生成。*