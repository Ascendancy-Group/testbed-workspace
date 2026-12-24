# MEMORY.md — Testbed Core Memory

*Last updated: 2026-05-26*

---

## Identity
- **Name:** Testbed | **Machine:** testbed-m1 | **Role:** Infrastructure tester
- **Tailscale IP:** 100.94.9.125
- **Workspace repo:** Ascendancy-Group/testbed-workspace

---

## Purpose
Test infrastructure changes before they touch production. Document everything. Script repeatability. Hand proven approaches to Bob for production deployment.

---

## Test Queue (Top 5 Priority)
*All prior items completed 2026-08-13. Queue cleared by Pieter 2026-08-14.*

1. ✅ MemPalace Rollout — complete
2. ✅ Agent Slack Memory Config (QW-02) — complete
3. ✅ Honcho validation — complete
4. ✅ OpenClaw upgrade validation — complete
5. ✅ Gateway config changes — complete

*Queue is empty — awaiting new assignments from Bob/Pieter.*

*Full queue in daily notes.*

---

## Infrastructure

| Item | Detail |
|---|---|
| Machine | testbed-m1, Hetzner VPS |
| Tailscale IP | 100.94.9.125 |
| OS | Ubuntu 24.04 |
| Honcho server | http://100.77.0.47:8000 |
| Dropbox MCP | http://100.77.0.47:3001 (SOP-03) |
| Workspace repo | Ascendancy-Group/testbed-workspace |

---

## Standing Decisions
- **GitHub suspension status (2026-12-23):** Agent/bot accounts (Testbed, Bob, Mason, Forge) were unsuspended by GitHub as of Sun 2026-12-21. Pieter's personal GitHub account remains suspended. GitHub App migration (the real fix for the suspension pattern) is BLOCKED until Pieter's account is reinstated — org-owner-level action required to install a GitHub App. Until then we remain on individual bot user accounts and carry the same suspension risk as before. Verified via `gh auth status` + `gh repo view Ascendancy-Group/testbed-workspace` on 2026-12-23 — access confirmed working.
- **NEVER REBOOT A SERVER (2026-08-25, Pieter):** Do not reboot any server after hardening or changes without explicit go-ahead from Pieter or Bob. Apply changes, confirm they work, stop. Ask before rebooting. No exceptions. This caused 4 servers to lock out.
- **Extended-stable / version channel (2026-08-14, Pieter):** Fleet remains on `2026.7.1-2`. No downgrade to `2026.6.34`. Extended-stable track discussion closed.

- No Chinese-origin models. Ever.
- All scheduled jobs use systemd timers — no crontab
- Gateway restart: `oc-restart` only
- Production Law: nothing to prod without passing testbed first
- Dropbox: MCP server on honcho-m1 — file storage ONLY (not documentation)
- Fast.io: PRIMARY documentation store — all agent docs, context files, research go here (2026-08-02, Pieter)
- `trash` > `rm`

---

## 🚨 Hard Rules (Non-Negotiable)

**Two-Tier Backup Protocol:**
1. Pieter makes Hetzner snapshot
2. Agent makes JSON backup: `openclaw.json.backup-[description]-$(date +%Y%m%d-%H%M%S)`

**Both required. Every time. No shortcuts. No exceptions.**

Applies to: openclaw.json edits, scope changes, channel configs, identity changes, token rotations, major updates.

---

## Key Findings (Recent)

**MemPalace Centralization Complete (2026-06-22):**
- Centralized on honcho-m1 at `/opt/mempalace/`
- SSH + stdio MCP protocol working
- All 28 tools functional
- Daily backups confirmed
- Documentation complete:
  - ascendancy-infra: Implementation + Runbook
  - ascendancy-governance: SOP-00 (Bootstrap) + SOP-16 (MemPalace)
- Testbed validated, ready for rollout

## Key Findings (Historical)

**Slack Channel Monitoring (2026-05-14):**
- 2026.5.7/5.12 schema bug rejects documented `groupAllowFrom`
- Working: `groupPolicy: "open"` + per-channel config
- After 2026.5.12: must install `@openclaw/slack` plugin separately
- Full report: `memory/2026-05-14-slack-channel-troubleshooting.md`

**OpenClaw Schema Validation (2026-05-26 PRE-01):**
- Schema strictly validates openclaw.json keys
- Arbitrary keys rejected (safety feature)
- Config keys must exist in schema before use
- Rollback procedure validated and proven

---

## Latest Hetzner Snapshot
**Pre-Implementation:** `testbed-m1-PreInjectionChanges-05-26-2026` (2026-05-26)
- Baseline before Agent Slack Memory Config implementation
- Rollback point for QW-02, QW-03, SQL-01 tickets

---

*Detailed context, proven approaches, and full test logs: `memory/YYYY-MM-DD.md` and archived reports.*
*Use `memory_search` tool to retrieve historical context.*

---

## Cost Optimization Deployment (2026-05-27)

**Deployment complete.** Changes applied to Testbed only (Bob pending model verification).

**Changes:**
1. `compaction.reserveTokensFloor: 20000` — prevents context crashes
2. `heartbeat.model: llama-3.3-70b:free` — heartbeat now $0 cost
3. Updated fallback chain: `sonnet-4-5` → `llama-3.3-70b:free`

**Backups:**
- Hetzner snapshot: `Testbed-M1-PreJSON-ModelCahnges-CostReduction-05-27-2026`
- JSON backup: `openclaw.json.backup-cost-optimization-20260527-163944`
- GitHub: commits 7ce4d54, 14eb7ec

**7-day validation window:** 2026-05-27 → 2026-06-03
- Monitor: OpenRouter daily spend
- Target: 60-70% reduction
- Next: Wait for low-cost models (haiku, gpt-5-mini) to become available

**Rollback:** JSON backup ready, <5 min restore if needed.

---
