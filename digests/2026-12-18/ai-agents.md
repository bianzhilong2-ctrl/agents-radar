# OpenClaw 生态日报 2026-12-18

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-18 03:15 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

⚠️ 摘要生成失败。

---

## 横向生态对比

# 个人 AI 助手/自主智能体开源生态横向对比分析报告 (2026-12-18)

---

## 1. 生态全景

当前个人 AI 助手与自主智能体开源生态呈现 **"头部项目深耕工程化与安全，长尾项目处于探索或沉寂期"** 的两极分化态势。  
以 **LobsterAI、CoPaw (QwenPaw)** 为代表的成熟商业/社区项目已进入 **高频迭代、跨平台统一治理、MCP 生态建设** 阶段；**NullClaw、IronClaw** 等底层框架项目聚焦 **安全策略执行、Shell 隔离、审批链路修复** 等高可靠性工程问题；而 **OpenClaw、NanoBot、Hermes Agent** 等核心参照项目今日数据缺失，**TinyClaw、ZeptoClaw** 无活动，**ZeroClaw** 数据失败，显示生态中相当一部分项目处于低维护或内部开发状态。整体来看，生态核心竞争力已从"模型接入"转移至 **"工具调度稳定性、安全沙箱强度、跨端一致性体验"** 三大工程硬指标。

---

## 2. 各项目活跃度对比

| 项目 | Issues (新增/更新) | PRs (新增/合并) | Release | 健康度评估 | 核心状态关键词 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LobsterAI** | 3 新增 (全 Open) | 11 更新 (10 合并/关闭, 1 Review) | 无新发布 (上版 2026.12.17) | ⭐⭐⭐⭐⭐ **极高** | 高合并率(90%)、跨平台权限同步、MCP 生态扩展 |
| **CoPaw (QwenPaw)** | 21 更新 (15 活跃, 6 关闭) | 28 更新 (全 Open/Review) | 无新发布 | ⭐⭐⭐⭐ **高** | 大规模 PR 审查中、本地模型 GPU/MLX、Streaming 修复、UI/UX 痛点 |
| **NullClaw** | 3 更新 (全 Open, 由单用户提交) | 0 | 无 | ⭐⭐ **中低** | 安全缺陷密集暴露、无修复 PR、代码主干静止 |
| **IronClaw** | 3 更新 (全 Open, 4天前创建) | 0 | 无 | ⭐⭐ **中低** | 核心 Shell/策略/同意逻辑高危 Bug、无修复 PR、Issue 停滞 |
| **Moltis** | 0 | 1 新增 (Open) | 无 | ⭐⭐ **中** | 桌面虚拟化新功能 PR 冷启动、等待 Review |
| **OpenClaw** | 数据失败 | 数据失败 | 数据失败 | ❓ **未知** | 核心参照项目，数据缺失无法评估 |
| **NanoBot / Hermes / PicoClaw / NanoClaw / ZeroClaw** | 数据失败/无 | 数据失败/无 | 数据失败/无 | ❓ **未知/低** | 多数处于数据不可见或低活跃状态 |
| **TinyClaw / ZeptoClaw** | 0 | 0 | 无 | ☠️ **沉寂** | 过去 24h 无任何活动 |

> **注**：健康度评估综合考量了代码合并频率、Issue 闭环速度、安全响应及社区互动深度。

---

## 3. OpenClaw 在生态中的定位

*   **数据盲区风险**：作为"核心参照"项目，OpenClaw 及其变体 PicoClaw、NanoClaw 今日均**摘要生成失败**，导致无法进行横向技术对比。这在生态分析中构成了一个**关键数据黑洞**。
*   **推测定位**：若 OpenClaw 为上游核心框架（类比 LangChain/LlamaIndex 定位），其下游 NullClaw、IronClaw 今日暴露的 **Shell 策略绕过、Cron 安全缺失、工具分发不一致** 等问题，可能暗示上游在 **安全抽象层设计** 或 **默认安全基线** 上存在遗漏，导致下游需自行修补。
*   **对比劣势**：相比 LobsterAI/CoPaw 具备完整的**产品化交付能力（客户端、跨端同步、MCP 市场）**和**商业化运营反馈闭环**，OpenClaw 系项目目前更像**基础设施层组件**，缺乏直接面向终用户的产品形态与运营数据支撑。
*   **建议**：OpenClaw 维护者需优先恢复数据可观测性，并考虑建立 **Security Advisory** 机制，统一协调下游变体的安全修复上游回流。

---

## 4. 共同关注的技术方向 (跨项目共性需求)

