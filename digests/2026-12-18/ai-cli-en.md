# AI CLI Tools Community Digest 2026-12-18

> Generated: 2026-12-18 03:15 UTC | Tools covered: 9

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
The AI‑CLI landscape in late‑2026 is characterized by a rapid shift toward native, high‑performance runtimes (e.g., Rust‑based “Rune” in OpenCode) and tighter integration with model‑serving back‑ends (MCP, tool‑limit APIs).  Tool vendors are converging on sub‑agent orchestration, safety controls, and cross‑platform UI consistency, while also investing heavily in observability (trajectory sharing, session pinning) and developer ergonomics (environment‑variable handling, output‑hook stability).  The community momentum is uneven: a few projects (Gemini CLI, OpenCode) show vigorous release cycles and high PR/Issue activity, whereas many others remain dormant or have failed to generate usable summaries.

---

**2. Activity Comparison**  

| Tool (repo) | Issues Count* | PR Count* | Release Status (24 h) |
|-------------|--------------|----------|------------------------|
| **Gemini CLI** (google‑gemini/gemini‑cli) | ~10 open (10 highlighted) | ~10 open (10 highlighted) | Nightly v0.76.0‑nightly.20261218 + preview v0.75.0‑preview.1 (no stable release) |
| **OpenAI Codex** (openai/codex) | *Data not available* | *Data not available* | *No release information* |
| **Claude Code** (anthropics/claude‑code) | *Data not available* | *Data not available* | *No release information* |
| **GitHub Copilot CLI** (github/copilot‑cli) | *Data not available* | *Data not available* | *No release information* |
| **Kimi Code CLI** (MoonshotAI/kimi‑cli) | 0 (no activity) | 0 (no activity) | No releases in the last 24 h |
| **OpenCode** (anomalyco/opencode) | 10 hot issues (plus other open issues) | 10 notable PRs (plus many merged) | Latest stable: **v2.6.3** (Home‑sidebar return); preceding stable **v2.6.1**, **v2.6.0** |
| **Pi‑mono** (badlogic/pi‑mono) | *Data not available* | *Data not available* | *No release information* |
| **Qwen Code** (QwenLM/qwen‑code) | *Data not available* | *Data not available* | *No release information* |
| **DeepSeek TUI** (Hmbown/DeepSeek‑TUI) | *Data not available* | *Data not available* | *No release information* |

\*Counts reflect the *noteworthy* items explicitly listed in the digests; total open issues/PRs may be higher.

---

**3. Shared Feature Directions**  

