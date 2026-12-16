# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-16 10:37 UTC | Tools covered: 9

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

## Cross-Tool Comparison

**1. Ecosystem Overview**  
The AI‑CLI landscape in late 2026 is characterised by rapid, protocol‑centric iteration (MCP/ACP compliance, extension integrity, sandbox parity) and a parallel push toward richer agent‑centric experiences (sub‑agent reliability, role‑scoped sessions, backgrounding).  Tools are converging on cross‑platform parity (Windows/macOS/Linux), stronger security boundaries (trust models, credential handling), and finer‑grained cost/usage visibility.  While a handful of projects (Gemini, Qwen, Copilot) ship frequent releases, many open‑source assistants are driven by a high volume of issue/PR activity that signals intense community pressure for stability and usability.  

**2. Activity Comparison**  

| Tool (repo) | Issues (last 24 h) | PRs (last 24 h) | Release status (today) |
|-------------|-------------------|----------------|------------------------|
| **Gemini CLI** (google‑gemini/gemini‑cli) | 10 (top‑10 hot issues) | 10 (top‑10 PRs) | 3 releases (v0.76.0‑nightly, v0.75.0‑preview, v0.74.0 stable) |
| **GitHub Copilot CLI** (github/copilot‑cli) | 10 (top‑10 hot issues) | 10 (important PRs) | 3 patch releases (v1.0.128‑2 → ‑0) |
| **OpenCode** (anomalyco/opencode) | 10 (hot issues) | 10 (key PRs) | 0 releases |
| **DeepSeek TUI** (codewhale‑hq/Codewhale) | 6 (hot issues) | 9 (merged + open PRs) | 0 releases |
| **Qwen Code** (QwenLM/qwen‑code) | 10 (hot issues) | 10 (key PRs) | 4 releases (v0.30.3, v0.30.2, v0.30.2‑preview, v0.30.2‑nightly) |

*Tools without recent releases (OpenCode, DeepSeek) still show strong PR churn, indicating ongoing stabilization work.*  

**3. Shared Feature Directions**  

- **Sub‑agent / agent maturity** – backgrounding, settings inheritance, role‑scoped sessions, and reliable termination reasons appear across Gemini, Qwen, Copilot, and DeepSeek.  
- **Session & workspace management** – branching, fork‑to‑managed workflows, session row actions, and persistent model speed are requested in Qwen, OpenCode, Gemini, and DeepSeek.  
- **Configuration & trust** – extension integrity, permission overrides, trust‑model enforcement, and credential handling are common concerns for Gemini, Copilot, OpenCode, and DeepSeek.  
- **Cross‑platform parity** – Windows path handling, Wayland support, PowerShell/macOS startup speed, and Linux GPU detection are repeatedly raised in Gemini, Copilot, OpenCode, DeepSeek, and Qwen.  
- **Performance & latency** – long‑session degradation, context bloat, streaming cut‑offs, and resource leaks (e.g., git.exe processes) are recurring pain points across all tools.  
- **Usage & cost transparency** – dedicated usage reporting, credit tracking, and idle‑watchdog policies are emerging in Qwen, OpenCode, and Copilot.  

**4. Differentiation Analysis**  

- **Feature focus**: Gemini CLI emphasizes protocol hardening (MCP/ACP), AST‑aware navigation, and enterprise sandboxing; Copilot CLI centers on GitHub‑native integration, agent plugins, and credential management; OpenCode targets a full‑stack UI experience (TUI ↔ desktop) with session branching and permission granularity; DeepSeek TUI (via Codewhale) concentrates on Windows‑specific qualification, plugin ACLs, and agent re‑planning stability; Qwen Code blends SDK/CLI with mobile‑first UX, workspace defaults, and credit visibility.  
- **Target users**: Gemini and Qwen aim at developers building on large‑scale foundation models (enterprise or research); Copilot is tuned for GitHub workflows and CI/CD pipelines; OpenCode serves developers who prefer a unified TUI/desktop experience; DeepSeek serves power users of the Codewhale local LLM, especially on Windows; Qwen also appeals to mobile‑centric and SDK‑driven workflows.  
- **Technical approach**: Gemini leans on nightly/preview cycles with rapid protocol updates; Copilot delivers frequent patch releases to address auth regressions; OpenCode iterates via many merged PRs without a strict release cadence; DeepSeek’s activity is dominated by critical bug‑fix merges; Qwen balances SDK evolution with UI/UX refinements and modular packaging.  

**5. Community Momentum & Maturity**  

- **Highest momentum**: **Gemini CLI** (three releases in 24 h, 10 issues, 10 PRs) and **Qwen Code** (four releases, 10 issues, 10 PRs) demonstrate the most active community and rapid iteration.  
- **Strong but steady**: **Copilot CLI** maintains a steady flow of patch releases and authentication‑focused issue triage.  
- **Active but release‑light**: **OpenCode** shows the densest PR activity (10 key PRs) yet no new releases, indicating a stabilization phase.  
- **Niche focus**: **DeepSeek TUI** has fewer issues but a high proportion of merged critical PRs, reflecting rapid bug‑fix effort on a Windows‑centric codebase.  