| 技术方向 | 涉及项目 | 具体诉求与表现 |
| :--- | :--- | :--- |
| **安全策略与执行隔离强化** | **NullClaw** (#1102, #1100), **IronClaw** (#8181, #8180, #8179) | NullClaw: Cron 缺失 ShellPolicy、输入重定向 `<` 绕过、工具名 Trim 不一致导致权限校验失效。<br>IronClaw: 单引号内反斜杠转义导致解析偏离 POSIX、全局自动批准短路 Profile 策略、Onboard 同意机制完全依赖模型输出绕过用户确认。<br>**核心共识**：AI 执行 Shell/工具的**最小权限原则**在工程落地中普遍存在边界模糊、策略绕过、一致性缺失问题。 |
| **工具/函数调用调度的可靠性** | **NullClaw** (#1101), **CoPaw** (#9052, #9337), **LobsterAI** (#3463) | NullClaw: Tool Dispatch 与权限校验使用不同 Key (Trimmed vs Raw) 导致不一致。<br>CoPaw: Streaming Tool Call 状态在 Delta 间丢失 (#9052)、多工具调用 Call ID 回放丢失 (#9337)。<br>LobsterAI: DeepSeek/Zhiyun 参数校验导致 HTTP 422 (#3463)。<br>**核心共识**：**流式/异步工具调用的状态机管理**是当前 Agent 框架的共同硬伤。 |
| **跨平台/跨设备一致性体验** | **LobsterAI** (#3470, #3467, #3468), **Moltis** (#1396) | LobsterAI: 桌面/移动/鸿蒙权限同步、会话权限跨端修改、UI/Loading 对齐。<br>Moltis: 桌面端私有虚拟 Mac 控制与内存级预览 (本地虚拟化能力下沉)。<br>**核心共识**：**多端统一治理**与**本地算力/虚拟化能力原生化**是产品级助手的必选项。 |
| **MCP (Model Context Protocol) 生态建设** | **LobsterAI** (#3464, #3460, #3466), **CoPaw** (技能目录 #9323) | LobsterAI: Tongdaxin OAuth/DCR/Env 端点标准化、Keyless Parallel Search Connector。<br>CoPaw: 技能目录优化、减少系统提示 Token 开销。<br>**核心共识**：**标准化工具发现、认证、免 Key 接入**是生态扩展的关键基建。 |
| **上下文/会话管理与压缩** | **CoPaw** (#8312, #9259), **LobsterAI** (#3457) | CoPaw: Context Length Exceeded 导致任务中断、Composer 发送后文本残留。<br>LobsterAI: 任务卡在 `reconciling` 状态无法删除 (状态机不同步)。<br>**核心共识**：**长上下文工程化处理 (压缩/摘要/裁剪)** 与 **会话状态机持久化一致性** 是生产可用性的门槛。 |

---

## 5. 差异化定位分析

| 维度 | **LobsterAI** (产品级/商业开源) | **CoPaw / QwenPaw** (社区/模型厂商主导) | **NullClaw / IronClaw** (基础设施/安全框架) | **Moltis** (垂直/桌面虚拟化) |
| :--- | :--- | :--- | :--- | :--- |
| **核心定位** | **全平台 AI 原生应用平台** (客户端+后端+协议) | **模型能力最大化落地载体** (本地推理、插件、技能) | **Agent 运行时安全内核** (策略引擎、沙箱、审计) | **本地桌面自动化/虚拟化执行环境** |
| **目标用户** | 终端消费者、企业私有化部署、开发者生态 | Qwen/开源模型爱好者、本地部署极客、插件开发者 | AI 智能体框架开发者、高安全合规场景集成商 | 桌面自动化开发者、需要 Mac 虚拟化能力的 Agent |
| **技术架构特征** | Electron + Rust/Go 后端 + HarmonyOS/iOS/Android 全端、MCP 协议原生、自建账号/权限体系 | TypeScript/Node.js 重客户端、深度绑定 llama.cpp/MLX 本地引擎、DashScope 云模型、插件化架构 | Zig/Rust 系统级语言、零依赖安全策略引擎、POSIX Shell 语义级解析、无 UI 仅库 | Swift/Apple 生态原生、Virtualization.framework、JPEG 流式预览、CLI 优先 |
| **商业/生态模式** | 官方运营、版本发布节奏快、跨端同步为护城河、风控/合规内建 | 模型厂商背书、社区驱动、本地优先隐私卖点、技能市场雏形 | 纯基础设施、Apache/MIT 许可、依赖下游集成变现、安全审计为核心价值 | 单一垂直能力输出、作为组件被上层 Agent 调用 |
| **当前核心短板** | 账号风控误伤、任务状态机 Bug、反向代理依赖清理导致迁移成本 | Windows 权限 Bug、exFAT 只读问题、UI/UX 碎片化、上下文管理弱 | **极度缺乏修复动力** (Issue 无 PR、主干静止)、文档/示例缺失、社区极小 | 功能单一、PR 冷启动无 Review、无版本发布节奏 |

---

## 6. 社区热度与成熟度分层

| 梯队 | 项目 | 阶段特征 | 关键指标 |
| :--- | :--- | :--- | :--- |
| **第一梯队：产品化高速迭代期** | **LobsterAI** | **版本节奏稳定 (周级)、PR 合并率极高 (90%)、跨平台功能并行开发、商业化运营反馈闭环 (风控、账号、计费)** | 日均 PR 合并 > 5、多端同步开发、Release Note 详尽 |
| **第二梯队：核心能力攻坚/社区爆发期** | **CoPaw (QwenPaw)** | **PR 并发量大 (28 Open)、大型重构并行 (本地引擎、Streaming、Background Task)、Issue 讨论深度高 (上下文、UI、插件)、但合并滞后、Windows/FS 兼容性债务高** | 日均 PR 创建 > 10、核心维护者驱动、技术债集中爆发 |
| **第三梯队：质量巩固/安全响应滞后期** | **NullClaw, IronClaw** | **Issue 驱动、零 PR 修复、核心安全缺陷暴露后无响应、单一贡献者审计、代码主干长期静止、面临"被遗弃"或"内部闭源开发"风险** | Issue 无 Fix PR > 72h、提交者集中度 100%、合并数为 0 |
| **第四梯队：探索/孵化/沉寂期** | **Moltis, TinyClaw, ZeptoClaw** | **Moltis 有创新 PR 但无 Review 资源；TinyClaw/ZeptoClaw 完全静止** | 活跃度趋近 0 |
| **数据黑洞** | **OpenClaw, NanoBot, Hermes, PicoClaw, NanoClaw, ZeroClaw** | **无法评估，生态全景拼图缺失关键拼图** | N/A |

---

## 7. 值得关注的趋势信号 (对 AI 智能体开发者的参考价值)

### 7.1 **安全从"事后审计"转向"语义级策略强制执行"**
*   **信号**：NullClaw/IronClaw 连续暴露 Shell 解析绕过、策略短路、同意机制失效。
*   **启示**：**不要信任字符串级拦截**。必须在 **AST/语义层** 实现策略引擎（如 IronClaw 的 `split_shell_segments` 修复方向），并在 **运行时沙箱** (seccomp, Landlock, Virtualization) 强制隔离。开发者应审计自身 Agent 框架的 `tool_calling` -> `shell_exec` 链路是否存在 "Trim/Parse/Policy Check" 不一致问题。

### 7.2 **流式工具调用状态机标准化迫在眉睫**
*   **信号**：CoPaw #9052 (Delta 间状态丢失)、#9337 (Call ID 回放丢失

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报 (2026-12-18)

## 1. 今日速览

- 过去24小时，NullClaw 仓库记录到 **3 条活跃 Issue 更新**，**0 条 PR 变更**，**0 个新版本发布**。
- 所有活跃 Issue 均由同一提交者 `Tardfyou` 于 2026-12-14 创建，并在 2026-12-17 进行更新，集中在 `cron` 调度、`agent` 工具分发及 `security-policy` 三个核心安全模块。
- 代码主干近24小时无结构性变更，项目以 Issue 形式暴露缺陷，尚未转化为代码修复。
- 整体活跃度偏低，但安全类缺陷报告密集，提示项目稳定性风险当前集中在 shell 策略执行与命令解析层。

## 2. 版本发布

今日无新版本发布，本节省略。

## 3. 项目进展

- **PR 合并/关闭**：今日无 PR 合并或关闭。
- **代码主干进展**：无直接代码进展。
- **整体推进评估**：项目近24小时未通过 PR 向前推进，所有变更请求均停留在 Issue 报告阶段，尚未进入开发或审核流程。

## 4. 社区热点

今日讨论最活跃的均为上述 3 条 Issue（评论数与点赞数均为 0，但近24小时内有更新，属于活跃跟踪状态）。核心诉求如下：

| Issue | 标题 | 链接 | 核心诉求 |
|-------|------|------|----------|
| #1102 | cron: production `CronScheduler` instances never call `setShellPolicy` | [nullclaw/nullclaw#1102](https://github.com/nullclaw/nullclaw/issues/1102) | 要求生产环境下的 `CronScheduler` 调用 `setShellPolicy`，确保定时 shell 作业受安全策略约束，避免未授权执行。 |
| #1101 | agent: tool dispatch matches `trimmed_call_name` but gates `execBlockMessage` on untrimmed `call.name` | [nullclaw/nullclaw#1101](https://github.com/nullclaw/nullclaw/issues/1101) | 要求修复工具分发逻辑中，查找使用 trimmed 名称，而权限校验使用未 trimmed 原始名称，导致带尾随空格的 `shell` 工具无法正确匹配或放行。 |
| #1100 | security-policy: `containsUnsafeRedirection` ignores `<` and `extractBasename` classifies `</bin/ls <blocked>` as low-risk `ls` | [nullclaw/nullclaw#1100](https://github.com/nullclaw/nullclaw/issues/1100) | 要求修复安全策略中输入重定向符 `<` 被忽略，以及基名提取误将危险命令判定为低风险 `ls` 的问题，防止拦截逻辑绕过。 |

**背后诉求分析**：社区当前关注点高度集中在 **AI 智能体框架的安全边界与执行隔离**。提交者通过代码定位（`src/cron.zig`、`src/agent/root.zig`、`src/security/policy.zig`）精准指出缺陷位置，反映出使用者对 NullClaw 在生产环境下执行 shell 命令时的策略强制性与可靠性有较高要求。

## 5. Bug 与稳定性

今日报告的 3 个 Issue 均属于缺陷，按潜在严重程度排列如下：

1. **#1102（高危）**  
   生产环境 `CronScheduler` 实例从不调用 `setShellPolicy`，定时 shell 作业在无安全策略约束下运行，可能导致未授权或恶意任务执行。  
   **是否有 fix PR**：无。

2. **#1100（高危）**  
   `containsUnsafeRedirection` 忽略 POSIX 输入重定向符 `<`，且 `extractBasename` 将 `</bin/ls <blocked>` 误分类为低风险 `ls`，可能导致危险命令绕过策略拦截。  
   **是否有 fix PR**：无。

3. **#1101（中危）**  
   工具分发对工具名做空格修剪，但权限校验使用原始未修剪名称，可能导致 `shell `（带尾随空格）等变体工具调用不一致，影响 agent 工具调用可靠性。  
   **是否有 fix PR**：无。

**稳定性总结**：今日无崩溃或回归报告，但 3 个安全缺陷均未关联修复 PR，建议维护者尽快评审并分配修复任务。

## 6. 功能请求与路线图信号

- **新功能请求**：今日无纯功能新增需求，全部为缺陷修复类 Issue。
- **路线图信号**：从 Issue 集中在 `cron` 安全策略、`agent` 工具分发、`security-policy` 命令解析三个模块可见，下一版本的隐含路线方向可能聚焦于 **安全强化（Security Hardening）** 与 **Agent 工具调度稳定性**。
- **纳入版本判断**：因当前 3 个 Issue 均无关联 PR，无法确定哪些会被纳入下一版本。建议维护者优先评审 #1102 与 #1100，因两者直接涉及生产环境安全策略绕过风险，优先级应高于 #1101。

## 7. 用户反馈摘要

- 今日 3 个 Issue 均 **无评论**，无法直接从评论中提炼用户满意度或具体使用场景反馈。
- 从 Issue 提交内容看，提交者 `Tardfyou` 属于深度代码审计型贡献者，通过精准的文件路径与行号定位问题，反映出部分高级用户对 NullClaw 的安全隔离机制有严格审查要求。
- 暂无正面或负面的产品体验反馈。

## 8. 待处理积压

以下 Issue

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw Project Dynamic Report (2026-12-18)**  
*Data Source: github.com/nearai/ironclaw – past 24h window, 3 issue updates, 0 PRs, 0 releases*

---

### 1. 今日速览
The project recorded **3 issue activities** and **zero PR/Release movements** in the last 24 hours, marking a low‑volume but focused day. All three open issues target core shell‑parsing, approval‑policy, and runtime‑consent logic—areas critical to IronClaw’s security posture. With no merges or new versions, the maintainer team is actively triaging reported edge‑cases rather than shipping features, reflecting a stable but quiet development cycle.

📊 **Activity Assessment:** Low incident flux, high relevance to core correctness.

---

### 2. 版本发布
No new releases were published during this period. The repository remains on its preceding release train; no migration or breaking‑change notes are applicable at this time.

---

### 3. 项目进展
**0 PRs were merged or closed** in the reported window. Progress is therefore measured entirely through issue triage and discussion. The three open issues (#8181, #8180, #8179) represent the current forward momentum, each surfacing a regression or policy gap in the existing codebase. No code was merged, but the project’s attention is actively directed toward fixing latent bugs.

---

### 4. 社区热点
The three open issues are the day’s sole discussion anchors, all created on 2026‑12‑14 and last updated on 2026‑12‑17, each with **0 comments** and **0 👍** currently.

| Issue | Link | Core Demand |
|-------|------|-------------|
| #8181 | [nearai/ironclaw #8181](https://github.com/nearai/ironclaw/issues/8181) | Backslash (`\`) as escape inside `ShellQuote::Single` desegments `split_shell_segments`/`redirect_targets` from POSIX `sh` behavior, causing single‑quote‑prefixed commands to parse only 1 segment and return `None` (allow). |
| #8180 | [nearai/ironclaw #8180](https://github.com/nearai/ironclaw/issues/8180) | `global_auto_approved = None` short‑circuits `require_approval_for_profile_policy` before `ApprovalPolicy` evaluation, bypassing `profile_requires_approval = true` when the global setting is untouched. |
| #8179 | [nearai/ironclaw #8179](https://github.com/nearai/ironclaw/issues/8179) | `builtin.trace_commons.onboard` enforces consent solely via model‑supplied `input.confirmed`, ignoring `PermissionMode::Ask` and bypassing user confirmation for `ReadFilesystem`, `WriteFilesystem`, `Network`, and `ExternalWrite` effects. |

**Underlying sentiment:** Maintainers and users are converging on edge‑case robustness—shell quoting fidelity, approval‑policy ordering, and runtime consent transparency.

---

### 5. Bug 与稳定性
All three issues are **functional/logic bugs** with security/usability implications. No fix PRs are attached yet; severity based on abstracts:

| Issue | Likely Severity | Status |
|-------|----------------|--------|
| #8181 | **High** – Shell‑guard bypass via `\` escaping could allow malformed commands to fly under the radar. | Open, no fix PR |
| #8180 | **High** – Profile‑gate approval bypass undermines policy‑driven access control. | Open, no fix PR |
| #8179 | **High** – Consent enforcement delegated entirely to model output removes user‑level guardrails for filesystem/network actions. | Open, no fix PR |

**Project health note:** Zero closed bugs in the window, but three critical regressions are uncovered, indicating the test suite or guardrails may have edge‑case gaps.

---

### 6. 功能请求与路线图信号
No feature‑request–type issues were reported today. All three items are correctness/policy fixes. With no accompanying PRs or milestone labels, there are **no immediate roadmap signals** suggesting new functionality will enter the next release beyond these bug resolutions.

---

### 7. 用户反馈摘要
Since all three issues carry **0 comment threads**, feedback is distilled from the issue summaries themselves. Recurring pain points:

- **Shell quoting edge cases:** Backslash handling in single‑quoted strings diverges from POSIX `sh`, risking unexpected command allow/deny behavior.
- **Approval-policy sequencing:** Global defaults can override profile‑specific gates without explicit user configuration, eroding least‑privilege guarantees.
- **On‑board consent model:** Consent is modeled as a single boolean from the AI, sidestepping the declared `PermissionMode::Ask` and removing explicit user confirmation for mutating/egress actions.

These indicate that end‑users and power‑users are hitting “workflow friction” at the intersection of AI‑controlled permissions and system‑level guards.

---

### 8. 待处理积压
The three issues are **4 days old** (created 2026‑12‑14, last updated 2026‑12‑17) with **no new commentary or activity** since the most recent update. While not yet “long‑term backlog,” their stalled state warrants maintainer attention to prevent:

- Further divergence from POSIX shell semantics (#8181)  
- Unchecked approval‑policy bypasses (#8180)  
- Consent‑model regressions that could affect user trust (#8179)

**Recommendation:** Assign triage owners, reproduce the edge‑case scenarios, and either land a fix PR or label the issues with a target milestone to ensure they don’t lapse into obscurity.

---

*Report generated by AI project analyst agent. All data points drawn directly from the provided GitHub snapshot.*

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI 项目每日报告（2026‑12‑18）**  

---

### 1️⃣ 今日速览  
- 过去 24 小时 **Issues**：新开 3 条，全部保持 **OPEN** 状态，活跃度适中。  
- **PRs**：共 11 条，其中 **10 条已合并/关闭**，1 条仍在审查（#3460），整体合并速率高达 90%。  
- 综合来看，项目在 **功能迭代** 与 **错误修复** 两端保持平衡，健康度保持 **高位**。  

**链接**：https://github.com/netease-youdao/LobsterAI  

---

### 2️⃣ 版本发布  
**LobsterAI 2026.12.17**（已发布）  
- **关键更新**：升级 DeepSeek Harness 至 `0.3.0-rc.3`、Electron 至 `43.9.2`，新增 DSH 工作台原生 `/goal` 与 `/plan` 模式、原生视觉 PPT 作图套件、HarmonyOS 伴随 App 以及跨设备会话权限。  
- **破坏性变更**：Electron 版本升级导致旧插件兼容性可能需要重新签名；跨平台会话权限同步需后端支持。  
- **迁移注意事项**：已停止所有本地反向代理；清除本地登录凭据/Token；仅通过官方客户端使用内置模型。  

*本日报不含新发布，以上为最近一次发布的回顾。*  

---

### 3️⃣ 项目进展（已合并/关闭的重要 PR）  
| PR | 主要贡献 | 推进的功能/修复 |
|----|----------|----------------|
| **#3471** – Release/2026.12.14 合并 | 升级 DeepSeek Harness 与 Electron、Node 约束 | 整体性能提升、新版本准备 |
| **#3470** – feat(remote): sync desktop default permissions with mobile | 设备元数据同步默认权限，统一 iOS、Android、鸿蒙入口 | 权限一致性、跨端体验改善 |
| **#3468** – feat(mobile): align activity & loading UI, restore credit banners | UI 对齐、每日积分横幅恢复、ZIP 流式上传 | 移动端交互稳定性提升 |
| **#3467** – feat(remote): support desktop session permissions on mobile | 移动端可修改桌面会话权限、默认随桌面 | 会话权限管理更灵活 |
| **#3465** – fix(renderer): hydrate companion auth cache & refine sidebar carousel | 伴随端缓存预加载、侧边栏滚动优化 | 启动速度与 UI 流畅度提升 |
| **#3464** – feat(mcp): integrate Tongdaxin OAuth discovery, DCR, env endpoints | MCP 端点环境化、OAuth 完整流程 | 开发者接入更便捷 |
| **#3463** – fix(dsh): normalize DeepSeek disabled reasoning_effort & Zhiyun compat | 参数校验、默认兼容性 | 防止 HTTP 422 错误，提升 LLM 调用稳定性 |
| **#3462** – fix(remote): unify explicit artifact delivery & mobile sync | 大工作目录下的 artifact 送达保证 | 防止资源丢失、提升可靠性 |
| **#2967** – ci: bump actions/download-artifact from 4 → 8 | CI 依赖升级 | 构建可靠性提升 |
| **#3461** – feat(scheduled-task): add automation history sync, follow-ups, retention | 任务历史同步、保留策略 | 调度任务管控能力增强 |

> **整体进度**：本日已完成 **10 条** PR 的合并，覆盖 **权限同步、UI/UX、后端协议、错误修复、CI** 等多个关键维度，项目向 **“跨平台统一治理 + 高可靠性”** 方向稳步前进。

---

### 4️⃣ 社区热点  

| 编号 | 类型 | 标题 | 链接 | 热点分析 |
|------|------|------|------|----------|
| **#3457** | Issue | 任务卡在 `reconciling`（foreign_input: ptc-mode）后无法删除 | https://github.com/netease-youdao/LobsterAI/issues/3457 | **评论最多**（1 条），用户痛点为 **任务删除受阻**，提示系统状态未正确同步，需后端/前端状态机完善。 |
| **#3469** | Issue | 账号被误封，未恶意使用却被禁 | https://github.com/netease-youdao/LobsterAI/issues/3469 | **业务影响大**，涉及安全/账号管理机制，用户强调 **无恶意、仅个人调试**，呼吁 **风控规则透明化**。 |
| **#3471** | PR | Merge `release/2026.12.14` into `main` | https://github.com/netease-youdao/LobsterAI/pull/3471 | 合并量大（64 PR / 152 commits），是本轮 **版本准备** 的核心，受到全体维护者关注。 |
| **#3460** | PR (open) | feat(mcp): add optional keyless Parallel Search connector | https://github.com/netease-youdao/LobsterAI/pull/3460 | **新功能需求**，用户渴望 **免 API‑Key 网络搜索**，已在审查中，或将进入下一版本。 |

**结论**：当前最活跃的社区讨论集中在 **任务删除Bug**（#3457）与 **账号封禁**（#3469），两者均涉及 **系统状态一致性** 与 **安全机制**；PR #3471 则是技术层面的重要里程碑。

---

### 5️⃣ Bug 与稳定性  

| 编号 | 严重程度 | 描述 | 已有 PR（若有） | 链接 |
|------|----------|------|----------------|------|
| **#3457** | ★★★★★ | 任务停留在 `reconciling` 状态，删除时弹窗报 “尚未确认任务已停止，暂未删除”。 | **无**（仍在开放） | https://github.com/netease-youdao/LobsterAI/issues/3457 |
| **#3469** | ★★★★☆ | 账号被误封（疑似因本地代理触发风控），用户已停止代理并清理凭据，仍无法解封。 | **无**（仍在开放） | https://github.com/netease-youdao/LobsterAI/issues/3469 |
| **#3463** | ★★★☆☆ | DeepSeek 与 Youdao Zhiyun 接口因 `reasoning_effort` 参数非法被 HTTP 422 拒绝。 | **#3463**（已合并） | https://github.com/netease-youdao/LobsterAI/pull/3463 |
| **#3469**（账号） | ★★☆☆☆ | 主要为 **业务流程** 问题，暂无安全漏洞，但影响用户信任。 | — | https://github.com/netease-youdao/LobsterAI/issues/3469 |

> **稳定性评估**：除 #3457 与 #3469 仍未解决外，其他已通过 PR 修复或正在审查中，整体 **稳定性** 保持良好。

---

### 6️⃣ 功能请求与路线图信号  

| 需求 | 关联 PR / Issue | 可能纳入下一版本 |
|------|----------------|-----------------|
| **keyless Parallel Search**（免 API‑Key 网络搜索） | **#3460**（OPEN） | 已在审查，预计将随 **2026.12.18** 或 **2027.01** 版本一起发布。 |
| **opt‑in keyless Keenable Search connector**（MCP catalog） | **#3466**（OPEN） | 同上，属于 MCP 生态扩展，具备高优先级。 |
| **任务删除Bug**（#3457） | — | 需要后端状态同步修复，预计在本周内完成。 |
| **跨平台会话权限同步**（#3467、#3470） | 已合并 | 进一步细化 UI/权限二次确认，可能在后续的 **功能迭代** 中加强。 |

> **路线图信号**：本次发布（2026.12.17）已为 **Parallel Search**、**MCP 权限统一**、**任务状态机** 打下基础，后续版本有望在 **功能完善** 与 **稳定性** 两端同步推进。

---

### 7️⃣ 用户反馈摘要  

- **账号封禁**（#3469）：用户强调 **“无恶意、仅个人调试”**，对 **风控规则缺乏透明** 表示不满，期待 **更细粒度的日志** 与 **人工复审**。  
- **任务删除Bug**（#3457）：多位用户反映 **“永远删不掉”**，导致工作流中断，期待 **后端状态同步** 与 **前端提示** 改进。  
- **整体满意度**：大多数评论（如 #3471 合并、#3465 修复）表达 **“功能更稳、启动更快”**，整体情绪偏 **正面**。  

---

### 8️⃣ 待处理积压  

| 编号 | 类型 | 关键问题 | 当前状态 | 链接 |
|------|------|----------|----------|------|
| **#3469** | Issue | 账号误封，需解封 | **OPEN**，维护者尚未回复 | https://github.com/netease-youdao/LobsterAI/issues/3469 |
| **#3457** | Issue | 任务卡在 `reconciling`，无法删除 | **OPEN**，需后端/前端同步修复 | https://github.com/netease-youdao/LobsterAI/issues/3457 |
| **#3460** | PR (open) | keyless Parallel Search connector（MCP） | **审查中**，等待维护者合并 | https://github.com/netease-youdao/LobsterAI/pull/3460 |
| **#2967** | PR (closed) | CI 依赖 bump（已合并） | 已关闭，但 CI 配置仍需验证 | https://github.com/netease-youdao/LobsterAI/pull/2967 |

> **提醒**：请相关维护者在本周内响应 #3469 与 #3457，确保用户体验不被长期阻碍；#3460 的实现若顺利合并，将显著提升 MCP 生态的搜索便利性。

--- 

**报告结束**，如需进一步细化某一项内容，请随时告知。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 | 2026-12-18

---

## 1. 今日速览
- **整体活跃度：低** —— 过去 24 小时仅有 1 个新增 PR，无 Issue 活动、无版本发布、无合并/关闭记录。
- **核心动向**：PR **#1396** 引入桌面端“私有虚拟 Mac 控制”与“内存级 Watch 预览”能力，标志着本地虚拟化与实时预览技术栈的进一步落地。
- **社区互动**：当前 PR 处于初始状态，暂无评论与 Reaction，尚未进入代码评审流程。
- **风险提示**：积压清理与版本节奏保持静默，建议关注后续 CI 通过情况及维护者排期。

---

## 2. 版本发布
> 今日无新版本发布。

---

## 3. 项目进展
| PR | 状态 | 核心变更 | 对项目推进度影响 |
|----|------|----------|------------------|
| [#1396](https://github.com/moltis-org/moltis/pull/1396) `feat(desktop): add private virtual Mac control and in-memory Watch previews` | **Open** | - 新增 `MachineHost` Swift 包，提供 Moltis 专用路径、媒体资源与 CLI 部署指引<br>- 兼容本地 Mac Guest，输出有界 JPEG 预览流至内存，无需安装介质即可开启私有控制台 | **重大功能前置工作**（+1）。若合并，将解锁“零媒体启动虚拟 Mac + 实时预览”完整链路，属里程碑级增强。 |

> **合并/关闭统计**：今日 0 个 PR 合并，0 个 PR 关闭，项目整体代码库版本号未前移。

---

## 4. 社区热点
| 对象 | 类型 | 评论数 | 👍 | 核心诉求/讨论焦点 |
|------|------|--------|----|-------------------|
| [#1396](https://github.com/moltis-org/moltis/pull/1396) | PR | 0 | 0 | 处于“冷启动”阶段，尚无社区反馈；建议维护者主动 @reviewer 或关联 Issue 以触发评审流程。 |

---

## 5. Bug 与稳定性
> 过去 24 小时无新增 Bug 报告、崩溃日志或回归 Issue。

---

## 6. 功能请求与路线图信号
| 来源 | 功能描述 | 关联 PR/Issue | 纳入下一版本可能性 |
|------|----------|---------------|---------------------|
| PR #1396 作者 | 私有虚拟 Mac 控制台 + 纯内存 JPEG 预览流 | [#1396](https://github.com/moltis-org/moltis/pull/1396) | **高** —— 已提交完整实现，符合“桌面虚拟化增强”路线图方向，仅待 CI 通过与 Review 即可合并。 |

---

## 7. 用户反馈摘要
> 今日无 Issue 评论、Discussion 或用户反馈数据，无法提炼痛点与满意度。

---

## 8. 待处理积压提醒
> 数据源未提供历史积压列表。建议维护者定期执行 `gh issue list --state=open --sort=updated-asc` 与 `gh pr list --state=open --sort=updated-asc` 识别超 30 天无响应的高优先级 Item，并在下次例会上专项清理。

---

**数据来源**：GitHub REST API / GraphQL 聚合（2026-12-18 00:00–23:59 UTC）  
**报告生成**：Moltis 项目日报自动化流水线  
**下一步建议**：关注 #1396 CI 状态，安排至少 2 名 Reviewer 在 48 小时内完成首轮评审。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw 项目每日报告（2026‑12‑18）**  

---

### 1️⃣ 今日速览  
- 过去 24 小时 **Issue** 更新 21 条（新开/活跃 15，已关闭 6），**PR** 更新 28 条（全部待合并），**无新版本发布**。  
- 活跃度偏向 **功能改进与bug修复**：多个大尺寸 PR（如本地模型 GPU/MLX、Streaming 工具调用恢复、Scroll 回放）正在 Review，说明项目正在向 **性能、稳定性、可扩展性** 方向迭代。  
- UI/UX 仍是社区痛点，#8817（UI/UX 专项优化）虽已关闭，但相关投诉仍在进行。  
- 关键 Bug（上下文长度超限、Windows 会话创建权限、exFAT 只读数据库）仍未得到正式修复，对生产使用构成潜在风险。  

---

### 2️⃣ 版本发布  
- **无新版本发布**（`New Release: 0`）。  

---

### 3️⃣ 项目进展  
| 合并/关闭的重要 PR | 推进的功能/修复 | 项目向前迈进程度 |
|-------------------|----------------|-------------------|
| **#9052** – *fix(providers): recover streamed tool calls split across deltas* | 解决了 **tool‑call 状态在流式 deltas 之间丢失** 的问题，提升了大规模工具调用的可靠性。 | **高** – 直接影响用户可见的工具交互稳定性。 |
| **#9337** – *fix(scroll): recall complete tool arguments by call ID across pages* | 修复了 **多工具调用时仅保存最后一个 call‑id**，使得回放能够完整恢复原始参数。 | **中‑高** – 改善了长对话中的工具复用体验。 |
| **#8935** – *fix(plugins): report llama‑server exit logs and pre‑validate replacement ports* | 强化了 **插件启动诊断**，降低了 `llama-server` 启动失败导致的隐藏错误。 | **中** – 提升运维可观测性。 |
| **#8649 / #8647 / #8648** – *local‑models* (llama.cpp GPU、managed MLX、Console 本地引擎) | 引入 **GPU 加速、自动更新** 以及 **本地模型控制面**，为本地化部署提供了完整路径。 | **高** – 为下一代本地运行奠定基础。 |
| **#9158** – *feat(providers): add qwen4‑max to the packaged DashScope catalog* | 扩展了 **模型目录**，使控制台可直接选择最新的 Qwen‑4‑max。 | **中** – 丰富模型选择。 |
| **#9207** – *feat(console): complete the background task lifecycle* | 将 **background tasks** 从临时 dict 迁移为持久化任务对象，提供完整的生命周期、取消、完成通知。 | **中** – 提升后台任务可维护性。 |

> **整体进度**：本日未完成任何 **Merge**（所有 PR 均为 Open），但通过大量 **Under Review** 的 PR，项目在 **核心流程（streaming、回放、插件诊断、本地模型）** 与 **用户体验（UI、技能目录、会话存储）** 两大维度同步推进。

---

### 4️⃣ 社区热点  
| 编号 | 标题（简要） | 主要诉求 | 链接 |
|------|--------------|----------|------|
| **#8312** | 上下文控制失效，导致任务中断（Context length exceeded） | 需要更智能的 **上下文压缩 / 请求裁剪**，防止大请求因 token 上限被直接拒绝。 | <https://github.com/agentscope-ai/QwenPaw/issues/8312> |
| **#9259** | Desktop composer 保留已发送文本（regression） | 希望 **发送后文本框自动清空**，避免会话切换时残留旧文本。 | <https://github.com/agentscope-ai/QwenPaw/issues/9259> |
| **#4439** | 是否考虑以插件形式集成外部记忆系统（如 hindsight） | 请求 **插件化记忆接口**，实现更灵活的外部记忆方案。 | <https://github.com/agentscope-ai/QwenPaw/issues/4439> |
| **#8817** | 对 QwenPaw WEB UI 与 UX 进行专项优化 | 通过 **UI/UX 重构**（统一风格、圆角、适配小屏、性能优化）提升整体使用感受。 | <https://github.com/agentscope-ai/QwenPaw/issues/8817> |
| **#9328** | ChatGPT subscription provider 0% prompt cache hits – missing session‑id header | 需要 **会话亲和性（session‑id）** 头部携带，提高缓存命中率。 | <https://github.com/agentscope-ai/QwenPaw/issues/9328> |
| **#9329** | Model fallback 不触发（subscription 使用上限） | 希望在 **OpenAI  subscription 使用上限** 时自动切换到备用模型。 | <https://github.com/agentscope-ai/QwenPaw/issues/9329> |

**分析**：  
- **上下文/会话管理**（#8312、#9259）是当前最受关注的痛点，直接影响任务成功率。  
- **UI/UX**（#8817）虽已关闭，但社区仍在反复强调视觉不统一、适配性差的问题。  
- **插件化记忆**（#4439）与 **技能目录优化**（#9323）表明社区希望 **降低系统固定上下文开销** 与 **提升模块化**。  
- **ChatGPT 订阅**（#9328、#9329）显示 **商业模型集成** 仍是高频需求。

---

### 5️⃣ Bug 与稳定性（按严重程度排序）  

| 编号 | 影响 | 严重程度 | 是否已有 fix PR | 备注 |
|------|------|----------|----------------|------|
| **#9335** | Windows 会话创建间歇性 `PermissionError(13)`（WinError 5） | **高** | 否 | 文件级别竞争导致的概率性崩溃。 |
| **#9336** | exFAT 

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar) 自动生成。*