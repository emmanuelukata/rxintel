# RXINTEL — CHANGELOG

Chronological record of actual approved project and documentation changes.
*(For historical product owner Q&A decisions, see [docs/audit/decisions.md](./docs/audit/decisions.md). For debate history and audit finding statuses, see [docs/audit/fix-log.md](./docs/audit/fix-log.md).)*

---

## [2026-12-04] — Skills Debate Resolution & Skill Documentation Alignment (S01–S16)

- **Change ID:** `DOC-2026-12-04-02`
- **Affected files:**
  - Updated all 8 skill files under `docs/.agents/skills/<name>/<name>.md` (`pharmacy-expiry-safety`, `inventory-integrity`, `authentication-and-tenant-security`, `inventory-import`, `expiry-notifications`, `barcode-processing`, `offline-data-security`, `ai-inventory-intelligence`)
  - Updated `AGENT.md` (§1 context list + §7 skill trigger table with explicit required dependencies; 58 lines total)
  - Updated `docs/audit/fix-log.md` (appended Skills Debate Resolution Register `S01–S16`)
  - Updated `CHANGELOG.md` (this entry)
- **Summary:**
  - Verified and resolved `S01–S16` from `docs/audit/skills-debate.md` against `docs/PRD_v0.3.md`, `AGENT.md`, and `SECURITY_ARCHITECTURE_REVIEW.md`.
  - Updated all 8 skills with verbatim `docs/PRD_v0.3.md` quotations (including positive `F23` AI justification), explicit dependent-skill loading, `inventory-integrity` ownership of concurrency/idempotency, callback verification (`expiry-notifications`), receipt vs stock-out cost distinction and repeated-scan handling (`barcode-processing`), interrupted import recovery (`inventory-import`), `SEC-01–SEC-05` enforcement (`authentication-and-tenant-security`, `offline-data-security`), plain-language user recovery messages, and uniform <100-line structure.
  - Preserved `docs/audit/skills-debate.md` unchanged as an audit record.
- **Reason:** Eliminate stale `PRD v0.2` references, remove cross-skill duplication, clarify skill ownership/dependencies, and align failure-handling criteria prior to implementation.
- **Approval reference:** Human Product Owner authorization (`RXINTEL — Skills Debate Resolution and Documentation Update`, 4 December 2026).
- **Validation status:** Documentation updated (`NOT READY TO BUILD` retained). Native skill discovery migration (`docs/.agents/skills/<name>/<name>.md` → `.agents/skills/<name>/SKILL.md`) remains pending owner approval (`S16`). Pharmacist validation (`D06-A`, `D08`, `L2-04`), security/provider/hardware validation (`SEC-03`, `SEC-05`, `D03`, `D10`), and NDPA review (`R5-S2`) remain pending.

---

## [2026-12-04] — Approved Security Architecture Consolidation (SEC-01–SEC-05)