**6. Trend Signals**  

- **Agent‑centric APIs** – sub‑agent reliability, role persistence, and backgrounding are becoming baseline expectations.  
- **Protocol standardisation** – MCP and ACP compliance, plus extension integrity checks, are now de‑facto requirements for trustworthy CLI assistants.  
- **Security‑first design** – sandboxed execution, credential isolation, and fine‑grained permission models are repeatedly requested across tools.  
- **Cross‑platform consistency** – parity between TUI, desktop, and mobile interfaces is a common pain point; tools that expose shared session/role metadata (Gemini, Qwen, OpenCode) are ahead of the curve.  
- **Performance & cost awareness** – long‑session token bloat, streaming cut‑offs, and resource leaks are driving demand for smarter context management and usage telemetry.  
- **Modularisation** – splitting CLI components into dedicated packages (e.g., Qwen’s `packages/serve`, Copilot’s agent plugins) reflects a move toward maintainable, pluggable architectures.  

*These observations provide a data‑backed snapshot of where the AI‑CLI ecosystem is heading and highlight the tools currently leading each emerging trend.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-16

---

## 1. Today's Highlights

Three releases shipped in the last 24 hours: **v0.74.0 (stable)**, **v0.75.0-preview.0**, and **v0.76.0-nightly**, reflecting a rapid iteration cadence. The PR pipeline is heavily focused on **hardening extension integrity, MCP/ACP protocol compliance, and sandbox environment parity** — signals that the project is stabilizing enterprise-grade interfaces. Community discussion centers on **subagent reliability** (turn limits, settings inheritance, backgrounding) and **AST-aware tooling** for precision code navigation.

---

## 2. Releases

