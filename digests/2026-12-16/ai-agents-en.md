# OpenClaw Ecosystem Digest 2026-12-16

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-16 10:37 UTC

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

# OpenClaw Project Digest — 2026-12-16

## 1. Today's Overview
OpenClaw is operating at **extremely high velocity** with 500 issues and 500 PRs updated in the last 24 hours (257 issues open, 248 PRs open). Four releases have shipped in the past 4 days (v2026.12.12 → v2026.12.15-beta.2), indicating a rapid iteration cycle. However, the issue backlog reveals **systemic stability concerns**: multiple P0/P1 bugs around session corruption, memory pressure on ARM64, plugin-load stalls, and subagent completion loss. The project is shipping fast but accumulating critical reliability debt.

## 2. Releases
### v2026.12.15-beta.2 (2026-12-15)
- **Fix**: Delivery-check retries no longer send duplicate replies ([#201525](https://github.com/openclaw/openclaw/pull/201525))
- **Fix**: Scheduled jobs in named sessions now return results/alerts to originating chat

### v2026.12.13 (2026-12-13)
- **Feature**: Custom log redaction patterns now **complement** built-in credential masking instead of replacing it ([#218066](https://github.com/openclaw/openclaw/pull/218066))
- **Fix**: Main-session reminders persist to owner after another sender starts direct chat

### v2026.12.15-beta.1 (2026-12-15)
- **Feature**: iPhone Side Chat — open saved chat to ask questions without interrupting agent ([#220405](https://github.com/openclaw/openclaw/pull/220405))
- **Feature**: Send corrections mid-run to ACP agents

### v2026.12.12 (2026-12-12) — Major Release
- **2,017 commits · 1,278 PRs · 200 contributors**
- Full changelog: [Release Notes](https://docs.openclaw.ai/release-notes)

> **Migration Note**: No breaking changes explicitly called out in beta releases, but v2026.12.12 is a major baseline. Operators should review [UPGRADE-SOP-NATIVE.md](https://github.com/openclaw/openclaw/blob/main/governance/UPGRADE-SOP-NATIVE.md) before upgrading production gateways.

## 3. Project Progress (Merged/Closed PRs Today: 252)
| Area | Representative PRs | Focus |
|------|-------------------|-------|
| **Web UI** | [#215876](https://github.com/openclaw/openclaw/pull/215876) (load older conversations without fetching hidden sessions), [#223942](https://github.com/openclaw/openclaw/pull/223942) (screen-reader attachment names) | Performance, accessibility |
| **Mobile** | [#218167](https://github.com/openclaw/openclaw/pull/218167) (Android watch "agent working" state), [#224604](https://github.com/openclaw/openclaw/pull/224604) (iOS Live Activity sound respect) | UX polish |
| **Gateway/Agents** | [#218233](https://github.com/openclaw/openclaw/pull/218233) (keep queued webhooks on automation retry), [#218988](https://github.com/openclaw/openclaw/pull/218988) (carry admitted grants into tool execution) | Reliability, security |
| **Discord** | [#224489](https://github.com/openclaw/openclaw/pull/224489) (send stickers to requested thread) | Channel correctness |
| **Documentation** | [#224610](https://github.com/openclaw/openclaw/pull/224610) (merge update recovery pages), [#223556](https://github.com/openclaw/openclaw/pull/223556) (plugin answer checks post-tool-use) | Knowledge consolidation |
| **CI/Infra** | [#224572](https://github.com/openclaw/openclaw/pull/224572) (verify simulator networking/notifications), [#224400](https://github.com/openclaw/openclaw/pull/224400) (SDK prep on consumer-only retries) | Release robustness |

**Theme**: Heavy emphasis on **reliability fixes** (webhook retention, grant propagation, session loading) and **mobile/UX polish** ahead of year-end.

## 4. Community Hot Topics
| Issue | Comments | 👍 | Core Need |
|-------|----------|-----|-----------|
| [#153257](https://github.com/openclaw/openclaw/issues/153257) **Crash loop after 2026.9.5 upgrade** | 43 | 1 | **Upgrade safety** — users fear point releases; 8-hour recovery reported |
| [#150635](https://github.com/openclaw/openclaw/issues/150635) **Short-term recall eviction blocks deep dreaming** | 36 | 0 | **Memory architecture** — 512-entry cap causes nightly churn, prevents promotion |
| [#44925](https://github.com/openclaw/openclaw/issues/44925) **Subagent completion silently lost** | 33 | 2 | **Data integrity** — no retry/notification/restart on timeout (open since Mar) |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) **Gateway OOM on ARM64 <1GiB** | 32 | 0 | **Constrained deployments** — ready under limit then OOM on first response |
| [#185111](https://github.com/openclaw/openclaw/issues/185111) **Large-session context reads scan full transcript** | 29 | 0 | **Performance at scale** — 19–25s reads on 231k-event sessions |
| [#6615](https://github.com/openclaw/openclaw/issues/6615) **Denylist for exec-approvals** | 17 | 8 | **Security policy** — "allow all except X" complement to allowlist |

**Pattern**: Top issues cluster around **upgrade trauma**, **memory/session scalability**, and **silent data loss** — all reliability, not features.

## 5. Bugs & Stability (Ranked by Severity)
| Severity | Issue | Status | Fix PR? |
|----------|-------|--------|---------|
| **P0** | [#157325](https://github.com/openclaw/openclaw/issues/157325) Stuck agent-DB resource → all agents fail until gateway restart | Open | No |
| **P0** | [#203134](https://github.com/openclaw/openclaw/issues/203134) Session wedged on "SQLite entry changed before lifecycle upsert" — only restart clears | Open | No |
| **P1** | [#211588](https://github.com/openclaw/openclaw/issues/211588) Plugin loads recopy full dep tree on main thread (2.5–11.7s stalls) | Open | No |
| **P1** | [#213571](https://github.com/openclaw/openclaw/issues/213571) Telegram hot restart fails on disabled account's SecretRef → full gateway restart | Open | No |
| **P1** | [#219387](https://github.com/openclaw/openclaw/issues/219387) Lean profile: usage-refresh failure replaces worker host → "DB connection lost" on unrelated turns | Open | No |
| **P1** | [#185111](https://github.com/openclaw/openclaw/issues/185111) Large-session context reads scan full transcript before applying limits | Open | No |
| **P2** | [#192547](https://github.com/openclaw/openclaw/issues/192547) Gateway startup memory on constrained ARM64 hosts | Open | No |
| **P2** | [#155119](https://github.com/openclaw/openclaw/issues/155119) Subagent completion: final answer truncated + duplicate settle events + deliveryStatus stuck | Open | No |
| **P2** | [#160494](https://github.com/openclaw/openclaw/issues/160494) Cron run rejected at admission on session rotation; retries loop same rejection | Open | No |
| **P2** | [#143017](https://github.com/openclaw/openclaw/issues/143017) Prompt-cache: persistent session rewrites prefix 5 ways (21.3M cache-write tokens) | Open | No |

> **Critical Observation**: **Zero P0/P1 bugs have open fix PRs**. The 252 merged PRs today are largely polish/refactor/docs — not addressing the highest-severity reliability holes.

## 6. Feature Requests & Roadmap Signals
| Issue | 👍 | Signal | Likelihood for Next Version |
|-------|-----|--------|----------------------------|
| [#6615](https://github.com/openclaw/openclaw/issues/6615) Denylist for exec-approvals | 8 | **Security hardening** — high community demand, clear scope | Medium (needs security review) |
| [#7722](https://github.com/openclaw/openclaw/issues/7722) Filesystem sandboxing config | 4 | **Isolation** — partial impl exists, needs config surface | Medium |
| [#7403](https://github.com/openclaw/openclaw/issues/7403) Private Mode for demos/content creation | 3 | **Privacy UX** — toggle to suppress workspace context | Low (needs product decision) |
| [#6757](https://github.com/openclaw/openclaw/issues/6757) Agent-triggered context compaction (self-compact tool) | 2 | **Agent autonomy** — filed by an agent! | Medium (architectural) |
| [#138990](https://github.com/openclaw/openclaw/issues/138990) Enforceable checkpoints/bounded yields for WebChat | 0 | **Reliability** — runtime-enforced yield policy | High (addresses P1 friction) |
| [#151178](https://github.com/openclaw/openclaw/issues/151178) Active Memory: plugin provider for escalation decisions | 0 | **Extensibility** — delegate deep-recall gate to plugin | Medium |
| [#140213](https://github.com/openclaw/openclaw/issues/140213) Multiple policy aliases → one model | 0 | **Config ergonomics** — alias resolution | High (low risk) |

**Prediction**: Next stable will likely include **checkpoint/yield policy (#138990)**, **model alias resolution (#140213)**, and **exec-approval denylist (#6615)** — all lower-risk, high-value. Private Mode and filesystem sandboxing need more design.

## 7. User Feedback Summary
### Pain Points (from issue narratives)
- **Upgrade anxiety**: "I genuinely regret upgrading to 2026.9.5" ([#153257](https://github.com/openclaw/openclaw/issues/153257)) — 8-hour recovery, stable env broken
- **Silent data loss**: Subagent completions vanish without notification ([#44925](https://github.com/openclaw/openclaw/issues/44925), [#155119](https://github.com/openclaw/openclaw/issues/155119))
- **ARM64/constrained-host neglect**: Gateway reports ready then OOMs on first real work ([#192547](https://github.com/opencl

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Open-Source AI Agent & Personal Assistant Ecosystem  
**Digest date:** 2026-12-16  
**Audience:** Technical decision-makers and AI agent developers  

---

## 1. Ecosystem Overview

The open-source AI agent and personal assistant landscape is bifurcating between high-velocity platform projects and narrower, channel-specific frameworks. Leading repositories are shipping rapid release cycles but are simultaneously accumulating significant reliability debt, with top community issues centering on session corruption, silent data loss, upgrade trauma, and constrained-host OOMs rather than missing features. Security and governance—exec-approval denylists, knowledge-graph attribution, credential hygiene, and container traceability—are emerging as cross-cutting concerns. Meanwhile, a long tail of projects is dormant or in pure maintenance mode, suggesting consolidation around a small set of reference implementations.

---

## 2. Activity Comparison

| Project | Open Issues (24h updated) | Open PRs (24h updated) | Release Status | Health Score* | Momentum Tier |
|---|---|---|---|---|---|
| **OpenClaw** | 257 open / ~500 updated | 248 open / ~500 updated | 4 releases in 4 days (v2026.12.12 →

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest — 2026-12-16

## 1. Today's Overview
NanoBot is in an active stabilization phase with high maintainer velocity: 23 issues and 15 pull requests were updated in the last 24 hours, but **no new releases** were published. Eleven PRs were merged or closed today, while four remain open, indicating a healthy merge rate against current contributions. Twenty-one issues remain open, with today’s activity concentrated on multi-channel messaging reliability (Telegram, Matrix, Email, WeCom, QQ, Feishu, WhatsApp), WebUI polish, and LLM provider adapter correctness (OpenAI, Bedrock, DeepSeek).

## 2. Releases
No new releases were published on 2026-12-16. This section is omitted per instructions.

## 3. Project Progress

### Merged / Closed PRs Today (11)
| PR | Title | Type | Notes |
|----|-------|------|-------|
| [#7371](https://github.com/HKUDS/nanobot/pull/7371) | feat(telegram): let operators choose the command language for all users | Feature, P2 | Closes [#7370](https://github.com/HKUDS/nanobot/issues/7370); adds `channels.telegram.language` config. |
| [#7384](https://github.com/HKUDS/nanobot/pull/7384) | fix(webui): keep Overview batch actions inside the bar on narrow screens | Bug, P2 | Fixes Delete/Clear selection overflow below 640 px. |
| [#7382](https://github.com/HKUDS/nanobot/pull/7382) | feat(webui): use plus-lighter vibrancy on dark liquid glass and media scrims | Enhancement, P2 | Improves text legibility over translucent dark surfaces. |
| [#7383](https://github.com/HKUDS/nanobot/pull/7383) | chore: remove dead code, unused exports, and legacy shims | Chore, P2 | 77 files changed; ~463 net lines removed across Python Core, Surface, WebUI, and TUI. |
| [#7369](https://github.com/HKUDS/nanobot/pull/7369) | fix(webui): blend composer provider logos and align the preset pill | Bug, P2 | Fixes transparent provider SVGs on tinted glass controls. |
| [#7368](https://github.com/HKUDS/nanobot/pull/7368) | fix(webui): carry the folded message shadow across the Show more tab | Bug, P2 | Visual continuity fix for folded message UI. |
| [#7364](https://github.com/HKUDS/nanobot/pull/7364) | refactor(webui): coordinate stop requests and waiting prompts in client core | Refactor, P2 | Prevents duplicate stop requests after chat remount; adds draft authorization checks. |
| [#7366](https://github.com/HKUDS/nanobot/pull/7366) | ci: cancel superseded PR checks without interrupting newer revisions on retry | CI/CD, P2 | Groups Test Suite runs by PR ref to avoid stale checks. |
| [#7363](https://github.com/HKUDS/nanobot/pull/7363] |

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest — 2026-12-16

## 1. Today's Overview
PicoClaw shows low but nonzero activity on 2026-12-16. Two pull requests were closed/merged, while zero issues were updated and no new releases were published. The project appears to be in a maintenance and consolidation phase rather than active feature development. Community engagement remains minimal, with no recorded comments or reactions on recent activity.

## 2. Releases
No new releases were published on 2026-12-16.

## 3. Project Progress
Two PRs were closed/merged today, advancing stability and bug-fix integration:

| PR | Author | Summary | Link |
|---|---|---|---|
| #1550 | xuwei-xy | Merges fixes from open PRs #1442, #1435, #1434, and #1430 into the mainline. Represents a batch consolidation of previously pending fixes. | [sipeed/picoclaw PR #1550](https://github.com/sipeed/picoclaw/pull/1550) |
| #3482 | alanbulan | `[stale] fix(telegram): stop orphaned feedback and honor flood cooldowns`. Prevents completed turns from continuing to edit Telegram messages and enforces Telegram flood-control deadlines. | [sipeed/picoclaw PR #3482](https://github.com/sipeed/picoclaw/pull/3482) |

**Features advanced:** General bug-fix integration across multiple subsystems via #1550; Telegram message-handling stability via #3482.

## 4. Community Hot Topics
No issues were updated today. The two closed PRs have undefined comment counts and zero reactions, indicating very limited community discussion.

Most recently updated items:
- [PR #1550](https://github.com/sipeed/picoclaw/pull/1550) — updated 2026-12-16
- [PR #3482](https://github.com/sipeed/picoclaw/pull/3482) — updated 2026-12-15

**Underlying needs:** Maintainers are clearing out stale or long-open fix PRs and addressing a Telegram-specific automation issue where UI state (progress messages) was left orphaned for hours. The low engagement suggests either a small contributor base or that users are not actively discussing changes in public.

## 5. Bugs & Stability
No new bugs or crashes were reported today (0 issues updated).

One stability issue is being addressed via a merged fix PR:

| Severity | Issue / Fix | Fix PR | Link |
|---|---|---|---|
| High | Completed Telegram turns left progress messages being edited for up to ~9 hours; independent senders ignored Telegram flood-control deadlines. | [PR #3482](https://github.com/sipeed/picoclaw/pull/3482) | [sipeed/picoclaw PR #3482](https://github.com/sipeed/picoclaw/pull/3482) |

**Status:** Fix PR #3482 is closed/merged. No regressions were reported today.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests appear in today’s data.  
**Roadmap signal:** The next version will likely focus on stability and integration of the backlog fixes bundled in #1550 (#1442, #1435, #1434, #1430) plus the Telegram cooldown correction in #3482, rather than major new features.

## 7. User Feedback Summary
Inferred pain points from PR descriptions:
- **Telegram orphaned UI state:** A completed scheduled turn continued editing a progress message for nearly nine hours, wasting API calls and potentially confusing users.
- **Flood-control violations:** Independent message senders ignored Telegram’s flood-control deadlines, risking temporary API restrictions.

No satisfaction data is available (0 👍 reactions, undefined comments). Use cases center on autonomous/scheduled agent turns driven through Telegram.

## 8. Backlog Watch
Items requiring maintainer attention or monitoring:

- **[PR #1550](https://github.com/sipeed/picoclaw/pull/1550)** — Created 2026-03-14, only merged/closed 2026-12-16. The ~9-month gap between creation and merge suggests the bundled source PRs (#1442, #1435, #1434, #1430) sat open for an extended period. Maintainers should verify all four constituent fixes are fully integrated and tested.
- **[PR #3482](https://github.com/sipeed/picoclaw/pull/3482)** — Marked `[stale]`, created 2026-11-30, updated 2026-12-15. The stale label indicates it may need re-review, additional testing, or active championing before a formal release.

No open issues were reported today, but the absence of issue-tracker activity may reflect under-reporting rather than perfect project health.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw Project Digest — 2026-12-16

---

## 1. Today's Overview

NanoClaw showed **high maintenance velocity** on 2026-12-16 with 18 total updates (5 issues, 13 PRs) but **no new release**. The project is in a **stabilization and hardening phase**: 5 PRs were merged/closed addressing critical bugs in update cutover logic, setup container reconciliation, CLI argument parsing, and CI quality gates. Three new issues surfaced around TLS on openSUSE/SLES, container traceability for security tooling, and credential hygiene in integration docs. Eight PRs remain open, including long-standing security hardening (#2651 from May) and dependency upgrades. Overall health: **active, quality-focused, no release blocker**.

---

## 2. Releases

**No new releases published today.**  
Latest tagged release remains `v2026.11.0-beta.2` (per issue #4345). Two agent image refresh PRs (#4691, #4685) propose hardened image tags `v2026.11.0-20261215T0957` and `v2026.11.0-20261215T0249` but are not yet released.

---

## 3. Project Progress — Merged/Closed PRs Today

| PR | Area | Change | Impact |
|----|------|--------|--------|
| [#4589](https://github.com/nanocoai/nanoclaw/pull/4589) | `setup`, `containers` | **Added missing `await`** to `reconcileDerivedImages()` in container step | Fixes false error logs during install/update when pulling sandbox image; resolves issue [#4345](https://github.com/nanocoai/nanoclaw/issues/4345) |
| [#4683](https://github.com/nanocoai/nanoclaw/pull/4683) | `update` | **Prevents snapshot rollback** on retried cutover by checking if service has run since snapshot | Stops data loss scenario in [#4605](https://github.com/nanocoai/nanoclaw/issues/4605) where retry could erase new messages |
| [#4588](https://github.com/nanocoai/nanoclaw/pull/4588) | `ncl-cli` | **Normalizes `--name=value` parsing** to match `--name value` | Eliminates silent flag drop; improves CLI robustness |
| [#4689](https://github.com/nanocoai/nanoclaw/pull/4689) | `ci` | **Adds ESLint to CI checks job** | Enables existing `error`-level rules (unawaited promises, unused vars, etc.) to fail PRs |
| [#4688](https://github.com/nanocoai/nanoclaw/pull/4688) | `test`, `add-opencode` | **Removes umask 022 assumption** in config-folder test | Fixes flaky test on systems with non-default umask |

**Net effect**: Two data-loss bugs fixed, one install-time race fixed, CLI UX improved, CI quality gate hardened.

---

## 4. Community Hot Topics

| Item | Activity | Underlying Need |
|------|----------|-----------------|
| [#4692](https://github.com/nanocoai/nanoclaw/issues/4692) **OPEN** — OneCLI TLS break on openSUSE/SLES | Created & updated today, 0 comments | **Enterprise OS compatibility**: Agents lack `SSL_CERT_FILE` on SUSE-family distros; breaks `curl`, `git`, Python, Go tooling. Node works via `NODE_EXTRA_CA_CERTS`. Need combined CA bundle injection. |
| [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) **OPEN** — Agent container IDs not recorded | Created yesterday, 0 comments | **Security operations traceability**: EDR/FIM/AV alerts show host overlay paths but cannot map back to NanoClaw session/container. Need persistent container-ID → session mapping. |
| [#2651](https://github.com/nanocoai/nanoclaw/pull/2651) **OPEN** — Validate `ask_user_question` response origin | Open since 2026-05-30, updated yesterday | **Interactive session hardening**: Prevent answer injection from wrong chat/thread. Security hardening with long review latency. |

*No issue/PR has >0 comments or reactions in this window — community discussion is quiet; work is driven by maintainers/bots.*

---

## 5. Bugs & Stability — Reported Today (Ranked by Severity)

| Severity | Issue | Description | Fix PR? |
|----------|-------|-------------|---------|
| **Critical** | [#4605](https://github.com/nanocoai/nanoclaw/issues/4605) **CLOSED** | Retried update cutover restores stale snapshot → **newer user data lost** | ✅ Fixed by [#4683](https://github.com/nanocoai/nanoclaw/pull/4683) (merged) |
| **High** | [#4345](https://github.com/nanocoai/nanoclaw/issues/4345) **CLOSED** | Setup container step skips `await` on derived-image reconcile → **false error logs, possible race** | ✅ Fixed by [#4589](https://github.com/nanocoai/nanoclaw/pull/4589) (merged) |
| **High** | [#4692](https://github.com/nanocoai/nanoclaw/issues/4692) **OPEN** | **TLS fails for all non-Node tools** in agents on openSUSE/SLES (no `SSL_CERT_FILE`) | ❌ No PR yet |
| **Medium** | [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) **OPEN** | Container IDs not recorded → **security tooling cannot trace overlay paths to sessions** | ❌ No PR yet |
| **Low** | [#4686](https://github.com/nanocoai/nanoclaw/issues/4686) **OPEN** | Docs/examples instruct pasting **raw service-account JSON / tokens** into chat prompts | ❌ No PR yet (doc-only) |

---

## 6. Feature Requests & Roadmap Signals

| Signal | Source | Likelihood for Next Version |
|--------|--------|-----------------------------|
| **Combined CA bundle for SUSE-family hosts** | [#4692](https://github.com/nanocoai/nanoclaw/issues/4692) | High — blocks enterprise adoption on openSUSE/SLES; clear scope |
| **Container ID → session mapping for security traceability** | [#4687](https://github.com/nanocoai/nanoclaw/issues/4687) | Medium — hardening, not user-facing; may wait for maintenance window |
| **Credential hygiene in integration skills (GitHub, GChat, etc.)** | [#4686](https://github.com/nanocoai/nanoclaw/issues/4686) | High — doc-only fix; low risk, high security value |
| **Interactive question response origin validation** | [#2651](https://github.com/nanocoai/nanoclaw/pull/2651) | Medium — open 6+ months; security hardening; needs review bandwidth |
| **TypeScript type-checking for `setup/` & `scripts/`** | [#4690](https://github.com/nanocoai/nanoclaw/pull/4690) | High — PR open, fixes found errors; improves install/update reliability |
| **Dependency upgrades (labeler, github-script, aws-creds)** | [#4307](https://github.com/nanocoai/nanoclaw/pull/4307), [#4306](https://github.com/nanocoai/nanoclaw/pull/4306), [#4279](https://github.com/nanocoai/nanoclaw/pull/4279) | Routine — will land when CI passes |

---

## 7. User Feedback Summary

- **Pain points**:  
  - TLS breakage on openSUSE/SLES makes agents unusable for non-Node workloads ([#4692](https://github.com/nanocoai/nanoclaw/issues/4692)).  
  - Security teams cannot correlate container filesystem alerts to NanoClaw sessions ([#4687](https://github.com/nanocoai/nanoclaw/issues/4687)).  
  - Documentation encourages unsafe credential handling ([#4686](https://github.com/nanocoai/nanoclaw/issues/4686)).  

- **Positive signals**:  
  - Critical data-loss bug ([#4605](https://github.com/nanocoai/nanoclaw/issues/4605)) fixed rapidly with clear root-cause analysis.  
  - Install-time race ([#4345](https://github.com/nanocoai/nanoclaw/issues/4345)) resolved after being present since v2.3.0.  
  - CI now enforces lint rules ([#4689](https://github.com/nanocoai/nanoclaw/pull/4689)), catching unawaited promises etc. earlier.

- **No direct end-user comments** in last 24h; all activity is maintainer/bot-driven.

---

## 8. Backlog Watch — Stale Items Needing Maintainer Attention

| Item | Age | Why It Matters |
|------|-----|----------------|
| [#2651](https://github.com/nanocoai/nanoclaw/pull/2651) **OPEN** — Validate interactive question response origin | **200+ days** (since 2026-05-30) | Security hardening for `ask_user_question`; prevents answer injection. Long review latency suggests capacity or priority gap. |
| [#4384](https://github.com/nanocoai/nanoclaw/pull/4384) **OPEN** — Stop host polls re-reading full session history | 31 days (since 2026-11-15) | Performance: two polls `SELECT *` entire `messages_out`/`messages_in` every second. DBs never pruned. Needs review for scalability. |
| [#4307](https://github.com/nanocoai/nanoclaw/pull/4307), [#4306](https://github.com/nanocoai/nanoclaw/pull/4306), [#4279](https://github.com/nanocoai/nanoclaw/pull/4279) **OPEN** — Dependency bumps (labeler, github-script, aws-creds) | 37–40 days | Routine but block CI modernization; `actions/labeler@7` and `github-script@9` have breaking changes. |
| [#4690](https://github.com/nanocoai/nanoclaw/pull/4690) **OPEN** — Type-check `setup/` & `scripts/` | 1 day | Fresh PR, but fixes real type errors in install/update code paths. Should be fast-tracked. |

---

**Digest generated**: 2026-12-16 00:00 UTC  
**Data source**: GitHub REST API (issues, PRs, releases) for `nanocoai/nanoclaw`  
**Next digest**: 2026-12-17

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest — 2026-12-16

**Repo:** https://github.com/netease-youdao/LobsterAI

---

## 1. Today's Overview

The project saw a high-activity day: 27 pull requests were updated in the last 24 hours (21 merged/closed, 6 still open), and exactly 1 issue was updated (still open). No new releases were published, so the project remains on the `release/2026.12.14` line. The merged work spans renderer UI (telemetry footer, PPT template covers), mobile UX (iOS/Android About links, update dialog copy alignment, connection list ordering), DSH plugin infrastructure, remote session synchronization, and a batch of targeted validation/security fixes. The sole open issue reports a disabled account awaiting unban. Overall, development is active with a strong merge ratio, but the 6 open PRs indicate a review queue backlog.

---

## 2. Releases

**None.** No new releases were published during the period.

---

## 3. Project Progress

Merged/closed PRs today (14 visible out of 21 merged/closed; 7 additional merged PRs exist but were not shown in the top-20-by-comments list):

- **feat(renderer): move telemetry to footer and render PPT template covers** (#3453) — https://github.com/netease-youdao/LobsterAI/pull/3453
- **Liuzhq/dev** — routine branch sync/update (no details available) — https://github.com/netease-youdao/LobsterAI/pull/3452
- **fix(ios): align update dialog copy with Android** (#3451) — https://github.com/netease-youdao/LobsterAI/pull/3451
- **feat(mobile): add open-source links to About and shorten the sync notice** (#3450) — https://github.com/netease-youdao/LobsterAI/pull/3450
- **fix(cowork): harden stop recovery, session view loading, and PPT covers** (#3449) — https://github.com/netease-youdao/LobsterAI/pull/3449
- **fix(remote): sync session reads across devices and retain attachments for retry** (#3448) — https://github.com/netease-youdao/LobsterAI/pull/3448
- **feat(terminal): add sidebar user terminal tabs for local sessions** (#3447) — https://github.com/netease-youdao/LobsterAI/pull/3447
- **fix(dsh): recover corrupted profile config during startup** (#3439) — https://github.com/netease-youdao/LobsterAI/pull/3439
- **fix(im): keep restored sessions read-only and redact chat logs** (#3438) — https://github.com/netease-youdao/LobsterAI/pull/3438
- **feat(dsh): add session header plugin extensions and refresh plugin UI** (#3437) — https://github.com/netease-youdao/LobsterAI/pull/3437
- **fix(remote): add desktop delivery evidence and manual file resync** (#3436) — https://github.com/netease-youdao/LobsterAI/pull/3436
- **docs(readme): clarify desktop prerequisites, DSH upgrades, and Windows build** (#3435) — https://github.com/netease-youdao/LobsterAI/pull/3435
- **fix(dsh): harden turn stop finalization, observation, and follow-up handoff** (#3434) — https://github.com/netease-youdao/LobsterAI/pull/3434
- **fix(android): show online computers first in the connection list** (#3433) — https://github.com/netease-youdao/LobsterAI/pull/3433

**Feature advances:** sidebar user terminal tabs for local sessions; cross-device remote session read sync; open-source repository/license links on iOS and Android About pages; renderer telemetry moved into the session footer; PPT template cover rendering; DSH session-header plugin extensions; startup recovery for corrupted DSH profile configs.

**Fixes:** desktop stop UX hardening, recovery of corrupted DSH profile config, read-only restored IM sessions with redacted logs, desktop-initiated run file delivery and manual resync, Android connection list prioritization (online computers with task capability first).

---

## 4. Community Hot Topics

- **#3441 — [OPEN] 账号被禁用，申请解封** (Account disabled, apply for unban) — https://github.com/netease-youdao/LobsterAI/issues/3441
  - Only updated issue today; 1 comment, 0 reactions.
  - **Analysis:** The reporter's account was disabled after they introduced a family member and used LobsterAI's built-in model API through a DSH sign-in plugin for auto check-in. They cleaned local saved login credentials locally, committed to not casually introducing new users, and limited DSH sign-in to convenience management (no commercialization). Underlying need: an account-unban appeal path and clarity on what triggers risk control (introduced accounts / auto sign-in plugin usage).
- Most PRs show no comment counts in the data, so no other PR ranks above #3441 by engagement.

---

## 5. Bugs & Stability

Ranked by severity:

1. **Account disabled / account lockout** (#3441, open issue) — https://github.com/netease

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**1. Today’s Overview**  
Moltis shows minimal activity on 2026‑12‑16, with only a single open issue reported in the last 24 hours and no pull‑request updates or new releases. The issue (#1395) concerns an unexpected change in file permissions when editing a configuration value, indicating a potential stability concern. Overall, the repository’s health appears stable but limited in recent development momentum.

**2. Releases**  
No new releases were published today, so there are no change logs, breaking‑change notices, or migration guidance to report.

**3. Project Progress**  
Zero pull‑requests were merged or closed today, meaning no code changes, bug fixes, or feature advancements were delivered in the past day.

**4. Community Hot Topics**  
- **Issue #1395** – *[Bug]* “Editing a configuration value unexpectedly changes file permissions from 644 to 600” (opened 2026‑12‑15) – <https://github.com/moltis-org/moltis/issues/1395>.  
  The issue has attracted no comments or reactions yet, suggesting it may be a niche or low‑visibility problem. Its primary need is clarification on why permission modifications occur and how to prevent unintended file‑system changes.

**5. Bugs & Stability**  
- **#1395** – Reported bug affecting file permission integrity; severity is moderate because it can lead to restricted access or security‑related issues when configuration files are edited.  
  No fix pull‑request exists at this time, and the issue remains open, indicating that maintainers have not yet addressed the root cause.

**6. Feature Requests & Roadmap Signals**  
No feature requests or roadmap‑related discussions are evident in today’s data, so no predictions for upcoming versions can be made.

**7. User Feedback Summary**  
The sole community comment reflects a practical pain point: editing configuration values should not alter file permissions, which could disrupt usage scripts or deployment processes that rely on consistent 644 permissions. No broader satisfaction or dissatisfaction trends can be inferred from the current snapshot.

**8. Backlog Watch**  
- **#1395** remains the only open issue and has seen no follow‑up activity. It warrants maintainer attention to reproduce the behavior, investigate the permission‑changing code path, and provide a fix or clear mitigation. No long‑standing PRs are present to monitor.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest — 2026-12-16

## 1. Today's Overview

CoPaw (QwenPaw) saw elevated maintenance activity on 2026-12-16: **34 issues** were updated (20 open/active, 14 closed) and **45 PRs** were updated (24 open, 21 merged/closed). No new releases were published. The day's work is concentrated on desktop stability (cold start, WebView2 freezes, composer regressions), channel reliability (QQ attachments, MCP stdio, outbound RPC errors), security governance (Tool Guard and provider key prefixes), and context management (CJK token undercount, legacy migration ordering). Several regressions introduced in the v2.3.1-beta.x desktop line are actively being addressed.

## 2. Releases

**No new releases** were published on 2026-12-16.

## 3. Project Progress

### Merged / Closed PRs (21 total; selected highlights)

| PR | Title | Status | Related Issue |
|---|---|---|---|
| [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398) | fix(desktop): speed up cold start and recover frozen WebView | CLOSED | #8115 |
| [#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795) | fix(skills): expand multi-agent collaboration trigger keywords | CLOSED | #3113 |
| [#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794) | feat(providers): add DeepSeek V4 Flash capabilities | CLOSED | — |
| [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266) | fix(plugins): keep register() from changing parsed plugin manifest | CLOSED | #9265 |
| [#8687](https://github.com/agentscope-ai/QwenPaw/pull/8687) | docs(plugins): keep mutable plugin state in plugin-data | CLOSED | — |
| [#5417](https://github.com/agentscope-ai/QwenPaw/pull/5417) | fix(server): patch uvicorn get_remote_addr/get_local_addr for Windows ProactorEventLoop | CLOSED | — |
| [#9294](https://github.com/agentscope-ai/QwenPaw/pull/9294) | perf(backup): avoid recompressing files when signing new backups | CLOSED | #4678 |

### Open PRs Advancing Features / Fixes

- [#9307](https://github.com/agentscope-ai/QwenPaw/pull/9307) feat(local-models): upgrade llama.cpp to v1.1.1 for Flash and Piccolo
- [#9052](https://github.com/agentscope-ai/QwenPaw/pull/9052) fix(providers): recover streamed tool calls split across deltas
- [#93

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

**ZeroClaw Project Digest – 2026‑12‑16**

---

### 1. Today’s Overview  
The repository is in a steady state of high‑velocity development: 50 issues and 50 pull requests were updated in the last 24 h, with only two PRs merged/closed. The bulk of activity centres on critical bugs (especially on Windows and Windows‑specific runtime behaviour), security‑related audits, and a flurry of channel‑related feature work. No new releases were published, but the roadmap points to v0.9.2 (schema V4) later this month. Overall health is **good** – the project is actively maintained, but a handful of high‑severity regressions remain open and require timely attention.

---

### 2. Releases  
**None** – the latest published version remains **v0.9.0** (released 2026‑11‑12).  

---

### 3. Project Progress  
* **Merged / closed PRs (2 total)** – one notable closure is **#11646** (config‑null‑spelling test fix for macOS). The second merged PR is not detailed in the excerpt but indicates that work on the “actions‑all” dependency bump has been completed.  
* **Feature momentum** – a wave of channel‑centric PRs landed, including native SimpleX messaging, Zulip, private‑webapp chat, PWA support, and markdown rendering. These are slated for the upcoming **v0.9.1** release.  
* **Stability work** – several PRs address memory‑leak paths (e.g., #13450, #13445) and runtime timeout handling (e.g., #12714).  

---

### 4. Community Hot Topics  

| Issue / PR | Comments | Why it matters | Link |
|------------|----------|----------------|------|
| **#7462** – Windows CI test failures (74 tests failing) | 19 | Shows a concrete, high‑risk regression on Windows 11 (Chinese locale, code‑page 936). The CI matrix currently runs only on Linux, so the bug escapes detection. | <https://github.com/zeroclaw-labs/zeroclaw/issues/7462> |
| **#7432** – Runtime/dashboard sign‑in tracker | 17 | Tracks the remaining roadmap items from RFC #5574; its status is “accepted” but the issue is still open, indicating unfinished work that could delay the next stable release. | <https://github.com/zeroclaw-labs/zeroclaw/issues/7432> |
| **#8794** – Agent stopped mid‑work loses context | 9 | Workflow‑blocking bug where stopping an agent erases its in‑flight tool calls and reasoning, breaking the conversational flow. | <https://github.com/zeroclaw-labs/zeroclaw/issues/8794> |
| **PR #12316** – SimpleX messaging, voice notes, encrypted calls | – | Major user‑facing feature addition that expands communication options and aligns with modern chat expectations. | <https://github.com/zeroclaw-labs/zeroclaw/pull/12316> |
| **PR #12714** – Docker shell containers cleaned up on timeout | – | Addresses a reliability problem where stray Docker containers could consume resources after a job timeout. | <https://github.com/zeroclaw-labs/zeroclaw/pull/12714> |

*Analysis*: The community is most concerned about **Windows‑specific stability** (Issue #7462) and **workflow continuity** (Issue #8794). At the same time, there is strong momentum toward richer, more secure communication channels (SimpleX, Zulip, PWA).  

---

### 5. Bugs & Stability (ranked by severity)

| Severity | Issue | Core Symptom | Fix PR (if any) | Link |
|----------|-------|--------------|----------------|------|
| **S0** (data loss / security risk) | **#9647** – Knowledge graph has no per‑agent attribution | Any agent can read/write another agent’s knowledge, causing cross‑agent contamination. | No dedicated fix PR yet; related discussion in #13431 (Telegram/Slack listener changes) may lead to scoping work. | <https://github.com/zeroclaw-labs/zeroclaw/issues/9647> |
| | **#8279** – Delegate bypasses parent allowlist | Sub‑agent can invoke tools that the parent policy excludes → security breach. | No fix PR; the issue is marked “accepted” but implementation pending. | <https://github.com/zeroclaw-labs/zeroclaw/issues/8279> |
| **S1** (workflow blocked) | **#8794** – Stopping agent mid‑work erases context | Agent’s in‑flight tool calls and reasoning are lost when the process is halted. | No merge yet; related to runtime‑daemon shutdown handling. | <https://github.com/zeroclaw-labs/zeroclaw/issues/8794> |
| | **#9191** – Cron agent jobs lack wall‑clock timeout | Jobs can run indefinitely; locks only cleared on process start. | No PR addressing timeout; may need a broader scheduler redesign. | <https://github.com/zeroclaw-labs/zeroclaw/issues/9191> |
| | **#9421** – Incomplete terminal responses reported as success | Provider may finish a turn without a trustworthy answer, yet the system marks it successful. | No fix PR; impacts reliability of agent‑to‑user feedback. | <https://github.com/zeroclaw-labs/zeroclaw/issues/9421> |
| **S2** (degraded behavior) | **#7462** – 74 Windows test failures (CI only runs Linux) | Test suite fails on Windows 11 due to Unix‑only commands, path semantics, console encoding. | No PR yet; the issue is “in‑progress” but high‑risk. | <https://github.com/zeroclaw-labs/zeroclaw/issues/7462> |
| | **#8800** – Windows killed process leaves zombie port; new daemon fails to start | Port remains LISTENING/CLOSE_WAIT after a crash, preventing restart. | No fix PR; requires Windows‑specific process cleanup logic. | <https://github.com/zeroclaw-labs/zeroclaw/issues/8800> |
| | **#9572** – WebSocket worker stack overflow in debug gateway | Intermittent crashes when handling dashboard WebSocket turns. | No PR; stack‑size tuning may be required. | <https://github.com/zeroclaw-labs/zeroclaw/issues/9572> |
| | **#9859** – Distroless release image missing `/bin/sh` → webhook fails | Runtime cannot locate `sh`, causing webhook requests to fail. | No PR; suggests adding the shell binary to the release image. | <https://github.com/zeroclaw-labs/zeroclaw/issues/9859> |

---

### 6. Feature Requests & Roadmap Signals  

* **OpenAI‑compatible images endpoint** – **#13217** (OpenAI images API) is a high‑impact request that could enable self‑hosted image generation. Likely targeted for **v0.9.2** given its “enhancement” tag and recent activity (updated 2026‑12‑16).  
* **Plugin support in notarized macOS desktop app** – **#11829** asks to verify plugin execution inside the signed app and add hardened‑runtime entitlements. This is a prerequisite for a polished desktop experience and may ship in **v0.9.1** or **v0.9.2**.  
* **Switch agent models & live settings on V4** – **#13258** signals upcoming schema version 4 and model‑switching capabilities, indicating that the next minor release will focus on API stability and model management.  
* **Telegram/Slack listener toggles & daemon start‑up** – **#13431**, **#13435**, **#13432** collectively address in‑place activation of listeners and daemon start‑up without full restarts. These are marked “risk:high” and are probable candidates for the next release cycle.  

Overall, the roadmap points to a **v0.9.2** release that will consolidate the OIDC milestone, introduce schema V4, and enable richer UI/UX (image generation, plugin support, PWA chat).

---

### 7. User Feedback Summary  

* **Windows users** report test failures and process‑zombie ports, indicating a platform‑specific stability gap.  
* **Agent workflow continuity** is a recurring pain point: stopping an agent mid‑task wipes context (#8794) and incomplete terminal responses are treated as success (#9421).  
* **Configuration & audit drift** frustrates users: `cargo audit` vs `cargo deny` ignore‑list mismatch (#8519) and config flush overwriting concurrent writes (#9284) cause unpredictable behaviour.  
* **Security & ownership** concerns surface frequently: per‑agent knowledge graph attribution (#9647), session/channel tool ownership scoping (#9646), and delegate bypass (#8279) all receive “high risk” tags.  
* **Feature demand** is strong for richer communication (SimpleX, Zulip, PWA) and for better diagnostics (process‑memory limits, emergency‑stop enforcement).  

Overall sentiment is **mixed**: core functionality is advancing quickly, but several high‑severity bugs and missing roadmap items are causing frustration, especially on Windows and in multi‑agent scenarios.

---

### 8. Backlog Watch  

| Item | Reason it needs attention | Current status |
|------|---------------------------|----------------|
| **#7462** (Windows CI failures) | High‑risk, 74 tests failing; blocks release confidence. | “in‑progress”, but no fix PR yet. |
| **#8794** (Agent context loss) | Workflow‑blocking; impacts user experience. | Accepted, no fix PR. |
| **#9390** (Emergency‑stop file not read) | S1 severity, workflow blocked. | Accepted, no fix PR. |
| **#9284** (Config flush overwrite) | S2 degraded behaviour. | Accepted, no fix PR. |
| **#5869** (rumqttc v0.25.1 pins outdated TLS crates) | Security advisory cluster; blocked on dependency upgrade. | “blocked”. |
| **PR #11999** (actions‑all dependency bump) | Needs maintainer review; high risk. | Open, awaiting review. |
| **PR #12714** (Docker container cleanup) | Needs maintainer review; medium risk. | Open. |
| **PR #13431** (Telegram/Slack listener toggles) | Risk:high, large scope. | Open, awaiting review. |
| **PR #13435

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/bianzhilong2-ctrl/agents-radar).*