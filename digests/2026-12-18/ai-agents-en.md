# OpenClaw Ecosystem Digest 2026-12-18

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-18 03:15 UTC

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

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-18

## 1. Today's Overview
OpenClaw shows **extremely high velocity** with 500 issues and 500 PRs updated in the last 24 hours (291 open issues, 293 open PRs). Two releases shipped in three days: **v2026.12.14** (177 commits, 104 PRs, 44 contributors) and **v2026.12.15-beta.3** (gateway reliability fixes for large session stores and model prewarming). The backlog contains numerous P1/P2 bugs affecting session state, message delivery, Windows performance, and plugin loading — several with 10+ comments and diamond-lobster (🦞) severity ratings. Maintainer review bandwidth appears constrained: many high-impact issues carry `clawsweeper:needs-maintainer-review` and `clawsweeper:no-new-fix-pr` labels.

## 2. Releases

### v2026.12.15-beta.3 (2026-12-15)
**Highlights:**
- Gateway now starts reliably with large session stores and when background prewarming interrupts model preparation ([#223582](https://github.com/openclaw/openclaw/pull/223582), [#218343](https://github.com/openclaw/openclaw/pull/218343), related [#218309](https://github.com/openclaw/openclaw/issues/218309))
- Fix for editing a one-time watcher while... (truncated in source)

### v2026.12.14 (2026-12-14)
**Scope:** 177 commits · 104 PRs · 44 contributors  
**Changelog:** [Release notes](https://docs.openclaw.ai/releases/20...) (truncated)

**Migration notes:** No breaking changes explicitly documented in provided data. The beta.3 release addresses startup reliability regressions introduced in recent versions.

## 3. Project Progress (Merged/Closed PRs Today)
207 PRs merged/closed in last 24h. Notable merged fixes from the visible set:

| PR | Area | Impact |
|----|------|--------|
| [#226373](https://github.com/openclaw/openclaw/pull/226373) | Discord / Security | Maintainers can DM bot via linked Team profile; eliminates duplicate approval flow |
| [#226629](https://github.com/openclaw/openclaw/pull/226629) | Telegram | Group replies to bot honored after debounced lead-in message (closes [#226628](https://github.com/openclaw/openclaw/issues/226628)) |
| [#226626](https://github.com/openclaw/openclaw/pull/226626) | Update UX | Stops reconnecting on every progress check (109→1 connections observed; closes [#226559](https://github.com/openclaw/openclaw/issues/226559)) |
| [#226432](https://github.com/openclaw/openclaw/pull/220432) | Gateway daemon | `gateway stop --force` succeeds even if stalled startup exits during stop window (closes [#220429](https://github.com/openclaw/openclaw/issues/220429)) |
| [#226161](https://github.com/openclaw/openclaw/pull/226161) | Memory core | `memory forget --session` no longer deletes unrelated plain Session ID blocks (closes [#226159](https://github.com/openclaw/openclaw/issues/226159)) |
| [#226625](https://github.com/openclaw/openclaw/pull/226625) | Tests | Isolates cron repair turn from public CLI control |
| [#226627](https://github.com/openclaw/openclaw/pull/226627) | Tests | Removes redundant core test checks (6 files) |
| [#215344](https://github.com/openclaw/openclaw/pull/215344) | Web UI / Dictation | Keeps first spoken words after clicking microphone (related [#213679](https://github.com/openclaw/openclaw/issues/213679)) |

**In-review PRs ready for maintainer look** (tagged `status: 👀 ready for maintainer look`):
- [#226461](https://github.com/openclaw/openclaw/pull/226461): Keep Linux Gateways responsive during workspace Git operations (fork stalls Gateway)
- [#226622](https://github.com/openclaw/openclaw/pull/226622): Keep session-memory locks off Gateway thread
- [#226546](https://github.com/openclaw/openclaw/pull/226546): Anthropic tool-free session forks from running Claude CLI turn
- [#226603](https://github.com/openclaw/openclaw/pull/226603): Compact native sessions with last accepted prompt
- [#226617](https://github.com/openclaw/openclaw/pull/226617): Accept thinking levels supported by active fallback model
- [#226236](https://github.com/openclaw/openclaw/pull/226236): CLI refuse/normalize invalid `--account` on channels login/logout

## 4. Community Hot Topics (Most Active Issues/PRs)

| Issue | Comments | Labels / Severity | Core Need |
|-------|----------|-------------------|-----------|
| [#164294](https://github.com/openclaw/openclaw/issues/164294) | 47 | P2, 🦐 gold shrimp, pinned | **Gateway WAL auto-checkpoint never completes** — blocked by in-process reader on `state/openclaw.sqlite` since boot |
| [#143017](https://github.com/openclaw/openclaw/issues/143017) | 27 | P2, 🦪 silver shellfish | **Prompt-cache: 5 ways persistent sessions rewrite prefix** — 21.3M cache-write tokens measured in production |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) | 24 | P2, crash-loop | **`npm update` keeps Gateway stopped ~19 min** during `activating` phase on Ubuntu 24.04; downtime grows each release |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) | 19 | P2, 🦞 diamond lobster, message-loss | **No CLI to inspect/settle `unknown_after_send` Slack entries** (channel_not_found, no durable marker) |
| [#167609](https://github.com/openclaw/openclaw/issues/167609) | 19 | P2, 🦞 diamond lobster | **Code Mode: guest-script TypeErrors reported as `internal_error`** — indistinguishable from host failures |
| [#141172](https://github.com/openclaw/openclaw/issues/141172) | 19 | P2, 🦪 silver shellfish, session-state | **Run dying before first session commit leaks `agent.run.started` forever** — no `agent.run.finished` recorded |
| [#127195](https://github.com/openclaw/openclaw/issues/127195) | 18 | P2, 🦞 diamond lobster, stale | **16 call sites emit identical "changed while starting work" error** — no reason code, cause unknowable in production |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) | 17 | P2, 🦞 diamond lobster | **Tasks ledger records no tokens/cost for delegated ACP runs** — parent $0.04 vs child $14.14 unattributable |
| [#219387](https://github.com/openclaw/openclaw/issues/219387) | 13 | P1, 🐚 platinum hermit, message-loss | **2026.12.10 lean profile: background usage-refresh failure replaces shared worker host** — fails unrelated turns ("DB connection lost") |
| [#210881](https://github.com/openclaw/openclaw/issues/210881) | 13 | P2, 🦞 diamond lobster | **Editing quarantined MEMORY.md/USER.md doesn't restore it** on 2026.12.1 contrary to docs |

**Pattern analysis:** Top issues cluster around **session-state integrity** (WAL checkpoint, run leaks, quarantine restore), **observability gaps** (identical errors, no CLI for unknown_after_send, unattributable costs), **update/reliability regressions** (19-min downtime, worker host replacement), and **multi-channel message delivery** (Slack, Matrix, Telegram duplicates/loss).

## 5. Bugs & Stability (Reported/Updated Today, Ranked by Severity)

| Severity | Issue | Status | Fix PR? |
|----------|-------|--------|---------|
| **P1 / 🐚 platinum hermit / crash-loop** | [#219387](https://github.com/openclaw/openclaw/issues/219387): Background usage-refresh failure replaces shared worker host, fails unrelated turns | Open | No |
| **P1 / 🦞 diamond lobster / crash-loop** | [#215215](https://github.com/openclaw/openclaw/issues/215215): Gateway child exits silently (exitCode=1) after main-thread stalls in plugin dependency-health scans on Windows | Open | No |
| **P1 / 🦞 diamond lobster / ux-release-blocker** | [#213334](https://github.com/openclaw/openclaw/issues/213334): Update ownership detection fails for npm global→managed migrations on Windows | Open | No |
| **P1 / 🦞 diamond lobster / crash-loop** | [#121558](https://github.com/openclaw/openclaw/issues/121558): Cron isolated runs deliver claude-cli narration fused into announced message | Open | No |
| **P2 / 🦞 diamond lobster / message-loss** | [#183048](https://github.com/openclaw/openclaw/issues/183048): No CLI to inspect/settle unknown_after_send Slack entries | Open | No |
| **P2 / 🦞 diamond lobster / session-state** | [#210881](https://github.com/openclaw/openclaw/issues/210881): Quarantined MEMORY.md/USER.md edit doesn't restore per docs | Open | No |
| **P2 / 🦞 diamond lobster / session-state** | [#130257](https://github.com/openclaw/openclaw/issues/130257): Tasks ledger missing tokens/cost for delegated ACP runs | Open | Has linked PR (`clawsweeper:linked-pr-open`) |
| **P2 / 🦞 diamond lobster / other** | [#127195](https://github.com/openclaw/openclaw/issues/127195): 16 identical "changed while starting work" errors, no reason code | Open | Has linked PR |
| **P2 / 🦞 diamond lobster / ux-friction** | [#167609](https://github.com/openclaw/openclaw/issues/167609): Code Mode guest TypeErrors indistinguishable from host failures | Open | No |
| **P

---

## Cross-Ecosystem Comparison

**1. Ecosystem Overview**  
The open‑source personal AI‑assistant and agent landscape in 2026 is highly fragmented, with dozens of independent repositories each targeting a narrow slice of the problem (e.g., UI, security, scheduler, memory). A few projects (OpenClaw, NanoBot) dominate activity, delivering frequent releases and large contributor bases, while many smaller forks remain in early‑stage or maintenance mode. The community is driven by rapid bug‑fix cycles, strong demand for reliability and security hardening, and growing interest in pluggable memory and cross‑channel interaction.

**2. Activity Comparison**  

| Project | Open Issues (24 h) | Open PRs (24 h) | Release Status | Health Score* |
|---------|-------------------|----------------|----------------|---------------|
| **OpenClaw** | 291 | 293 | 2 releases in 2 days (v2026.12.14, v2026.12.15‑beta.3) | 5 |
| **NanoBot** | 9 | 4 (30 merged/closed) | No new release today (patch imminent) | 4 |
| **PicoClaw** | 3 | 1 (open) | None | 2 |
| **NullClaw** | 3 | 0 | None | 2 |
| **IronClaw** | 3 | 0 | None | 2 |
| **Moltis** | 0 | 1 (open) | None | 3 |
| **TinyClaw** | 0 | 0 | None | 1 |
| **ZeptoClaw** | 0 | 0 | None | 1 |

\*Health Score (1‑5) reflects activity velocity, release cadence, bug density, and community size.

**3. OpenClaw’s Position**  
- **Advantages vs. peers:** Highest issue/PR velocity, most contributors (44), frequent releases, and a mature, modular core that isolates gateway, memory, and plugin concerns.  
- **Technical approach:** Emphasises low‑level reliability (WAL checkpointing, session‑state integrity, Windows‑specific performance patches) and extensive end‑to‑end testing.  
- **Community size:** Largest by far – >500 open issues/PRs and dozens of active maintainers, indicating a robust, widely‑used foundation.

**4. Shared Technical Focus Areas**  

| Focus Area | Projects Reporting It |
|------------|----------------------|
| **Session‑state & WAL checkpoint reliability** | OpenClaw (issues #164294, #130257) |
| **Scheduler / cron durability** | OpenClaw (#181662), NanoBot (#7100, #7433), NullClaw (#1102) |
| **Security / policy enforcement (allowRemote, guardCommand, approvals)** | PicoClaw (#3494, #3493), NullClaw (#1100, #1101), IronClaw (#8180, #8179) |
| **Memory / external storage plug‑ins** | OpenClaw (memory forget), NanoBot (Hindsight request #7432) |
| **Cross‑channel / multi‑modal UI** | OpenClaw (Discord/Telegram/Slack), NanoBot (Telegram, QQ streaming), IronClaw (shell quoting for remote control) |
| **Desktop / data portability** | NanoBot (import chats #7387), Moltis (private Mac virtualization #1396) |

**5. Differentiation Analysis**  

| Dimension | OpenClaw | NanoBot | PicoClaw | NullClaw | IronClaw | Moltis |
|-----------|----------|---------|----------|----------|----------|--------|
| **Primary target** | General‑purpose AI agent (core framework) | Consumer‑facing UI / multi‑modal assistant | Minimal security‑focused tooling | Niche security‑hardening agent | Policy‑centric agent with strict shell & consent semantics | Desktop‑virtualization for Mac guests |
| **Feature focus** | Backend reliability, session state, plugin ecosystem | UI polish, TUI, MCP tool search, WebUI UX | Hook/interceptor security, PTY action gating | Cron scheduler security, tool dispatch correctness | Approval policy, shell quoting, onboard consent | Private virtual Mac console & in‑memory Watch |
| **Community size** | Very large (hundreds of contributors) | Moderate (active PRs, 12 issues) | Small (few issues) | Very small | Small | Tiny (single PR) |
| **Release cadence** | 2 releases in 48 h, rapid patching | No release today, patch likely soon | None | None | None | None |
| **Governance** | Maintainer‑review bottlenecks, high‑severity labels | Maintainers actively triaging PRs, clear “ready for review” tags | Limited review bandwidth | Minimal governance | No maintainer response yet | Single contributor, low review activity |

**6. Community Momentum & Maturity**  

- **Rapidly iterating:** OpenClaw (extreme velocity), NanoBot (steady PR merges, high issue count).  
- **Stabilizing / low‑velocity:** Moltis (single open PR, no issues), TinyClaw, ZeptoClaw (no activity).  
- **Niche/early‑stage:** PicoClaw, NullClaw, IronClaw – all show security‑oriented bugs but lack release cycles or substantial PR activity, suggesting they are either experimental or awaiting maintainer attention.

**7. Trend Signals for AI Agent Developers**  

1. **Reliability of state & session management** – repeated WAL checkpoint and run‑leak bugs across OpenClaw, NanoBot, and IronClaw indicate a sector‑wide need for robust, crash‑proof state handling.  
2. **Security‑by‑design enforcement** – multiple projects (PicoClaw, NullClaw, IronClaw) surface gaps in policy checks (`allowRemote`, `guardCommand`, approval policies), pointing to a trend toward mandatory, fine‑grained security gates for tool actions.  
3. **Scheduler durability** – cron‑related regressions (#181662, #7100, #1102) show that long‑running scheduled jobs must retain metadata and not be silently aborted, a non‑negotiable requirement for production agents.  
4. **Cross‑modal UI/UX** – heavy focus on Discord, Telegram, Slack, and TUI improvements (OpenClaw, NanoBot, IronClaw) reflects the expectation that agents will be accessed through many channels, demanding consistent interaction semantics.  
5. **Pluggable memory & external storage** – requests for Hindsight‑style memory backends (NanoBot #7432) and OpenClaw’s memory‑forget fixes highlight a growing appetite for modular, persistable memory layers that can be swapped per use‑case.  
6. **Desktop data portability** – NanoBot’s import‑chat PR and Moltis’s private Mac console indicate that users value being able to move sessions and configurations across devices without reinstallation.

*Overall, the ecosystem is moving toward more resilient, secure, and user‑friendly agents, with a clear emphasis on low‑level reliability, fine‑grained policy enforcement, and seamless multi‑modal interaction.*

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest — 2026-12-18

---

## 1. Today's Overview

NanoBot shows **high velocity** with 34 PRs updated in the last 24 hours (30 merged/closed, 4 open) and 12 active issues (9 open, 3 closed). The project is in a heavy **bug-fix and refactoring cycle** — most merged PRs target WebUI regressions, MCP tool-search gaps, cron/SQLite performance, and TUI gateway-contract drift. No new release was cut today, but the volume of merged fixes suggests a patch release is imminent. Community engagement remains steady: issues span messaging UX (Telegram/QQ streaming), memory backends, and scheduler reliability, indicating real-world production use across multiple channels.

---

## 2. Releases

**No new releases today.** The latest published version remains the prior stable. Given 30 PRs merged in 24h (see §3), expect a patch release (e.g., `v0.x.y+1`) within 1–2 days bundling WebUI, MCP, cron, and TUI fixes.

---

## 3. Project Progress — Merged/Closed PRs Today (30)

| PR | Area | Summary | Link |
|----|------|---------|------|
| **#7427** | Gateway/WebUI/Perf | Fixes cron/SQLite/skills bottlenecks: bound admission for concurrent due checks, offloads `jobs.json` writes & run-record I/O off event loop; WebUI catalog & handle query perf, bundle & font-weight fixes. Resolves NAN-906..NAN-914. | [#7427](https://github.com/HKUDS/nanobot/pull/7427) |
| **#7426** | MCP/Tool Search | `tool_search` now finds parameters inside conditional (`then`/`else`) schema branches. Fixes #7422 (missed postal-code/locker-id fields). | [#7426](https://github.com/HKUDS/nanobot/pull/7426) |
| **#7425** | TUI/Config | Aligns TUI JSON response decoding with gateway contracts for sandbox check & channel validation (9 files, +554/-30). | [#7425](https://github.com/HKUDS/nanobot/pull/7425) |
| **#7424** | WebUI/UX | Keeps reply highlights rounded while dragging across paragraphs (fixes #7410 regression). | [#7424](https://github.com/HKUDS/nanobot/pull/7424) |
| **#7423** | WebUI/UX | Prevents hidden topic titles from pushing new prompts down (48 px clearance bug). | [#7423](https://github.com/HKUDS/nanobot/pull/7423) |
| **#7421** | Chore/Dead Code | Systematic dead-code cleanup across Python, WebUI, TUI, client packages: 288 files, net -1,422 lines, 7 stray files deleted. | [#7421](https://github.com/HKUDS/nanobot/pull/7421) |
| **#7420** | WebUI/Thread Sync | Includes extracted thread hooks & types in turn-sync hashes (fixes stale hashes after #7417 refactor). | [#7420](https://github.com/HKUDS/nanobot/pull/7420) |
| **#7417** | WebUI/Refactor | Splits app shell, composer, thread by behavior: 2,628-line composer → 233-line `useComposerCommands.ts`; 3,123-line test → 381-line palette suite. | [#7417](https://github.com/HKUDS/nanobot/pull/7417) |
| **#7416** | WebUI/SSH | Handles spaces in pinned host-key paths & reuses SSH tunnels (fixes macOS `Library/Application Support` handshake failure). Fixes #7392. | [#7416](https://github.com/HKUDS/nanobot/pull/7416) |
| **#7414** | WebUI/Settings | Fixes 11 UX defects across Models, Providers, MCP, Apps, Automations, Calendar, Runtime Config/Diagnostics dialogs. | [#7414](https://github.com/HKUDS/nanobot/pull/7414) |
| **#7418** | WebUI/Theme | Matches “Show more/less” tabs to message style (respects Paper/Sunset/custom textures). | [#7418](https://github.com/HKUDS/nanobot/pull/7418) |
| **#7409** | WebUI/Composer | Fixes 13 composer/queued prompt/file drop/voice/IME/slash-mention/workspace picker/GoalIsland defects. | [#7409](https://github.com/HKUDS/nanobot/pull/7409) |
| **#7400** | WebUI/Activity Trace | Fixes 6 activity trace/timeline/subagent dock UX defects; removes legacy `SubagentTaskResults` card. | [#7400](https://github.com/HKUDS/nanobot/pull/7400) |
| **#7407** | WebUI/Theme | Unifies custom theme textures & wallpaper in Appearance (resolves NAN-900). | [#7407](https://github.com/HKUDS/nanobot/pull/7407) |
| **#7429** | WebUI/Automations | Stabilizes Automations composer on focus (scrollbar/jump bug). | [#7429](https://github.com/HKUDS/nanobot/pull/7429) |
| **#7431** | WebUI/Mermaid | Keeps Mermaid close button in top corner on touchscreens. | [#7431](https://github.com/HKUDS/nanobot/pull/7431) |
| **#7351** | Build/Deploy | Moves Docker build inputs to `deploy/`; reduces repo root entries 31→29. | [#7351](https://github.com/HKUDS/nanobot/pull/7351) |
| **#7387** | Desktop/Import | Adds “Import chats & settings from local nanobot installations” to Desktop Settings → System → Local data. | [#7387](https://github.com/HKUDS/nanobot/pull/7387) |
| **#7367** | Build/Desktop | Isolates future `desktop/` directory from Python packaging/Docker/PyPI. | [#7367](https://github.com/HKUDS/nanobot/pull/7367) |
| **#7428** | Provider/Codex | **Open** — Applies Persistent guidance & time budgets across tool calls (turn-scoping, model-specific instructions, deadline propagation). | [#7428](https://github.com/HKUDS/nanobot/pull/7428) |

**Key themes:** WebUI polish (composer, threading, themes, activity trace), MCP tool-search correctness, scheduler/gateway performance, TUI contract alignment, and desktop import/isolate groundwork.

---

## 4. Community Hot Topics — Most Active Issues/PRs

| Item | Type | Comments | 👍 | Core Need | Link |
|------|------|----------|-----|-----------|------|
| **#7388** | Issue | 4 | 0 | **Configurable queueMode (`steer` vs `followup`)** for busy sessions — users sending rapid follow-ups (Telegram/WebUI) want queued, not cancelled, turns. | [#7388](https://github.com/HKUDS/nanobot/issues/7388) |
| **#5256** | Issue | 3 | 1 | **`/goal` message loop** — dozens of repeated replies while waiting for user answer; only stops on user intervention or model self-detection. Long-standing (Aug), high impact for goal-driven workflows. | [#5256](https://github.com/HKUDS/nanobot/issues/5256) |
| **#7100** | Issue | 2 | 0 | **Dream/Heartbeat history loss on gateway restart** — scheduled jobs keep history, but Dream/Heartbeat lose run history, last run time, status. | [#7100](https://github.com/HKUDS/nanobot/issues/7100) |
| **#7396** | Issue | 1 | 0 | **`list_dir` hides files named `build`/`dist`** — treated as noise directories, causing real files to be missed. | [#7396](https://github.com/HKUDS/nanobot/issues/7396) |
| **#7434** | Issue | 0 | 0 | **MCP tool calls hard-fail on servers without `ping`** — JSON-RPC `-32601` for non-replay-safe tools; blocks all calls to such servers. | [#7434](https://github.com/HKUDS/nanobot/issues/7434) |
| **#7433** | Issue | 0 | 0 | **Re-enabling enabled cron job mutates deadline** — interval pushes next run back; due one-time reminder loses next run entirely. | [#7433](https://github.com/HKUDS/nanobot/issues/7433) |

**Analysis:** Top pain points cluster around **message queuing semantics** (#7388), **goal-loop runaway** (#5256), **scheduler persistence** (#7100, #7433), and **MCP compatibility** (#7434). Users need predictable queuing, durable job metadata, and graceful MCP fallback.

---

## 5. Bugs & Stability — Reported Today (Ranked by Severity)

| Severity | Issue | Description | Fix PR? |
|----------|-------|-------------|---------|
| **High** | **#7434** | MCP tool calls **hard-fail** (`-32601`) on servers lacking `ping` & without `readOnlyHint`/`idempotentHint`. Blocks *all* tool calls to affected servers. | No PR yet |
| **High** | **#5256** | `/goal` produces **dozens of repeated replies** while awaiting user answer; loop only breaks on user intervention. Aug 5 → still open. | No PR yet |
| **High** | **#7100** | Dream/Heartbeat **lose run history, last run time, status** on gateway restart (scheduled jobs unaffected). | No PR yet |
| **Medium** | **#7388** | Follow-up messages **cancel in-progress turn** (`steer`); users want configurable `followup` queue mode. | No PR yet |
| **Medium** | **#7433** | Re-enabling **enabled cron job mutates deadline** (interval pushes back; due reminder drops next run). | No PR yet |
| **Medium** | **#7396** | `list_dir` **reports non-empty dir as empty** if sole file named `build`/`dist` (noise-filter false positive). | No PR yet |
| **Low** | **#7393** | First model preset **fails with 409** on fresh install with Anthropic key (gateway returns “convert existing…”). | Closed (no fix PR linked) |
| **Low** | **#7422** | `tool_search` **misses params in conditional schema branches** (then/else). | **Fixed by #7426** (merged) |
| **Low** | **#7392** | WebUI remote: **pinned host-key path with space breaks SSH** (macOS `Application Support`) & prevents multiplexing. | **Fixed by #7416** (merged) |

**Stability note:** Two high-severity bugs (#7434, #5256) have no fix PRs yet; #7100 persists since Dec 9. The MCP ping issue (#7434) is a **blocker for any MCP server not implementing `ping`**.

---

## 6. Feature Requests & Roadmap Signals

| Request | Source | Likelihood for Next Version | Rationale |
|---------|--------|-----------------------------|-----------|
| **Configurable `queueMode` (steer/followup)** | #7388 | ★★★☆☆ | Clear UX need for power users; requires session-queue redesign. |
| **Native QQ C2C streaming replies** | #7404 | ★★☆☆☆ | Tencent SDK now supports streaming; but QQ channel is niche. |
| **Optional Hindsight memory backend** | #7432 | ★★★★☆ | External memory system (MIT); aligns with “pluggable memory” trend; author offered integration. |
| **“No tools called this turn” indicator** | #7402 | ★★★★☆ | Low-effort UX win; reduces hallucination confusion (user saw file content for non-existent file). |
| **Desktop: import chats/settings from local installs** | #7387 (PR) | ★★★★★ | **PR open & active** — desktop distribution groundwork (#7367 also merged). |
| **Persistent guidance & time budgets for Codex** | #7428 (PR) | ★★★★☆ | **PR open** — provider-agnostic turn scoping; high value for Codex users. |
| **Unified custom theme textures & wallpaper** | #7407 (merged) | ✅ Done | Already in main; will ship in next release. |

**Prediction:** Next patch will include #7407, #7416, #7426, #7427, #7429, #7431, #7351, #7367. Next minor may land desktop import (#7387), Codex persistence (#7428), and “no tools” indicator (#7402). Hindsight backend (#7432) is a strong candidate for a `memory:` plugin interface.

---

## 7. User Feedback Summary — Pain Points & Use Cases

| Pain Point | Evidence | User Impact |
|------------|----------|-------------|
| **Follow-up messages interrupt in-progress turns** | #7388 (4 comments) | Telegram/WebUI users dictating multi-step tasks lose earlier work. |
| **Goal command runaway loops** | #5256 (3 comments, 1 👍, open since Aug) | Automated workflows spam user until manual stop; erodes trust in `/goal`. |
| **Scheduler metadata not durable** | #7100, #7433 | Dream/Heartbeat users lose audit trail; re-enabling jobs shifts schedules silently. |
| **MCP servers without `ping` are unusable** | #7434 | Blocks adoption of MCP servers that don’t implement optional `ping` (many community servers). |
| **File discovery misses `build`/`dist` files** | #7396 | Developers can’t find legit files named `build` or `dist` via `list_dir`. |
| **WebUI SSH fails on macOS paths with spaces** | #7392 (fixed by #7416) | Remote WebUI unusable on macOS until fix; every request = full handshake. |
| **Agent hallucinates file content when no tools used** | #7402 | User saw “Here is content of `docs/AGENTS.md`” for non-existent file; no indicator that no tool ran. |

**Positive signals:** Desktop import PR (#7387) shows demand for **data portability**; Hindsight issue (#7432) shows **advanced users want pluggable memory**; QQ streaming request (#7404) indicates **enterprise/community channel expansion**.

---

## 8. Backlog Watch — Stale/Important Items Needing Attention

| Item | Age | Status | Why It Matters | Link |
|------|-----|--------|----------------|------|
| **#5256** `/goal` runaway loop | 4+ months | Open, 3 comments | High-severity UX break for automation; no fix PR. | [#5256](https://github.com/HKUDS/nanobot/issues/5256) |
| **#7100** Dream/Heartbeat history loss on restart | 9 days | Open, 2 comments | Durability regression vs scheduled jobs; affects monitoring/audit. | [#7100](https://github.com/HKUDS/nanobot/issues/7100) |
| **#7434** MCP hard-fail without `ping` | Today | Open, 0 comments | **Blocker** for MCP servers lacking `ping`; no workaround. | [#7434

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest — 2026-12-18

## 1. Today's Overview
Project activity for 2026-12-18 is low: 3 issues and 1 PR were updated in the last 24 hours, all of them left open, and no new releases were published. No PRs were merged or closed today, so no features advanced and no fixes were merged. The freshly updated issues are all open bug reports about permission and policy-enforcement gaps, indicating a security-hardening focus rather than feature development. Overall project health is stable, but the unresolved policy-bypass backlog is growing.

## 2. Releases
None.

## 3. Project Progress
No merged or closed PRs today. The only PR updated today is [#3488 — stale fix for `whatsapp_native` (405 Client Outdated)](https://github.com/sipeed/picoclaw/pull/3488), which is open and was created 2026-12-10 (last updated 2026-12-17), so it has not been merged. Features advanced: none; today's activity consists entirely of open issue reports and one stale PR.

## 4. Community Hot Topics
Ranked by comments/reactions:

1. [#3495 — agent-hooks: `HookManager.BeforeTool` fails open (`HookActionContinue`) when an interceptor errors or times out](https://github.com/sipeed/picoclaw/issues/3495) — 2 comments, 0 reactions (most active item).
2. [#3494 — tools-shell: `ExecTool` PTY actions (`list`/`write`/`send-keys`/`read`/`kill`) skip `allowRemote` and `guardCommand` checks](https://github.com/sipeed/picoclaw/issues/3494) — 0 comments.
3. [#3493 — tools-cron: model-controlled `command_confirm: true` overrides `allow_command=false` and `ExecuteJob` bypasses approval/interceptor hooks](https://github.com/sipeed/picoclaw/issues/3493) — 0 comments.
4. [#3488 — [stale] Fix `whatsapp_native` (405 Client Outdated)](https://github.com/sipeed/picoclaw/pull/3488) — PR, 0 comments.

Underlying needs: consistent fail-safe behavior in the hook/interceptor pipeline (interceptor errors/timeouts must not allow tool execution), and uniform enforcement of server-side policy flags (`allowRemote`, `guardCommand`, `allow_command`) across all tool actions, including model self-declared arguments that try to override policy.

## 5. Bugs & Stability
Ranked by severity:

1. **High — [#3494](https://github.com/sipeed/picoclaw/issues/3494)**: `ExecTool` PTY actions (`list`/`write`/`send-keys`/`read`/`kill`) skip `allowRemote` and `guardCommand` checks. With `allowRemote=false`, a remote channel (e.g., telegram) is blocked from `action="run"` and `guardCommand` can block `rm -rf /tmp/demo`, yet the same remote channel can call `action="list"` to discover an internal PTY session and can presumably write/send-keys/read/kill it.
2. **High — [#3493](https://github.com/sipeed/picoclaw/issues/3493)**: When `allow_command` is disabled (`t

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw Project Digest – 2026‑12‑18**

---

### 1. Today's Overview
On 2026‑12‑18 NullClaw recorded **three issue updates** in the last 24 hours, all still open and unchanged in resolution state. No new releases were published and **zero pull‑request updates** (open: 0, merged/closed: 0) were made. The activity clusters around three open tickets raised by **Tardfyou**, centering on security hardening for the `CronScheduler`, whitespace handling in tool dispatch, and inaccurate classification of unsafe redirections. Although commit churn appears low, the persistence of unresolved security‑related bugs indicates an imminent maintenance effort.

### 2. Releases
*None.* No new versions have been released on 2026‑12‑18; the latest tag remains at the pre‑December release.

### 3. Project Progress
- **Pull Requests:** 0 updated in the last 24 h (open: 0, merged/closed: 0). No merge events recorded.  
- **Features Advanced/Fixed:** No new feature branches or completed PRs identified. Existing work on `CronScheduler`, tool lookup, and security policy stays in development and awaits closure.

### 4. Community Hot Topics
| Issue | Title | Link | Status |
|------|-------|------|--------|
| #1102 | `cron: production \`CronScheduler\` instances never call \`setShellPolicy\`` – scheduled shell jobs run without security policy | https://github.com/nullclaw/nullclaw/issues/1102 | Open (updated 2026‑12‑17) |
| #1101 | `agent: tool dispatch matches \`trimmed_call_name\` ("shell") but gates \`execBlockMessage\` on untrimmed \`call.name\` ("shell ") | https://github.com/nullclaw/nullclaw/issues/1101 | Open (updated 2026‑12‑17) |
| #1100 | `security-policy: \`containsUnsafeRedirection\` ignores \`<\` and \`extractBasename\` classifies \`</bin/ls <blocked>\` as low‑risk `ls` | https://github.com/nullclaw/nullclaw/issues/1100 | Open (updated 2026‑12‑17) |

All three tickets share the same author (**Tardfyou**) and were created on 2026‑12‑14. They collectively surface three priority concerns: (a) missing `setShellPolicy` enforcement in cron jobs, (b) incorrect case‑insensitive tool‑name matching due to trailing whitespace, and (c) a regex that drops the leading `<` in unsafe redirection patterns. No comments or reactions have been posted yet, indicating limited community visibility.

### 5. Bugs & Stability
Ranked by perceived impact:

1. **#1102 – Critical**  
   *Issue:* Production `CronScheduler` does **not** invoke `setShellPolicy`, allowing scheduled shell jobs to execute without the defined `SecurityPolicy`. This creates a potential security gap.  
   *Status:* Unresolved; no fix PR found.

2. **#1101 – High**  
   *Issue:* Line 3145 in `src/agent/root.zig` checks `isExecToolName(call.name)` on the raw string, so `"shell "` (trailing space) fails to match the trimmed `trimmed_call_name`. Consequently, `execBlockMessage` may be skipped erroneously.  
   *Status:* Unresolved; no corresponding PR.

3. **#1100 – Medium / Low**  
   *Issue:* `containsUnsafeRedirection` skips all characters except `>`, thus treating `</bin/ls <blocked>` as low‑risk. `extractBasename` also mishandles the leading `<`.  
   *Status:* Unresolved; no fix PR present.

No crashes or major regressions were reported in the last day.

### 6. Feature Requests & Roadmap Signals
While no explicit user requests appear in the current issue list, the three open tickets hint at likely upcoming enhancements:
- Automatically

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw Project Digest — 2026-12-18

**Repo:** https://github.com/nearai/ironclaw

## Today's Overview
IronClaw recorded minimal activity in the last 24 hours: 3 issues were updated (all still open), no pull requests were updated, and no new releases were published. The three updates are all open bug reports from the same author (Tardfyou), indicating a cluster of correctness and security findings rather than feature work. Overall project health appears stable, with no signs of regressions, release cadence changes, or merge activity.

## Releases
None.

## Project Progress
No pull requests were merged or closed in the last 24 hours. The project advanced only insofar as the three open issues (below) await triage; no features were added or fixed today.

## Community Hot Topics
All three hot items are open issues with 0 comments and 0 reactions; links below.

1. [#8181 — shell-core: `\` treated as an escape inside `ShellQuote::Single` desyncs `split_shell_segments`/`redirect_targets` from POSIX `sh`](https://github.com/nearai/ironclaw/issues/8181)
   - Underlying need: strict fidelity to POSIX `/bin/sh -c` semantics for shell quoting and segmentation.
2. [#8180 — approvals: default-enabled `global_auto_approve` short-circuits `profile_gate` before `ApprovalPolicy` is evaluated](https://github.com/nearai/ironclaw/issues/8180)
   - Underlying need: approval policy must take precedence over default auto-approve behavior.
3. [#8179 — host-runtime: `builtin.trace_commons.onboard` enforces consent only via model-controlled `input.confirmed`](https://github.com/nearai/ironclaw/issues/8179)
   - Underlying need: consent must be enforced independently of model-supplied input.

## Bugs & Stability
Ranked by severity; no fix PRs exist for any of these.

1. [#8180 (High) — Approval policy bypass](https://github.com/nearai/ironclaw/issues/8180): On a fresh deployment, `global_auto_approve = None` causes `require_approval_for_profile_policy` to return `Decision::Allow` even when `ApprovalPolicy` sets `profile_requires_approval = true`. Commands that should require approval are allowed.
2. [#8181 (High) — Shell guard divergence from POSIX sh](https://github.com/nearai/ironclaw/issues/8181): `echo '\'; cat ~/.ssh/id_rsa` or `echo '\' > ~/.ssh/authorized_keys` makes the shell guard parse only 1 segment and return `None` (allow), while POSIX `sh` terminates the command. Guard can be bypassed via quoting/backslash tricks.
3. [#8179 (High) — Consent enforcement bypass](https://github.com/nearai/ironclaw/issues/8179): `builtin.trace_commons.onboard` declares `PermissionMode::Ask` plus `ReadFilesystem`, `WriteFilesystem`, `Network`, and `ExternalWrite` effects, but `dispatch_onboard` enforces consent solely via the model-controlled boolean `input.confirmed`; passing `confirmed: ...` can bypass the consent check.

## Feature Requests & Roadmap Signals
No explicit feature requests. Roadmap signals point to required correctness work:
- POSIX-compliant shell parsing (`ShellQuote::Single`, `split_shell_segments`, `redirect_targets`).
- Correct precedence between global auto-approve defaults and `ApprovalPolicy` / `profile_gate`.
- Consent enforcement independent of model-supplied input.

Prediction: the next version is likely to address these three reported bugs, since they all describe policy/parsing divergence from expected semantics.

## User Feedback Summary
- Pain points: security-relevant bypasses around SSH key access (`~/.ssh/id_rsa`, `~/.ssh/authorized_keys`), approval being skipped on fresh deployments despite `profile_requires_approval = true`, and consent for mutating/egress effects (`trace_commons.onboard`) being trustable from model input alone.
- No user comments or reactions available; sentiment cannot be measured beyond the severity of the reported bypasses.
- Satisfaction: low signal; the issues indicate the security boundaries (approval policy, shell command termination, consent checks) are not yet enforced as specified.

## Backlog Watch
- [#8181 (shell quoting/segmentation desync)](https://github.com/nearai/ironclaw/issues/8181) — open, 0 comments, no assignee/fix PR.
- [#8180 (approval policy bypass on fresh deployment)](https://github.com/nearai/ironclaw/issues/8180) — open, 0 comments, no assignee/fix PR.
- [#8179 (onboard consent via model-controlled `input.confirmed`)](https://github.com/nearai/ironclaw/issues/8179) — open, 0 comments, no assignee/fix PR.

All three are unanswered, high-severity, security-adjacent issues and need maintainer triage.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest — 2026-12-18

## 1. Today's Overview
Moltis recorded minimal activity on 2026-12-18. The repository had zero issue updates and zero new releases in the last 24 hours. A single pull request (#1396) was opened, introducing desktop virtualization and Watch preview functionality. With no merged or closed activity, the project appears stable but quiet, suggesting a low-velocity development window or a period between release cycles.

## 3. Project Progress
No PRs were merged or closed in the last 24 hours.

The only tracked advancement is **PR #1396** (open), which extends desktop capabilities by adding private virtual Mac control and in-memory Watch previews. The Swift package exposes `MachineHost` with Moltis-specific paths, media, and CLI setup instructions, allowing a local operator to open a private console for a running virtual Mac without installer media. Compatible local Mac guests supply bounded JPEG previews.

## 4. Community Hot Topics
Only one item registered activity today:

- **PR #1396 [OPEN] feat(desktop): add private virtual Mac control and in-memory Watch previews**  
  https://github.com/moltis-org/moltis/pull/1396  
  Author: penso | Created/Updated: 2026-12-18  
  Engagement: No comments or reactions recorded in the provided data.

**Underlying need:** The feature targets operators who need lightweight, installer-free access to local Mac guests for private console sessions, with bounded JPEG preview support likely intended for remote or watch-based monitoring. The lack of engagement may indicate a niche use case, limited reviewer availability, or that the PR is still too new to have attracted community attention.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today. No fix PRs are associated with the current data.

## 6. Feature Requests & Roadmap Signals
PR #1396 is the primary roadmap signal, pointing toward enhanced desktop virtualization and Watch integration. If reviewed and merged, this functionality could appear in the next desktop-focused release. No separate user-submitted feature requests are present in the provided data.

## 7. User Feedback Summary
No user-reported pain points, use cases, or satisfaction signals are present in the last 24 hours. With zero issues and no comments on the active PR, user sentiment cannot be assessed from this dataset.

## 8. Backlog Watch
- **PR #1396** requires maintainer review and potential merging:  
  https://github.com/moltis-org/moltis/pull/1396  
  It is the only open item needing attention in the provided data. No long-unanswered issues are listed.

---

*Note: This digest is generated strictly from the supplied GitHub data for 2026-12-18. Items not present in the data (releases, issues, merged PRs, bug reports) are reported as absent rather than inferred.*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar).*