| Version | Type | Key Changes |
|---------|------|-------------|
| **v0.76.0-nightly.20261216** | Nightly | Changelog generation for v0.75.0-preview and v0.74.0; version bump. |
| **v0.75.0-preview.0** | Preview | Nightly bump from 2026-12-08; changelogs for v0.74.0-preview and v0.73. |
| **v0.74.0** | Stable | **`fix(core)`**: Time limit + abort handling for web search ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415)). **`refactor(docker)`**: Multi-stage Node 22 runtime with bundled CLI ([#30415](https://github.com/google-gemini/gemini-cli/pull/30415)). |

> **Takeaway**: Stable v0.74.0 hardens web search reliability and modernizes the container image — a prerequisite for sandboxed enterprise deployments.

---

## 3. Hot Issues (Top 10 by Community Signal)

| # | Issue | Why It Matters | Community Reaction |
|---|-------|----------------|-------------------|
| [#22323](https://github.com/google-gemini/gemini-cli/issues/22323) | **Subagent reports `GOAL` success after hitting `MAX_TURNS`** | Masks real failures; breaks automation relying on termination reason. | 14 comments, 2 👍 — P1, needs retesting. |
| [#19873](https://github.com/google-gemini/gemini-cli/issues/19873) | **Zero-dependency OS sandboxing + post-exec intent routing** | Aligns CLI with Gemini 3’s native bash affinity; security/UX unlock. | 9 comments, 1 👍 — P2, large effort. |
| [#22232](https://github.com/google-gemini/gemini-cli/issues/22232) | **Browser agent: session takeover & lock recovery** | Persistent profiles currently fail-fast on lock; blocks long-running browser tasks. | 8 comments — P3, customer issue. |
| [#22745](https://github.com/google-gemini/gemini-cli/issues/22745) | **AST-aware file reads/search/mapping (EPIC)** | Could reduce token bloat & misaligned reads via surgical method-level access. | 7 comments, 1 👍 — P2, investigation phase. |
| [#21968](https://github.com/google-gemini/gemini-cli/issues/21968) | **Gemini under-uses custom skills/sub-agents** | Core orchestration gap; users must explicitly invoke. | 7 comments — P2, needs retesting. |
| [#22267](https://github.com/google-gemini/gemini-cli/issues/22267) | **Browser agent ignores `settings.json` overrides (e.g., `maxTurns`)** | Configuration drift; overrides silently dropped. | 5 comments — P2, bug. |
| [#21983](https://github.com/google-gemini/gemini-cli/issues/21983) | **Browser subagent fails on Wayland** | Platform gap for Linux/Wayland users. | 5 comments, 1 👍 — P1, agent/browser. |
| [#23571](https://github.com/google-gemini/gemini-cli/issues/23571) | **Model scatters tmp scripts across workspace** | Pollutes repos; cleanup overhead before commit. | 4 comments — P2, behavioral. |
| [#22672](https://github.com/google-gemini/gemini-cli/issues/22672) | **Agent should discourage destructive ops (`git reset --force`, DB mutations)** | Safety guardrails missing for high-risk commands. | 4 comments, 1 👍 — P2. |
| [#24246](https://github.com/google-gemini/gemini-cli/issues/24246) | **400 error when >128 tools registered** | Tool explosion breaks API calls; needs smart scoping. | 3 comments — P2, needs info. |

---

## 4. Key PR Progress (Top 10 by Impact)

| # | PR | Area | Summary |
|---|----|------|---------|
| [#30863](https://github.com/google-gemini/gemini-cli/pull/30863) | **Security: extension integrity enforcement** | core, cli | Fail-closed verification on load/install/update; blocks unhashed file smuggling & consent bypass. |
| [#30835](https://github.com/google-gemini/gemini-cli/pull/30835) | **MCP discovery: fail-fast + separate timeout** | core | Prevents 10-min hangs on mismatched JSON-RPC IDs; adds `MCP_DEFAULT_DISCOVERY_TIMEOUT`. |
| [#30819](https://github.com/google-gemini/gemini-cli/pull/30819) | **ACP `approvalMode` persistence across sessions** | core, cli | Restores `plan`/`yolo` mode on `session/load`; fixes silent reversion after adapter restart. |
| [#30622](https://github.com/google-gemini/gemini-cli/pull/30622) | **MCP `structuredContent` support + unsupported-block reporting** | core | Implements MCP 2025-06-18 spec; surfaces previously ignored structured payloads. |
| [#30597](https://github.com/google-gemini/gemini-cli/pull/30597) | **Idempotent tool-response collapsing + batch gating** | core | Preserves implicit prompt caching in long sessions; reclaims memory only above byte threshold. |
| [#30860](https://github.com/google-gemini/gemini-cli/pull/30860) | **Forward `GOOGLE_GENAI_API_VERSION` into sandbox** | platform | Fixes 404 when `GEMINI_SANDBOX=on` + custom base URL depends on version header. |
| [#30696](https://github.com/google-gemini/gemini-cli/pull/30696) | **Preserve shell env vars (`$VAR`, `$$`) & Windows paths in LaTeX pass** | cli | Stops mangling of `$GEMINI_API_KEY`, PowerShell `$env:`, and `C:\Users\$NAME` in model output. |
| [#30691](https://github.com/google-gemini/gemini-cli/pull/30691) | **Preserve agent `mcp_servers` under `overrides` + apply tools override** | core | Fixes silent drop of inline MCP servers when `/agents enable` writes `enabled: true`. |
| [#30690](https://github.com/google-gemini/gemini-cli/pull/30690) | **Preserve `$VAR` placeholders in other MCP servers on `mcp add/remove`** | cli | Prevents secret leakage to `settings.json` when rewriting unrelated server configs. |
| [#30564](https://github.com/google-gemini/gemini-cli/pull/30564) | **Cache GPU models across Windows launches** | telemetry | Avoids 8 PowerShell subprocesses/launch via Clearcut cache hit; faster cold start. |

---

## 5. Feature Request Trends (from Issues)

1. **Subagent First-Class Citizenship**  
   - Backgrounding (`Ctrl+B`), trajectory sharing via `/chat share`, settings inheritance, eval harnesses, parallel collaboration, and discovery via `settings.json`.  
   - *Signal*: 8+ issues spanning UX, observability, and orchestration.

2. **AST-Aware Code Navigation**  
   - Surgical reads (method-level), structural search (ast-grep), codebase mapping — all aimed at token efficiency and precision.  
   - *Signal*: Epic (#22745) + 3 child issues; P2 priority.

3. **Browser Agent Hardening**  
   - Session takeover, lock recovery, Wayland support, settings respect, persistent profiles.  
   - *Signal*: 4 distinct issues, P1–P3.

4. **Sandbox & Environment Parity**  
   - Zero-dependency OS sandboxing, env var forwarding, Windows path handling, GPU detection caching.  
   - *Signal*: Cross-cutting PRs + issues (#19873, #30860, #30696, #30564).

5. **Safety Guardrails for Destructive Actions**  
   - Discourage `git reset --force`, DB mutations, tmp script sprawl.  
   - *Signal*: Behavioral issues (#23571, #22672) + desire for policy-aware agents.

---

## 6. Developer Pain Points (Recurring Frustrations)

| Pain Point | Evidence |
|------------|----------|
| **Subagent opacity** | Termination reason lies (#22323), settings ignored (#22267), trajectories invisible (#22598), no backgrounding (#22741). |
| **Configuration fragility** | `settings.json` overrides dropped for MCP servers (#30691), placeholders expanded to secrets (#30690), browser agent ignores config (#22267). |
| **Tool explosion** | 400 error at >128 tools (#24246); no smart scoping. |
| **Platform gaps** | Wayland browser failure (#21983), Windows GPU spawn storm (#30564), sandbox env var loss (#30860). |
| **Model behavior drift** | Under-uses skills (#21968), scatters tmp files (#23571), reaches for destructive commands (#22672), gets stuck at interactive prompts (#22465). |
| **Long-session degradation** | Context bloat, collapsing non-idempotent (#30597), approval mode reversion (#30819). |

---

**Bottom Line**: The project is in a **hardening phase** — stabilizing protocols (MCP/ACP), securing extension loading, and fixing sandbox parity — while the community pushes hard on **subagent maturity** and **AST-powered precision**. Expect v0.75.0 to land subagent UX improvements and v0.76+ to introduce AST-aware tooling experiments.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-16

## 1. Today's Highlights

GitHub Copilot CLI shipped three patch releases (v1.0.128-0, v1.0.128-1, v1.0.128-2) in the last 24 hours, adding Agent Plugins 1.1 support, audio recording attachments for GPT-6.3 Astra, faster PowerShell startup on Windows, and automatic fallback when Copilot models are retired or disabled. The community simultaneously flagged several urgent authentication and credential-management bugs on Windows and macOS, including Entra ID sign-in failures and Windows Credential Manager exhaustion. No pull requests were updated in the past 24 hours, so release activity is the primary signal today.

## 2. Releases

**v1.0.128-2**  
- Added Agent Plugins 1.1 support, including portable hooks and skills, plus MCP profiles and extensions.  
- Added support for attaching WAV, MP3, M4A, WebM, and Ogg recordings to prompts when using GPT-6.3 Astra.  
- Improved alternate-screen handling when device policy loads settings.  
[Release page](https://github.com/github/copilot-cli/releases/tag/v1.0.128-2)

**v1.0.128-1**  
- Fixed automatic switch to an available Copilot model when the current model is retired or disabled.  
- Fixed waiting for active `!` shell commands before responding to background task completions.  
- Fixed a second approval prompt in Assisted Permissions for eligible shell commands.  
[Release page](https://github.com/github/copilot-cli/releases/tag/v1.0.128-1)

**v1.0.128-0**  
- Added organization-level configuration to prefer a user’s saved model over the organization default for new CLI sessions.  
- Improved PowerShell startup speed on Windows; on PowerShell 7.6+, Copilot-launched shells no longer support debugger attachment through the default named pipe.  
[Release page](https://github.com/github/copilot-cli/releases/tag/v1.0.128-0)

**v1.0.127** (2026-12-15)  
- Fixed inflated context usage estimates after GPT hosted tool search loads MCP tools.  
- Fixed project persistence across `copilot --host-environment` restarts for connected clients.  
- Fixed .NET builds with SourceLink in sandboxed shell commands.  
[Release page](https://github.com/github/copilot-cli/releases/tag/v1.0.127)

## 3. Hot Issues

Ten noteworthy issues updated or created in the last 24 hours:

| # | Title | Status | Why it matters / Community reaction |
|---|-------|--------|-------------------------------------|
| [#5771](https://github.com/github/copilot-cli/issues/5771) | Windows Entra login fails with AADSTS65002 requesting Microsoft Graph token (Copilot CLI 1.0.127) | OPEN | Critical auth blocker for Windows users on 1.0.127; OneAuth broker requests are rejected by Entra. Created and updated today, indicating a fresh regression. |
| [#5769](https://github.com/github/copilot-cli/issues/5769) | Agent Merge does not merge a PR after approval and checks pass | OPEN | Automated merge workflow stalls despite `merge_pr: true`; `last_run_at` stuck. Tagged `triage:needs-human`, signaling it needs maintainer investigation. |
| [#5770](https://github.com/github/copilot-cli/issues/5770) | GitHub Mobile queues CLI prompts; reopening the chat shows the feed but disables steering | OPEN | Breaks remote-session steering parity on mobile; feed appears but control is lost after reopen. New issue from 2026-12-16. |
| [#5768](https://github.com/github/copilot-cli/issues/5768) | Output language is not reliably fixed to Korean despite persistent language instructions | OPEN | Localization/configuration reliability issue; Korean responses are inconsistent even with explicit user preferences. |
| [#5767](https://github.com/github/copilot-cli/issues/5767) | 400 with deepseek-flash-v4.1-1214 | OPEN | Model API contract mismatch: `content[].thinking` must be passed back in thinking mode. Affects users on 1.0.125 using DeepSeek models. |
| [#5766](https://github.com/github/copilot-cli/issues/5766) | New sessions on auto/Fusion fail first prompt: falls back to retired "gpt-5.5" | OPEN | Session creation fails for Cop

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-16

## 1. Today's Highlights
No new releases shipped today, but the community surfaced several high-impact regressions: a silent agent stop when the model returns reasoning-only output (issue #55378, 20 comments), a Windows desktop lag regression in dev-1467 (#71549), and a provider "unknown finish reason" error affecting DeepSeek V4.1 Flash on Windows (#71591). On the PR side, gateway model discovery (#70197) and deterministic AI SDK error handling (#71630) are landing, while desktop gains automatic "What's New" highlights for dev builds (#71579) and running media-job visibility in both TUI and desktop (#71648, #71654).

## 2. Releases
No releases published in the last 24 hours.

## 3. Hot Issues (10 Noteworthy)

| # | Issue | Why It Matters | Community Signal |
|---|-------|----------------|------------------|
| [#55378](https://github.com/anomalyco/opencode/issues/55378) | Assistant turn ending with reasoning-only (`finish=stop`, no text/tool call) settles silently and stops the agent | Regression from v1; breaks multi-turn workflows when models emit only reasoning blocks | 20 comments, 4 👍 — active discussion on root cause in run loop |
| [#8689](https://github.com/anomalyco/opencode/issues/8689) | Fork/revert from AI messages, not only user messages | Fundamental UX gap for iterative coding; users want to branch from any assistant turn | 17 comments, 29 👍 — highest upvote count in today's set |
| [#53914](https://github.com/anomalyco/opencode/issues/53914) | ACP ends registered-command streaming before later execution cycles finish | Breaks long-running commands in Zed/ACP clients; premature `session/prompt` return | 15 comments, 4 👍 — affects editor integration reliability |
| [#56288](https://github.com/anomalyco/opencode/issues/56288) | `external_directory` permission `ask` skipped for `shell` tool | Security hole: shell bypasses directory-access prompts enforced on file tools | 8 comments, 4 👍 — high-severity permission bypass |
| [#68861](https://github.com/anomalyco/opencode/issues/68861) | Gateway: `subq-savant-1.4-free` rejects tool calls on `/chat/completions` | Upstream validation errors block tool use for a popular free-tier model | 6 comments, 2 👍 — provider-specific but impacts gateway users |
| [#71549](https://github.com/anomalyco/opencode/issues/71549) | Desktop dev-1467 feels laggy on Windows vs Rune dev-611 | Perf regression in native desktop build; scrolling, session switching degraded | 6 comments — Windows users reporting noticeable UX drop |
| [#71591](https://github.com/anomalyco/opencode/issues/71591) | "Unknown finish reason" error with DeepSeek V4.1 Flash on Windows (Go provider) | Sudden breakage since noon; blocks all completions for affected model/provider combo | 5 comments — high urgency, Windows + Go provider specific |
| [#71600](https://github.com/anomalyco/opencode/issues/71600) | Diff view lacks syntax highlighting in review tab (macOS) | Code review readability severely impacted; VSCode-style diffs requested | 5 comments — UX polish gap in desktop review workflow |
| [#71524](https://github.com/anomalyco/opencode/issues/71524) | New TUI session materializes catalog "max" variant, overriding agent model & reasoningEffort | Silent model upgrade to expensive "max" reasoning tier; cost surprise for users | 4 comments — config override bug with financial impact |
| [#66190](https://github.com/anomalyco/opencode/issues/66190) | Desktop session row menu missing standard actions (duplicate, fork, move) | Session management friction in growing workspace; basic actions absent | 4 comments, 3 👍 — desktop parity gap with TUI |

## 4. Key PR Progress (10 Important)

| # | PR | Type | Summary |
|---|----|------|---------|
| [#71656](https://github.com/anomalyco/opencode/pull/71656) | fix(desktop) | Generic tools now expand to show inputs/outputs in timeline (parity with TUI disclosure) |
| [#71654](https://github.com/anomalyco/opencode/pull/71654) | feat(desktop) | Running image/video generation jobs visible in activity capsule |
| [#71648](https://github.com/anomalyco/opencode/pull/71648) | feat(tui) | Running image/video jobs shown in TUI composer |
| [#71655](https://github.com/anomalyco/opencode/pull/71655) | feat(core) | Gateway model discovery shipped; removes `gateway_discovery` feature flag |
| [#71652](https://github.com/anomalyco/opencode/pull/71652) | refactor(core) | LiteLLM plugin migrated to shared gateway discovery (follow-up to #70197) |
| [#71651](https://github.com/anomalyco/opencode/pull/71651) | fix(desktop) | New sessions now apply remembered model speed (closes #71645) |
| [#71579](https://github.com/anomalyco/opencode/pull/71579) | feat(desktop) | Automatic "What's New" highlights generated for 6-hour dev releases |
| [#71647](https://github.com/anomalyco/opencode/pull/71647) | fix(server) | Video jobs resume after standalone server restart |
| [#71617](https://github.com/anomalyco/opencode/pull/71617) | fix(core) | Lifted Node/undici 5-min timeout on provider requests (was cutting streams before 15-min chunkTimeout) |
| [#71630](https://github.com/anomalyco/opencode/pull/71630) | fix(core) | Deterministic AI SDK errors now fail fast without retry (closes #71626) |

## 5. Feature Request Trends
- **Session branching & history manipulation**: Fork from AI messages (#8689), duplicate/fork session rows (#66190), configurable message-action layouts (#63268).
- **Cost/usage transparency**: Dedicated `/usage` slash command for token & cost reports (#41915), configurable idle watchdog for goals (#70361).
- **Provider extensibility**: Standardized confidential inference (E2EE, OHTTP, attestation) (#71548), gateway model discovery (now landing), reasoning-effort control for more providers (#71609).
- **Desktop parity with TUI**: Session row actions, diff syntax highlighting (#71600), generic tool disclosure (#71656), media-job visibility (#71648/#71654).
- **Configurability**: Model speed persistence (#71645/#71651), user-message action layout (#63268), idle timeouts (#70361).

## 6. Developer Pain Points
1. **Silent agent termination** when models emit reasoning-only responses (#55378, #71596) — users lose context with no error.
2. **Permission bypasses** — `shell` tool ignores `external_directory: ask` rules (#56288), undermining sandbox trust.
3. **Desktop performance regressions** on Windows (dev-1467 lag, #71549) and macOS (renderer livelock in header layout, #71522).
4. **Provider instability** — "unknown finish reason" (DeepSeek/Go/Windows, #71591), gateway tool-call validation errors (#68861), Azure reasoning+tools incompatibility (#71585).
5. **Streaming & long-running command gaps** — ACP cuts streams early (#53914), undici 5-min timeout kills provider streams (#71617).
6. **Configuration overrides** — TUI silently upgrades to "max" reasoning variant (#71524), new sessions forget model speed (#71645).
7. **Review/UX polish** — missing diff syntax highlighting (#71600), Chinese punctuation glyph boxes on Windows (#71603), Sources button absent after web search (#71650).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

**Qwen Code Community Digest – 2026‑12‑16**

---

### 1. Today’s Highlights  
- The **v0.30.3** release adds “Update branch” and “Dismiss requested changes” actions to session PR detail cards, a single‑PR refresh in the conversation header, and makes sessions auto‑compact once before retrying pending work.  
- **SDK TypeScript v0.1.55** ships with CLI 0.30.3 (built from the same source branch), delivering the latest command‑line experience.  

---

### 2. Releases  

| Version | Date | Summary of Changes |
|---------|------|--------------------|
| **v0.30.3** | 2026‑12‑16 | UI/UX: PR detail cards now show *Update branch* and *Dismiss requested changes* actions; conversation header includes a single‑PR refresh button; sessions auto‑compact once and retry pending work. |
| **v0.30.2** | 2026‑12‑15 | Goal‑verifier feedback is retained until the continuation that carries it reaches the model, so rejected completions keep their reason; a one‑click *Care Mode* preset with high‑contrast colors is added. |
| **v0.30.2‑preview.0** | 2026‑12‑15 | Internal bug‑fixes (core & web‑shell) and the same UI/UX additions as v0.30.2. |
| **v0.30.2‑nightly.20261215.5091f3fd** | 2026‑12‑15 | Nightly build containing the same feature additions as v0.30.2 (branch update & dismiss actions). |

*No further stable releases were published in the last 24 h.*

---

### 3. Hot Issues (10 noteworthy)

| # | Title & Link | Why It Matters | Community Reaction |
|---|--------------|----------------|--------------------|
| **#14724** | <https://github.com/QwenLM/qwen-code/issues/14724> | Main CI fails because no test is identified; blocks all automated testing. | High comment count (787) – developers are eager for a fix to restore CI stability. |
| **#20878** | <https://github.com/QwenLM/qwen-code/issues/20878> | CI failure on a session‑route test; marked *provisional* – may be resolved once the newer push finishes. | Closed quickly (18 comments); indicates confidence that the issue will self‑resolve. |
| **#20732** | <https://github.com/QwenLM/qwen-code/issues/20732> | Another “no test identified” CI failure; provisional status similar to #20878. | Closed (14 comments); shows ongoing vigilance on CI health. |
| **#18601** | <https://github.com/QwenLM/qwen-code/issues/18601> | Arch Linux packaging pins Node 24 (`nodejs‑lts‑krypton`) and conflicts with Node 26; questions Node 26 support. | Open (9 comments); community concerns about cross‑platform compatibility. |
| **#20676** | <https://github.com/QwenLM/qwen-code/issues/20676> | Request to persist final model output and assistant message in a single journal transaction for durability and replay safety. | Open (7 comments); performance‑oriented developers see value in stronger durability guarantees. |
| **#19337** | <https://github.com/QwenLM/qwen-code/issues/19337> | Feature request: expose weekly credit usage (percentage & reset time) in `/usage` or as a status line, plus a JSON API. | Open (6 comments); subscribers want clearer consumption tracking. |
| **#18984** | <https://github.com/QwenLM/qwen-code/issues/18984> | Windows `qwen-update.bat` hangs in a `tasklist|find` loop when the updater PID is dead, blocking standalone updates. | Open (6 comments); Windows users report a serious usability blocker. |
| **#16521** | <https://github.com/QwenLM/qwen-code/issues/16521> | SDK Java CI fails due to MySQL 8.4 / Java 21 runtime provisioning; blocks Java‑based tooling. | Open (6 comments); highlights platform‑specific CI instability. |
| **#19476** | <https://github.com/QwenLM/qwen-code/issues/19476> | Proposes moving `qwen serve` and its command front‑ends into a dedicated `packages/serve` package to reduce import coupling. | Open (5 comments); aims to improve modularity and maintainability. |
| **#18831** | <https://github.com/QwenLM/qwen-code/issues/18831> | Follow‑up to a web‑shell hover‑status dot issue; seeks to suppress the dot while `liveStarting` overrides the label. | Closed (4 comments); indicates resolution of a UI polishing concern. |

---

### 4. Key PR Progress (10 important PRs)

| # | Title & Link | Core Change |
|---|--------------|-------------|
| **#20555** | <https://github.com/QwenLM/qwen-code/pull/20555> | Adds a visible shell queue in Web Shell, per‑command removal, and click‑to‑fill editing for faster command submission. |
| **#20715** | <https://github.com/QwenLM/qwen-code/pull/20715> | Introduces independent workspace defaults for new Web Shell threads and delegated sessions, with inheritance options. |
| **#20754** | <https://github.com/QwenLM/qwen-code/pull/20754> | Summarises completed shell results and folds repeated polls; failures show a button to pause or expand. |
| **#20828** | <https://github.com/QwenLM/qwen-code/pull/20828> | Implements post‑merge review follow‑ups for first‑use improvements, simplifying provider documentation. |
| **#20914** | <https://github.com/QwenLM/qwen-code/pull/20914> | Enhances mobile Live Voice reachability by promoting the Live Voice action to the top of the mobile composer drawer. |
| **#20718** | <https://github.com/QwenLM/qwen-code/pull/20718> | Shows session model history above the composer, enabling quick switching back without altering defaults. |
| **#20721** | <https://github.com/QwenLM/qwen-code/pull/20721> | Separates editing vs. sending of follow‑up suggestions; draft text and attachments stay intact. |
| **#20883** | <https://github.com/QwenLM/qwen-code/pull/20883> | Refines light‑mode UI to distinguish composer, messages, and code blocks with distinct fills and colour coding. |
| **#20753** | <https://github.com/QwenLM/qwen-code/pull/20753> | Adds a read‑only **Running Commands** view in Session Overview and a per‑session marker for the longest command. |
| **#20421** | <https://github.com/QwenLM/qwen-code/pull/20421> | Supersedes orphan restart‑recovery rows and adds a persistent dismiss mechanism to clear stuck reviews. |

---

### 5. Feature Request Trends  

- **Session & Workspace Management** – multiple PRs request clearer workspace defaults, sub‑session depth limits, and fork‑to‑managed workflows (e.g., #20715, #20913, #20817).  
- **Performance & Latency** – requests to reduce Hosted Hook latency, persist final model output atomically, and pre‑compute compaction in the background (#20676, #20843, #20769).  
- **UI/UX Polish** – improvements to Web Shell mobile experience, visual distinction of UI components in light mode, and better transcript focus‑scroll contracts (#20883, #20914, #20894).  
- **Tooling & Integration** – need for better credit usage reporting, MCP trust handling, and cleaner daemon response lifecycle (e.g., #19337, #20893, #20751).  
- **Reliability & Debugging** – fixes for CI failures (missing tests), Windows update hangs, and terminal‑mode cleanup after CLI exit (#14724, #18984, #19430).  

Overall, the community is focusing on **modularity, performance, and a smoother developer experience** across desktop, web, and mobile interfaces.

---

### 6. Developer Pain Points  

- **Frequent CI Breakages** – many open issues (#14724, #20878, #20732, #16521) report “no test identified” or environment‑specific failures that stall automated testing.  
- **Platform‑Specific Bugs** – Windows update scripts hang (#18984) and Arch Linux packaging conflicts with newer Node versions (#18601) create OS‑specific roadblocks.  
- **Terminal & Session State Leaks** – CLI leaves terminal modes enabled after exit, breaking shell tools like `mc` (#19430); also, daemon response bodies and SSE unsubscribe requests are not always cleaned up (#20893, #20907).  
- **Extension Trust Model** – extensions shipped with `trust: true` bypass MCP confirmations, causing security‑related confusion (#20751).  
- **Prompt Cache Eviction** – cache markers are not cleared when history exceeds 40 entries, leading to unnecessary recomputation (#20908).  

Addressing these recurring frustrations will be key to maintaining Qwen Code’s adoption and developer productivity.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI Community Digest — 2026-12-16

---

## 1. Today's Highlights

The Codewhale 0.10.5 Windows qualification cycle produced a batch of critical fixes now merged: plugin snapshot ACL issues, PowerShell-on-PATH detection, Python checker hardening, and child-session tool-control inheritance. Two high-impact regressions surfaced in the same release — `prune_context` is advertised but undispatchable due to a loader/runner state mismatch (#7770, #7810), and the agent re-answers every user request while re-planning at each step (#7812). A Windows-specific resource exhaustion bug spawns 300+ `git.exe` processes, freezing the desktop (#7809).

---

## 2. Releases

**No new releases in the last 24 hours.** The v0.10.5 Windows hotfixes (PR #7804) are merged but not yet cut into a patch release.

---

## 3. Hot Issues

| Issue | Why It Matters | Community Signal |
|-------|----------------|------------------|
| [#7770](https://github.com/codewhale-hq/Codewhale/issues/7770) `prune_context` discoverable but never dispatchable | Core context-management tool broken; loader/runner disagreement blocks compaction workflows. Tagged `agent-ready`, `status:awaiting-release`. | 4 comments, active triage |
| [#7812](https://github.com/codewhale-hq/Codewhale/issues/7812) v0.10.5 answers a single request multiple times, re-derives plan every step | Major regression: duplicate visible acknowledgements + full re-planning per tool call destroys latency & token budget. | Fresh (0 comments), high severity |
| [#7809](https://github.com/codewhale-hq/Codewhale/issues/7809) 300+ `git.exe` children saturate CPU on Windows | Resource leak makes Desktop unusable; indicates missing concurrency guard in git operations. | 1 comment, Windows blocker |
| [#7810](https://github.com/codewhale-hq/Codewhale/issues/7810) `prune_context` invalidates cached prefix, no opt-out | Complementary to #7770: even if dispatch worked, tool breaks cache stability. | New, 0 comments |
| [#7808](https://github.com/codewhale-hq/Codewhale/issues/7808) Preview which messages `/purge` will remove | UX safety: users lose context unexpectedly; preview would prevent accidental loss. | 2 comments, enhancement |
| [#7811](https://github.com/codewhale-hq/Codewhale/issues/7811) Security sweep 2026-12-16 (bot) | Nightly CodeQL scan; GitHub PAT not provisioned, so alerts not fully readable. | Automated, 0 comments |

*Only 6 issues updated in last 24h — all listed above.*

---

## 4. Key PR Progress

| PR | Status | Summary |
|----|--------|---------|
| [#7764](https://github.com/codewhale-hq/Codewhale/pull/7764) | **OPEN** | **feat(session): conversation-scoped session roles** — Inject named roles (code reviewer, implementer) into cache-stable constitution prefix (`Blocks[0]`), fixed for conversation lifetime. Enables editor clients to set persistent personas. |
| [#7804](https://github.com/codewhale-hq/Codewhale/pull/7804) | **MERGED** | **Windows fixes for 0.10.5** — Read-only plugin snapshot ACLs, PowerShell-off-PATH detection, Python checker hardening. Unblocks Windows Server 2022 qualification. |
| [#7801](https://github.com/codewhale-hq/Codewhale/pull/7801) | **MERGED** | **fix(runtime): enforce blocking tool hooks for ACP turns** — ACP turns now receive workspace-bound thread hook executor; `tool_call_before` can refuse calls pre-execution. |
| [#7799](https://github.com/codewhale-hq/Codewhale/pull/7799) | **MERGED** | **fix(engine): preserve parent tool controls in child sessions** — Children inherit feature/tool controls; `write`/`write_file` aliases handled consistently; `shell_tool = false` removes registration for both parent & child. |
| [#7797](https://github.com/codewhale-hq/Codewhale/pull/7797) | **MERGED** | **fix(engine): avoid self-referential tool suggestions** — Fuzzy suggestions now exclude exact catalog matches; blocked tools no longer suggested as their own recovery. Residual fix post-`prune_context` work. |
| [#7805](https://github.com/codewhale-hq/Codewhale/pull/7805) | **MERGED** | **fix(tui): distinguish skills history from catalog previews** — Active `skills_context` history reported separately from zero-token Available skills preview; Doctor updated; docs synced. Refs #7432. |
| [#7800](https://github.com/codewhale-hq/Codewhale/pull/7800) | **MERGED** | **docs(zh_hans): cover desktop app & update 19 pages** — AI-drafted, AI-reviewed; awaits native-speaker polish. Terminology normalized (智能体、提供商、工作流、运行时). |
| [#7683](https://github.com/codewhale-hq/Codewhale/pull/7683) | **MERGED** | **chore(deps): bump Codewhale core** — Dependency update to `c3330dc`. |
| [#7773](https://github.com/codewhale-hq/Codewhale/pull/7773) | **MERGED** | **chore(deps): bump rust-toolchain 1.100.0 → 1.120.0** |
| [#7644](https://github.com/codewhale-hq/Codewhale/pull/7644) | **MERGED** | **chore(deps-dev): bump gt 2.22.4 → 2.28.5 in /web** |

*8 dependabot PRs merged; 1 feature PR open; 5 critical fix PRs merged.*

---

## 5. Feature Request Trends

1. **Session/role persistence** — #7764 introduces conversation-scoped roles; indicates demand for stable, cache-friendly persona injection across turns.
2. **Safer context mutating operations** — #7808 (`/purge` preview) + `prune_context` issues show users want visibility & control before destructive context actions.
3. **Windows parity** — #7804, #7809 reveal ongoing effort to harden Windows-specific paths (git, PowerShell, ACLs, snapshots).
4. **ACP hook enforcement** — #7801 extends blocking hooks to ACP turns; suggests growing adoption of Agent Communication Protocol in tooling.
5. **Skills UX clarity** — #7805 separates live history from static catalog; users need to distinguish “what I have” vs “what I’ve used”.

---

## 6. Developer Pain Points

| Pain Point | Evidence | Frequency |
|------------|----------|-----------|
| **`prune_context` fundamentally broken** | Discoverable but undispatchable (#7770); cache-unsafe, no opt-out (#7810) | 2 critical issues same week |
| **Agent re-planning / double-answering** | v0.10.5 regression: full re-plan per step, duplicate acknowledgements (#7812) | New release blocker |
| **Windows resource leaks** | 300+ `git.exe` processes, 1000%+ CPU, desktop freeze (#7809) | Single report, catastrophic impact |
| **Context loss without preview** | `/purge` removes latest acknowledgement non-deterministically (#7808) | UX safety gap |
| **Tool suggestion noise** | Blocked tools suggested as own recovery (#7797 fix) | Fixed, but indicates model confusion |
| **Child session tool control leakage** | Children didn’t inherit parent `write`/`shell` restrictions (#7799 fix) | Fixed, but security surface |

---

*Digest generated from github.com/Hmbown/DeepSeek-TUI (data mirrors codewhale-hq/Codewhale activity). All links point to upstream Codewhale repository.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar).*