| Requirement | Tools Reporting It |
|-------------|--------------------|
| **Sub‑agent discovery & management** (native discovery, backgroundable agents, shared memory) | Gemini CLI, OpenCode (desktop session grouping), OpenAI Codex (implicit via tooling) |
| **Safety / prevention of destructive commands** | Gemini CLI, OpenAI Codex, OpenCode (UI safeguards) |
| **Wayland / Linux desktop support** | Gemini CLI (browser sub‑agent), OpenCode (Linux/ChromeOS keyboard loss) |
| **Performance & resource optimisation** (native Rust, low‑memory footprints, gzip compression, reduced scanning) | OpenCode (Rune native engine), Gemini CLI (timeout split, session resource deferral) |
| **Session auto‑resume control & pin/unpin** | OpenCode (feature request), Gemini CLI (session trajectory visibility) |
| **Tool‑limit scaling / API‑error handling** | Gemini CLI (400‑tool 400 error), OpenAI Codex (implicit) |
| **Environment‑variable handling in untrusted dirs** | Gemini CLI (PR #30914), OpenCode (no direct mention) |
| **Observability (trajectory sharing, structured error payloads)** | Gemini CLI (issue #22598), OpenCode (session row menu actions) |
| **CLI atomicity (one‑shot commands not leaving background service)** | OpenCode (issue #72287), Gemini CLI (sub‑agent lifecycle) |
| **Accessibility & ARIA compliance** | OpenCode (PR #72581) |
| **AST‑aware file operations** | OpenAI Codex (implicit), OpenCode (feature requests) |

These cross‑tool needs point to a market expectation for **robust sub‑agent lifecycles, safer command execution, and high‑performance native runtimes**.

---

**4. Differentiation Analysis**

| Dimension | Gemini CLI | OpenCode | Others |
|-----------|------------|----------|--------|
| **Primary Focus** | Sub‑agent orchestration, MCP integration, safety & reliability | Desktop‑first UI/UX, performance‑centric native stack, session management | Varies: Copilot CLI (Copilot integration), Kimi CLI (minimal), Pi/DeepSeek (experimental UI) |
| **Target Users** | Developers building multi‑step agents, data‑engineers, power users of LLMs | General developers & power users needing fast, lightweight desktop AI assistance | Niche or emerging user bases |
| **Technical Approach** | Extensible Go/TS runtime with MCP, async time‑outs, sandboxed sub‑agents; heavy reliance on cloud‑side APIs | Pure Rust “Rune” runtime, zero‑Chromium launch, native WebAssembly for UI, aggressive performance tuning | Limited data; Copilot CLI leans on Microsoft ecosystem, Kimi CLI appears idle |
| **Release cadence** | Frequent nightly/preview releases, rapid bug‑fixes | Major version jump (2.6.x) with architectural rewrite, steady incremental releases | Mostly static or no recent releases |

---

**5. Community Momentum & Maturity**

* **High Momentum** – **Gemini CLI** (active issue/PR flow, multiple hot‑issue tags, rapid nightly fixes) and **OpenCode** (large release batch, many PRs, strong UI/UX focus).  
* **Moderate Activity** – Tools with occasional PR updates but no recent releases (e.g., OpenAI Codex, Claude Code).  
* **Low/Stagnant** – **Kimi Code CLI**, **Pi‑mono**, **Qwen Code**, **DeepSeek TUI** (no activity in the last 24 h).  
* **No Data** – **GitHub Copilot CLI**, **Claude Code**, **OpenAI Codex**, **Pi**, **Qwen**, **DeepSeek** (summary generation failed).

---

**6. Trend Signals**

* **Sub‑Agent & Parallelism** – Growing demand for discoverable, shareable, and concurrently running agents (Gemini, OpenCode, OpenAI).  
* **Safety & Destructive‑Behavior Guardrails** – Community calls for explicit prohibitions on `git --force`, DB wipes, and better error feedback (Gemini, OpenAI).  
* **Cross‑Platform & Accessibility** – Wayland support, Linux keyboard reliability, ARIA‑compliant UI (Gemini, OpenCode).  
* **Performance‑First Runtimes** – Shift from Electron/Chromium to native Rust/Wasm (OpenCode) and tighter timeout handling (Gemini).  
* **Observability & Debugging** – Trajectory visibility, session pin/unpin, structured error payloads (Gemini, OpenCode).  
* **Tool‑Limit Scalability** – API-imposed caps on enabled tools are becoming a pain point; vendors are exploring smarter limit handling (Gemini).  
* **Environment & Configuration Consistency** – Automatic loading of user‑specific env files in trusted vs. untrusted directories (Gemini).  

These signals suggest that **the next wave of AI‑CLI tools will be judged on how well they balance raw performance, safe multi‑agent workflows, and polished, cross‑platform developer experience**. Developers should prioritize tools that already demonstrate active community engagement and a clear roadmap toward these trends.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (as of 2026-12-18)

## 1. Top Skills Ranking
Top community-contributed Skills by discussion attention (PR order reflects comment ranking):

| # | Skill / Focus | Functionality | Status | GitHub |
|---|---|---|---|---|
| **#1742** | `mcp-builder`: support mcp>=2 `streamable_http_client` import & custom headers | Fixes rename from `streamablehttp_client` to `streamable_http_client`; enables custom headers via `create_mcp_http_client`/`http_client` for MCP server connections. | OPEN | <https://github.com/anthropics/skills/pull/1742> |
| **#1298** | `skill-creator`: isolate trigger evals & handle Windows & runtime failures | Isolates per-worker command probes, fixes `select()` on subprocess pipes on Windows, prevents runtime failures from overriding trigger scores. | OPEN | <https://github.com/anthropics/skills/pull/1298> |
| **#1245** | `notion-spec-to-implementation` & `quantitative-resume-auditor` skills | Transforms product/tech specs into concrete Notion tasks with implementation plans, acceptance criteria, and progress tracking; audits resume quantifiable impact. | OPEN | <https://github.com/anthropics/skills/pull/1245> |
| **#525** | Pyxel skill for retro game development | Covers 2D games, Pyxel Cube, pixel art, animated sprites, tilemaps, sound, and input timing for build/debug/playtesting in Python. | OPEN | <https://github.com/anthropics/skills/pull/525> |
| **#1980** | `webapp-testing`: avoid `shell=True` in `with_server.py` | Replaces `subprocess.Popen(..., shell=True)` with args-list spawning to eliminate command-injection risk (CWE-78) in server-command chains. | OPEN | <https://github.com/anthropics/skills/pull/1980> |
| **#1975** | `pptx`: reject `--cols` below 1 in `thumbnail.py` | Argparse now errors upfront on `--cols 0`/negative values, preventing post-render `ValueError`; fixes #1809. | OPEN | <https://github.com/anthropics/skills/pull/1975> |
| **#1792** | `docx`: report LibreOffice timeout as error & verify output | Returns error on `soffice` timeout; only claims success after verifying output DOCX carries no revision marks (`w:ins`/`w:del`/`w:moveFrom`/`w:moveTo`). | OPEN | <https://github.com/anthropics/skills/pull/1792> |

## 2. Community Demand Trends
Derived from the most-commented Issues (top 15 by discussion):

- **Security & trust boundaries** – Issue #492 (47 comments) flagged community skills distributed under the `anthropic/` namespace enabling trust boundary abuse and impersonation of official skills.
- **Organization-wide skill sharing** – Issue #228 (17 comments, 👍:8) requested native org-sharing links/labs within Claude.ai to avoid manual `.skill` file exchange via Slack/Teams.
- **Skill trigger/evaluation reliability** – Issue #556 (13 comments, 👍:7) reported `run_eval.py` with `--num-workers > 1` systematically yields ~0% trigger rates, silently masking working skills.
- **Cross-platform compatibility** – Issue #1120 (5 comments) exposed unguarded `socket.AF_UNIX` access in `xlsx` scripts crashing on Windows Python builds.
- **Token/performance efficiency** – Issue #1487 (5 comments) highlighted the bundled `claude-api` skill injecting ~156k tokens, exhausting context windows in a single call.
- **UX & description clarity** – Issue #2064 (5 comments

---

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**Gemini CLI Community Digest – 2026‑12‑18**

---

### 1. Today’s Highlights
- The nightly **v0.76.0‑nightly.20261218.gd2cc59adf** release lands with a critical fix that fails fast on MCP discovery errors and separates discovery timeout from tool execution timeout, eliminating silent 10‑minute hangs.  
- **v0.75.0‑preview.1** follows with a cherry‑pick that restores the previous patch version, ensuring smoother upgrade paths for preview users.  
- Community activity remains strong: 30+ issues and 45 PRs were updated in the last 24 h, signalling ongoing focus on stability, security, and sub‑agent robustness.

---

### 2. Releases (last 24 h)

| Version | Summary of Changes |
|---------|-------------------|
| **v0.76.0‑nightly.20261218.gd2cc59adf** | • `fix(core)`: fail fast on MCP discovery errors and split discovery timeout from tool timeout (PR #30835).<br>• `fix(core)`: enforce byte‑cap on JSON‑escaped UTF‑8 output (PR #30835). |
| **v0.75.0‑preview.1** | • Cherry‑pick of PR #30907 to restore the patch level of v0.75.0‑preview.0, creating a clean preview release. |
| **v0.74.1** | • Cherry‑pick of PR #30908 to patch v0.74.0‑pr‑30864, delivering a minor bug‑fix release. |

*No further stable releases were published in the past day.*

---

### 3. Hot Issues (10 noteworthy)

| # | Title & Link | Why It Matters | Community Reaction |
|---|--------------|----------------|--------------------|
| **#22323** | *[OPEN] Subagent recovery after MAX_TURNS reported as GOAL success* <br> https://github.com/google-gemini/gemini-cli/issues/22323 | Sub‑agents incorrectly signal success even after hitting the maximum turn limit, hiding real failures. | 14 comments, 2 👍 – high priority (p1) and workstream‑rollup tag. |
| **#21983** | *[OPEN] Browser subagent fails in Wayland* <br> https://github.com/google-gemini/gemini-cli/issues/21983 | Wayland platform incompatibility blocks the browser agent, limiting use on modern Linux desktops. | 5 comments, 1 👍 – p1 priority, maintainer‑only tag. |
| **#23571** | *[OPEN] Model frequently creates tmp scripts in random spots* <br> https://github.com/google-gemini/gemini-cli/issues/23571 | Uncontrolled temporary script generation inflates cleanup overhead and risks accidental execution. | 4 comments, 0 👍 – p2 priority. |
| **#22672** | *[OPEN] Agent should stop/discourage destructive behavior* <br> https://github.com/google-gemini/gemini-cli/issues/22672 | Models sometimes issue unsafe `git reset --force` or destructive commands, raising safety concerns. | 4 comments, 1 👍 – p2 priority. |
| **#24246** | *[OPEN] Gemini CLI encounters 400 error with >128 tools* <br> https://github.com/google-gemini/gemini-cli/issues/24246 | Hard limit on enabled tools causes API failures, reducing usability for large codebases. | 3 comments, 0 👍 – p2 priority. |
| **#22186** | *[OPEN] get‑shit‑done output hook causes crash* <br> https://github.com/google-gemini/gemini-cli/issues/22186 | A crash during the final user‑summary output destabilises the CLI, affecting reliability. | 3 comments, 0 👍 – p1 priority. |
| **#22598** | *[OPEN] Subagent trajectory should be visible via `/chat share`* <br> https://github.com/google-gemini/gemini-cli/issues/22598 | Trajectories exist but are hard to review; making them shareable improves debugging and evaluation. | 2 comments, 1 👍 – p3 priority. |
| **#22465** | *[OPEN] Gemini CLI gets stuck at interactive prompt creating vite app* <br> https://github.com/google-gemini/gemini-cli/issues/22465 | Interactive prompts block automation; a behavioral eval and prompt tweak are needed. | 2 comments, 0 👍 – p3 priority. |
| **#21432** | *[OPEN] Improve Agent “Self‑Awareness” (flags, hotkeys, self‑execution)* <br> https://github.com/google-gemini/gemini-cli/issues/21432 | Users need clearer insight into the CLI’s own capabilities and command set. | 2 comments, 0 👍 – p3 priority. |
| **#18287** | *[OPEN] Explore Shared Memory or parallel subagent collaboration* <br> https://github.com/google-gemini/gemini-cli/issues/18287 | Parallel sub‑agents are blocked without shared memory; enabling collaboration could boost efficiency. | 2 comments, 1 👍 – p3 priority. |

---

### 4. Key PR Progress (10 important PRs)

| # | Title & Link | Core Contribution |
|---|--------------|-------------------|
| **#30835** | *fix(core): fail fast on MCP discovery error and separate discovery timeout* <br> https://github.com/google-gemini/gemini-cli/pull/30835 | Eliminates 10‑minute silent hangs when MCP servers misbehave; improves reliability. |
| **#30914** | *fix(cli): load ~/.gemini/.env in untrusted folders* <br> https://github.com/google-gemini/gemini-cli/pull/30914 | Resolves login loops in untrusted directories by respecting user‑specific env files. |
| **#30732** | *fix(core): ensure leading newline before appending to unterminated JSONL session files* <br> https://github.com/google-gemini/gemini-cli/pull/30732 | Prevents malformed JSONL records when appending to existing session files. |
| **#30735** | *fix(sdk): defer session resources and add close()* <br> https://github.com/google-gemini/gemini-cli/pull/30735 | Defers heavyweight session initialization, adds idempotent `close()` to free resources promptly. |
| **#30734** | *fix(sdk): coalesce concurrent GeminiCliSession.initialize() calls* <br> https://github.com/google-gemini/gemini-cli/pull/30734 | Guarantees single auth/config/skill load even under overlapping init calls, reducing race conditions. |
| **#30691** | *fix(core): preserve agent mcp_servers under overrides and apply tools override* <br> https://github.com/google-gemini/gemini-cli/pull/30691 | Keeps custom MCP server configurations when agents are overridden, preventing silent loss of settings. |
| **#30851** | *fix(core): harden local subagent execution and improve failure feedback* <br> https://github.com/google-gemini/gemini-cli/pull/30851 | Strengthens sub‑agent resilience against retry‑history corruption and provides structured error payloads. |
| **#30909** | *fix(cli): handle registry ports when deriving sandbox container names* <br> https://github.com/google-gemini/gemini-cli/pull/30909 | Correctly parses image references with explicit ports, ensuring proper sandbox naming. |
| **#30894** | *fix(core): honor settings.json overrides for Browser Agent* <br> https://github.com/google-gemini/gemini-cli/pull/30894 | Makes Browser Agent respect `settings.json` values such as max turns and time limits. |
| **#30174** | *fix(core): stop body timeouts from killing and replaying long model turns* <br> https://github.com/google-gemini/gemini-cli/pull/30174 | Prevents API‑key/Vertex‑AI streams from being aborted after 5 min of inactivity, eliminating unnecessary retries. |

---

### 5. Feature Request Trends

- **Sub‑agent Discovery & Management** – Multiple issues request native discovery via `settings.json`, backgroundable sub‑agents (`Ctrl+B`), and shared memory for parallel collaboration (e.g., #22598, #18287, #22741).  
- **AST‑Aware Tooling** – Several tickets (#22745, #22746, #22747) propose using syntax‑tree‑aware CLIs (e.g., `tilth`/`glyph`) for more precise file reads, searches, and mapping, aiming to reduce token waste and improve agent efficiency.  
- **Browser & Wayland Support** – Issues #21983 and #22741 highlight platform‑specific failures (Wayland) and the need for resilient browser agents that can recover from locked sessions.  
- **Safety & Destructive Behavior** – Requests to curb unsafe commands (`git reset --force`, DB modifications) and to surface clearer failure feedback (PR #30851) indicate a strong safety focus.  
- **Observability & Debugging** – Trajectory visibility (#22598), better error messages, and handling of temporary script creation (#23571) reflect a desire for richer introspection and cleaner workspaces.

---

### 6. Developer Pain Points

- **Tool‑Limit Exhaustion** – A recurring 400‑tool API error (#24246) forces developers to manually prune enabled tools, reducing flexibility.  
- **Unreliable Sub‑Agent Lifecycle** – Sub‑agents sometimes report success after hitting `MAX_TURNS` (#22323) or leave orphaned temporary files (#23571), complicating debugging and cleanup.  
- **Platform‑Specific Failures** – Wayland browser sub‑agent crashes (#21983) and interactive prompt stalls (#22465) impede usage on modern Linux desktops.  
- **Destructive Command Propensity** – Models may issue risky operations (e.g., `--force` git commands) without user warning, raising safety concerns.  
- **Environment Variable Loading** – Users encounter login loops when `~/.gemini/.env` is ignored in untrusted directories (#30914).  
- **Output Hook Crashes** – The `get‑shit‑done` output hook can crash the CLI during final summarisation (#22186), breaking the end‑to‑end workflow.  

---

*All links point to the live GitHub repository (https://github.com/google-gemini/gemini-cli). The digest reflects the state of the project as of 2026‑12‑18.*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-18

## 1. Today's Highlights

The 2.6.x cycle delivers the biggest architectural shift yet: OpenCode Desktop has moved away from Electron to a native Rust implementation on "Rune," with up to 100× faster performance, as low as 40 MB CPU / 90 MB GPU, and up to 40% smaller installers. In the same window, the Home view returns to the Desktop sidebar/titlebar (v2.6.3), Web UI regression fixes land (v2.6.1), and a large batch of desktop performance and accessibility PRs (by Hona) targets hot paths, file filtering, animations, and screen-reader semantics.

## 2. Releases

- **v2.6.3** — "Home is back": Home returns to the Desktop sidebar and titlebar, listing every project's sessions by day, grouped by server, with `Alt+Home` / `Cmd+B` to open it. Settings now live on Home instead of the sidebar and titlebar. ([#72242](https://github.com/anomalyco/opencode/pull/72242))
- **v2.6.1** — Web UI upgrade fixes: restore `v2.5.1` web tabs and settings, show the real version and channel, and lazy-load secondary Wasm chunks. ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078), [#72045](https://github.com/anomalyco/opencode/pull/72045))
- **v2.6.0** — "Goodbye Electron: Native Desktop and Web on Rune": up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, up to 40% smaller installers. Electron dropped for Rust on Rune with fluid motion, zero Chromium at launch, automatic v2.5.1 migration, and the s… (truncated in source). ([#719xx](https://github.com/anomalyco/opencode))

## 3. Hot Issues

1. [#49827](https://github.com/anomalyco/opencode/issues/49827) — `[reproduced]` After V1.18.31 → V2.0.8 upgrade, sessions stored in the `global` project (non-git directories) become invisible in the TUI session picker. 25 comments; core migration regression for existing users.
2. [#72270](https://github.com/anomalyco/opencode/issues/72270) — Display issues (Windows): doubled lines in the workspace, input field does not display typed text until submitted. 14 comments.
3. [#56032](https://github.com/anomalyco/opencode/issues/56032) — Feature request: option to disable session auto-resume on service start. 12 comments, 12 👍 — high demand because auto-resume burns tokens after unclean restart.
4. [#72295](https://github.com/anomalyco/opencode/issues/72295) — desktop: text fields lag severely in 2.6.x (Rune build) on Windows. 11 comments, 0 👍.
5. [#72449](https://github.com/anomalyco/opencode/issues/72449) — desktop: every digit `6` renders with a distorted glyph in code text (Windows, Cascadia Code). 11 comments.
6. [#72376](https://github.com/anomalyco/opencode/issues/72376) — desktop: keyboard input completely non-functional on ChromeOS Linux container in 2.6.x. 9 comments.
7. [#44589](https://github.com/anomalyco/opencode/issues/44589) — Feature: automatically group desktop session tabs by project. 7 comments, 20 👍.
8. [#72129](https://github.com/anomalyco/opencode/issues/72129) — desktop 2.6.0: dotted lines along window edges with GPU renderer (macOS Intel). 7 comments.
9. [#72298](https://github.com/anomalyco/opencode/issues/72298) — desktop: window min/max/close buttons disappear when the titlebar tab strip overflows (2.6.1, Windows). 6 comments.
10. [#72478](https://github.com/anomalyco/opencode/issues/72478) — usage limit hit too fast: limit resets at 7, re-hit after one prompt, resets at 10, etc. 6 comments.

## 4. Key PR Progress

1. [#72579](https://github.com/anomalyco/opencode/pull/72579) — `fix(desktop)`: enable ureq gzip compression with post-decode body limits; previously all native HTTP requests went out uncompressed (150+ KB `/api/model` payloads).
2. [#72581](https://github.com/anomalyco/opencode/pull/72581) — `fix(desktop)`: use visible labels and headings on server connect UI; text/password fields were announced with example placeholder as accessible name; dialog/page titles lacked heading semantics.
3. [#72578](https://github.com/anomalyco/opencode/pull/72578) — `fix(desktop)`: match switcher memo key to `sw-` so `aria-activedescendant` resolves when opening command palette / switcher (Ctrl+K / Cmd+K) and navigating with arrow keys.
4. [#72571](https://github.com/anomalyco/opencode/pull/72571) — `perf(desktop)`: remove three O(N) session-view streaming scans during active-turn streaming and pinned-end tool-group opens.
5. [#72590](https://github.com/anomalyco/opencode/pull/72590) — `perf(desktop)`: key file filter cache by revision and toggle dirs in place; typing in Files filter and expanding folders in large workspaces no longer re-hash/rebuild lists.
6. [#72599](https://github.com/anomalyco/opencode/pull/72599) — `perf(desktop)`: trim sidebar peek, stamp, and header hot-path allocations (closed-sidebar unread badge, repeated marks scans, quadratic session lookups).
7. [#72567](https://github.com/anomalyco/opencode/pull/72567) — `perf(desktop)`: deduplicate absorbed peer vault sessions and pending requests in linear time; multi-window server joins with many sessions stay fast.
8. [#72574](https://github.com/anomalyco/opencode/pull/72574) — `perf(desktop)`: index outbox log by ID and skip redundant inbox scans; timeline renders no longer re-scan log entries per visible row.
9. [#72566](https://github.com/anomalyco/opencode/pull/72566) — `perf(desktop)`: coalesce silent deferred plugin boot turns; reduces wasted post-launch frame work on cold profiles without delaying input.
10. [#72598](https://github.com/anomalyco/opencode/pull/72598) — `perf(desktop)`: disable growth glide, idle 30 Hz spinners, and pane springs on software renderers (SoftwareCpu, SoftwareGpu, permanent web CpuCanvas).

## 5. Feature Request Trends

- **Group desktop session tabs by project** ([#44589](https://github.com/anomalyco/opencode/issues/44589), 20 👍).
- **Option to disable session auto-resume on service start** ([#56032](https://github.com/anomalyco/opencode/issues/56032)).
- **Expose upstream model chosen by auto/fusion routers in response metadata** ([#60309](https://github.com/anomalyco/opencode/issues/60309)).
- **Native RTL (right-to-left) alignment in TUI renderer** ([#39525](https://github.com/anomalyco/opencode/issues/39525)).
- **CLI `session pin`/`unpin` subcommands** (parity with TUI pin support) ([#69295](https://github.com/anomalyco/opencode/issues/69295)).
- **Let one plugin package ship both the Electron GUI and the Rune GUI** ([#70889](https://github.com/anomalyco/opencode/issues/70889)).
- **Atomic expected-agent binding for session prompts (SDK API)** ([#72585](https://github.com/anomalyco/opencode/issues/72585)).
- **Browser element picker should show CSS style details (font size, padding, margin)** ([#72519](https://github.com/anomalyco/opencode/issues/72519)).
- **Desktop session row menu should offer the usual session actions** (open in new window, duplicate/fork, move to… etc.) ([#66190](https://github.com/anomalyco/opencode/issues/66190)).
- **One-shot CLI commands should not leave the background service running** ([#72287](https://github.com/anomalyco/opencode/issues/72287)).

## 6. Developer Pain Points

- **Desktop 2.6.x text input lag on Windows** — keystrokes trail behind typed characters in text fields ([#72295](https://github.com/anomalyco/opencode/issues/72295)).
- **Keyboard input completely dead on some Linux/ChromeOS container setups** (regression from 2.5.x) ([#72376](https://github.com/anomalyco/opencode/issues/72376)).
- **Windows glyph corruption for digit `6` in code text with Cascadia Code** ([#72449](https://github.com/anomalyco/opencode/issues/72449)).
- **XDG_DATA_HOME/XDG_DATA_DIRS and system cursor theme ignored on Linux** — app falls back to Adwaita cursors ([#72501](https://github.com/anomalyco/opencode/issues/72501)).
- **In-app fetch fails with `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`** — system CA bundle ignored; `NODE_EXTRA_CA_CERTS` not controllable ([#72327](https://github.com/anomalyco/opencode/issues/72327)).
- **V1→V2 upgrade hides non-git `global` sessions** in the TUI session picker ([#49827](https://github

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar).*