- **Change ID:** `DOC-2026-12-04-01`
- **Affected files:**
  - Updated `docs/PRD_v0.3.md` (incorporated SEC-01–SEC-05 into Revision History, F01/F02/F06/F15/F17, Layer 4 §1 Quality Requirements, added Layer 4 §4 with 20 measurable security acceptance criteria, and updated readiness assessment)
  - Updated `AGENT.md` (incorporated SEC-01–SEC-05 enforcement rules in §3 and §6 while remaining at 42 lines, under the 150-line target)
  - Updated `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (recorded owner approval of SEC-01–SEC-05, separated owner-approved architecture from research-verified capabilities, proposed controls, and untested items; preserved §4–§11 alternatives)
  - Updated `docs/audit/decisions.md` (appended SEC-01 through SEC-05)
  - Updated `docs/audit/fix-log.md` (appended Security Architecture Consolidation Register for SEC-01–SEC-05)
  - Updated `CHANGELOG.md` (this entry)
- **Summary:**
  - Consolidated owner-approved security architecture decisions **SEC-01** (Hybrid Device-Bound Server Session), **SEC-02** (Server-Side Tenant-Scoped DAL + PostgREST RLS Lockdown), **SEC-03** (Option A: Owner-only read-only offline access on personal devices with residual risk acknowledged), **SEC-04** (`REVOKE UPDATE, DELETE` immutability on `audit_logs` and `stock_movements` for normal app role + compensating corrections + 5-year retention), and **SEC-05** (5-attempt / 15-min lockout + Owner alert, 15-min idle / 8h absolute shared-device timeouts, manual lock, immediate switch/revocation).
  - Documented all 20 measurable security acceptance criteria in `docs/PRD_v0.3.md` §Layer 4 §4.
- **Reason:** Align PRD, agent policy, security review, decision register, and fix-log with the human product owner's security architecture approvals prior to technical validation and schema design.
- **Approval reference:** Human Product Owner explicit approval of SEC-01 through SEC-05 (`RXINTEL — Approved Security Architecture Consolidation`, 4 December 2026).
- **Validation status:** Documentation consolidated (`NOT READY TO BUILD` retained). Zero code, schema, or security tests implemented. Remaining gates: technical validation of SEC-03 (offline cache TTL/encryption/key management) and SEC-05 (rate-limiting/anti-DoS, recovery, notification delivery), implementation-level security testing of all 20 criteria, qualified pharmacist validation (D06-A, D08, L2-04), provider/dependency verification (D10, `AGENT.md` §6), backup/restore drill (L4-04), and Nigerian NDPA/pharmacy regulatory review (R5-S2).

---

## [2026-11-30] — Post-Audit Documentation Consolidation & Correction (PRD v0.3)

- **Change ID:** `DOC-2026-11-30-01`
- **Affected files:**
  - Created `docs/PRD_v0.3.md` (new authoritative PRD; `docs/PRD_v0.2.md` restored and preserved as historical documentation)
  - Updated `AGENT.md` (condensed to 55 lines; aligned with ownership rules and D01–D10)
  - Updated `docs/audit/decisions.md` (appended post-audit decisions D01–D10)
  - Updated `docs/audit/fix-log.md` (appended Audit Findings Resolution Register F01–F21)
  - Created `CHANGELOG.md` (this file)
- **Summary:**
  - Resolved all 21 audit findings (F01–F21 / C01–C21) from the 30 November 2026 documentation audit.
  - Incorporated owner-approved post-audit decisions D01–D10 into `docs/PRD_v0.3.md` and `AGENT.md`: Premium AI (`F23`, built after core inventory), Human Product Owner governance (`D02`), Premium Barcode Scanning (`F22`, including stock-out support), Direct FEFO Stock-Out (`F06` / `D04-A`), Supabase Auth + 6-digit shared-device PIN session switching (`D04-B`), 4-role RBAC permission matrix (`D05`), Expiry Date Interpretation (`D06-A`), Centralized Real-Time Inventory Sync (`D06-B`), Owner-only Read-Only Offline Policy (`D07`), Flexible Stock Units & Conversions (`D08`), Free vs Premium Entitlement Matrix (`D09`), and Service Providers & Cost Controls (`D10`).
  - Preserved phased backup/recovery strategy (`L4-04`) with 6h/4h targets explicitly marked as pending provider feasibility, cost verification, restore testing, and pharmacy acceptance.
  - Separated product/pharmacist/commercial open gates (`docs/PRD_v0.3.md` §Layer 5) from technical verification gates (`AGENT.md` §6), and marked `DESIGN_SYSTEM.md` and `TASKS.md` as future files.
- **Reason:** Resolve critical contradictions (AI scope, stale file references, missing `CHANGELOG.md`, incomplete RBAC/tier/stock-out specifications) and establish a consistent, traceable documentation baseline prior to design and implementation.
- **Approval reference:** Product Owner authorization (`RXINTEL — Post-Audit Documentation Consolidation and Correction`, 30 November 2026; decisions D01–D10).
- **Validation status:** Documentation consolidated (`NOT READY TO BUILD` retained). No application code, database schema, dependencies, or tests implemented. Pharmacist validation (D06-A, D08, L2-04), security architecture validation (D04-B, D07), provider/cost verification (D10), and Nigerian regulatory review remain pending.

---

## Historical Baseline (Backfilled from Verified Project Records)

*Only milestones directly evidenced in existing repository files are recorded below.*

- **[2026-11-30] — `HIST-03` — `AGENT.md` Initial Policy Consolidation:** Consolidated 24 technical stack, database, hosting, testing, Git, migration, and workflow decisions from `docs/audit/decisions.md`. *(Approval: `docs/audit/decisions.md` entries 1–24; Validation: policy consolidation only, not implementation evidence.)*
- **[2026-11-30] — `HIST-02` — `docs/PRD_v0.2.md` & `docs/audit/fix-log.md` (Rounds 1–5):** Revised PRD v0.1 through 5-round product debate and owner decision rounds L1–L5. *(Approval: `docs/audit/fix-log.md`; Verdict: `NOT READY TO BUILD`.)*
- **[Undated] — `HIST-01` — `docs/idea.md` & `docs/audit/prd-questions.md`:** Initial Nigerian pharmacy inventory/expiry product idea and discovery Q&A baseline. *(Preserved unchanged.)*
