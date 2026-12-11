RXINTEL — Consolidated debate fix log (Rounds 1–4)
Date: 30 November 2026
Purpose: Product decision record for Antigravity and the next PRD revision.
Sources: RXINTEL PRD v0.1, Product Debate Report, prior round changelogs and follow-up discussion.
Scope: 16 issues across four rounds. Round 5 is excluded until discussed.
Status convention: Approved decisions are product directions, not implemented or validated features. Panel recommendations and unresolved details remain subject to approval or testing.
RXINTEL — Round 1 changelog
Date: 2026-11-30 | Layer 1 | Product decisions, not implementation evidence
L1-01 — Expiry loss measurement (P1)
Panel concern: The proposed 25% reduction in 90 days is misleading with a zero baseline.
Question: How should expiry losses be tracked and reduced?
Your fix and why: Require unit purchase price, not selling price; send warnings at 30 days, follow-up at 15 days with remaining units and value, and an expiry notification with value. Provide monthly and annual appraisals and congratulatory messages for expiry-free periods. This makes financial exposure visible and encourages timely action. POS remains deferred.
Requirement: Distinguish value at risk, expired stock value and confirmed write-offs. Report absolute NGN loss and loss per NGN received; percentage improvement only for comparable nonzero baselines.
Acceptance: Zero baseline shows N/A; quantities and costs reconcile; no double counting or unsupported savings claims.
Status: Direction confirmed; pilot targets and calculations require validation.
L1-02 — Onboarding (P2)
Panel concern: The proposed 80% first valid import within 15 minutes ignores preparation and abandonment.
Question: How will pharmacies with handwritten records onboard?
Your fix and why: Transcribe records into CSV and upload in bulk to reduce repetitive entry.
Proposed requirement: Provide template with product, batch, quantity, expiry and compulsory purchase price; validate and correct rows before confirmation. Retain Excel support.
Acceptance: Measure onboarding including corrections; separately report spreadsheet preparation; abandoned attempts count as failures.
Status: Direction confirmed; usability target unvalidated.
L1-03 — Alert reliability (P1)
Panel concern: Generating alerts does not establish delivery.
Question: How should users receive expiry warnings?
Your fix and why: In-app pop-ups on desktop/mobile, SMS and email in parallel to improve visibility.
Proposed requirement: Persistent notification history, independent delivery status, bounded retries, deduplication and quota handling.
Acceptance: Unconfirmed SMS is not counted as delivered; overdue generation and unknown delivery are visible.
Status: Direction confirmed; provider cost and reliability testing pending.
L1-04 — Market hypothesis (P1)
Panel concern: Manual stock tracking and financial losses are not established across Nigerian pharmacies.
Question: What evidence supports demand?
Your response: No direct pharmacy testimony or observation was supplied; you believe Fabude Pharmacy might like and adopt RXINTEL.
Requirement: Treat demand as a hypothesis, not a fact or customer commitment. Proposed research: interview representative pharmacies about current tools, expiry losses and willingness to adopt.
Acceptance: Separate reported problems from measured evidence.
Status: Pending market validation.
Panel rebuttal
Documentation is not operational evidence. Record acceptance evidence before release. No PRD or repository changes have been applied.
RXINTEL — Round 2 changelog
Date: 2026-11-30 | Layer 2 | Product decisions, not implementation evidence
L2-01 — Pharmacy locations (P1)
Panel concern: Targeting all pharmacy sizes could introduce multi-branch scope creep.
Question: How should an owner with multiple locations manage them?
Your fix and why: Each location has an independent dashboard and assigned manager. The same owner phone/email can receive location-specific expiry alerts from all locations, allowing the owner to contact the relevant manager without centralized branch management.
Requirement: Isolate workspaces; defer consolidated multi-branch management. Proposed safeguards: verify recipients and identify location in alerts.
Acceptance: Alerts identify the correct location; unauthorized cross-location access is blocked.
Status: Scope direction confirmed; login/workspace switching and pilot segment details remain open.
L2-02 — Shared computer and staff identity (P1)
Panel concern: Shared devices can expose prior sessions and obscure accountability.
Question: Shared login or individual staff accounts?
Your fix and why: One shared pharmacy workspace/computer, individual employee profiles and private PINs. Notify owner when an employee signs in; attribute stock changes to the authenticated employee.
Proposed requirement: Separate protected owner credentials; lock inactive sessions; verify PINs securely and enforce permissions server-side.
Acceptance: Next worker cannot access previous session; audit records identify actor, action and time; login notification identifies location and employee.
Status: Direction confirmed; authentication and security tests pending.
L2-03 — Expiry threshold permissions (P1)
Panel concern: Staff may lack permission to change thresholds.
Question: Can ordinary staff change warning intervals?
Your fix and why: Allow employees to change thresholds when the manager is unavailable, with personal PIN verification before saving; notify manager who acted. This avoids operational delays.
Proposed safeguards: Record old/new settings, actor and timestamp; allow owner to revoke permission; preserve expiry-day warnings; restricted users see read-only settings.
Acceptance: Authorized verified changes save and notify manager; unauthorized changes fail; affected batches are re-evaluated without duplicate alerts.
Status: Direction confirmed; safeguards and detailed role matrix require approval/testing.
L2-04 — Physical handling and expiry history (P1)
Panel concern: A digital expiry flag does not establish physical removal.
Question: Automatically remove expired stock or require human confirmation?
Your fix and why: Tag expired batches, disable ordinary selection, retain visibility until staff physically remove them, prompt for confirmation, then remove from the active dashboard while retaining history. Record expiry and removal dates for annual appraisal, quantities, losses and responsiveness.
Requirement: Do not automatically deduct physical stock or permanently delete records. Expired batches are unavailable for ordinary issuance but remain visible as awaiting removal. After physical separation, an authorized employee confirms actual quantity removed; retain the historical record.
Proposed refinement: Label action 'Confirm removal' rather than 'Delete'; verify employee PIN, record batch, quantity, purchase cost, expiry date, removal time and actor. Track partial removals and final disposal/return separately. Distinguish expired value from confirmed write-offs and any recoveries.
Acceptance: Expiry alone does not reduce physical quantity; expired stock cannot be ordinarily issued; confirmation records only actual removal; history remains available; monthly/annual reports reconcile and show response time without double counting.
Status: Direction confirmed; physical segregation/disposition procedures require pharmacist validation; implementation untested.
Panel rebuttal
Documentation does not establish feasibility. Record acceptance evidence before release. No PRD or repository changes have been applied.
RXINTEL — Round 3 changelog
Date: 30 November 2026
Status: Product decisions recorded; implementation and validation pending.
Source: PRD v0.1 and Product Debate Report, Round 3. Panel is simulated.
L3-01 — Freemium and premium features (P1)
Original PRD: F16, line 142; AI and barcode excluded in proposed scope.
Panel concern: Commercial entitlements and upgrade process are undecided.
Question: Which features should be free or premium?
User decision and rationale: Provide genuine free operational value to encourage adoption. AI assistance and barcode scanning are premium-only from day one.
Agreed requirements: Core inventory and bulk CSV/Excel import remain available to free users, subject to approved limits. Premium scanning identifies a product from one box, permits entry of pack count and units per pack, and calculates quantity and value. Purchase cost is compulsory. Capture entry time automatically; confirm supplier, cost, batch and expiry before saving. Populate only verified barcode fields; separate batches with different expiry dates. Existing warnings must not disappear at quota exhaustion.
Proposed safeguards: USB scanner support, manual registration of unknown barcodes, read-only inventory AI with no clinical advice or stock changes, permission-aware AI responses, persistent in-app alerts and metered SMS/email. Exact quotas and channel entitlements are not approved.
Acceptance criteria: Free users cannot access premium AI/scanning; premium users can scan and confirm a batch; 50 packs of four units yield 200 units; different expiry batches remain separate; unknown barcode never invents expiry; existing warnings remain visible.
Status: Scope decision approved; pricing, billing, provider/catalog coverage, cost, security and engineering feasibility pending. POS remains excluded.
L3-02 — Partial spreadsheet imports (P1)
Original PRD: F03, line 116.
Panel concern: Partial imports can silently omit invalid rows.
Question: Import valid rows immediately or require all corrections first?
User decision and rationale: Both free and premium users should choose either option; free users should receive meaningful value rather than unnecessary restrictions.
Agreed requirements: Preview valid and invalid counts. Offer explicit partial-import confirmation or correction before import. Allow rejected rows to be downloaded or corrected in the app. Show persistent outstanding-error warnings and reminders; distinguish partial success from full success. Prevent duplicates on retry.
Acceptance criteria: A 500-row file with 480 valid rows and 20 errors can commit only the 480 after confirmation, or commit nothing while corrections are made. The 20 remain recoverable and visible; retry cannot duplicate committed rows. Reports disclose incomplete coverage.
Status: Product decision approved; reminder details and implementation tests pending.
L3-03 — Staff permissions and financial visibility (P0)
Original PRD: F02, line 114.
Panel concern: Missing permission matrix risks unauthorized actions and data exposure.
Question: Who may see financial risks and individual purchase prices?
User decision and rationale: All authenticated employees in a pharmacy can see potential expiry losses so they can act or alert the owner. Individual purchase prices are restricted unless the owner explicitly grants access.
Agreed requirements: Workspace isolation; staff may perform permitted inventory actions with individual PIN accountability, including delegated threshold changes agreed in Round 2. Restrict purchase-price access by default. Preserve expiry visibility for all staff.
Proposed safeguards: Show aggregated risk to ordinary employees to reduce inference of unit price from quantity and exact batch value; this was not unambiguously approved. Restrict sensitive exports, price edits and permission management to explicitly authorized roles. Where cost entry is needed without cost visibility, consider write-only entry and test it. Enforce access on the server, including exports and AI.
Acceptance criteria: Ordinary staff can see expiry risk but cannot retrieve restricted purchase prices through UI, direct requests, exports or AI; authorized staff can access granted fields; revoked users cannot perform protected operations; audit records identify actor and change.
Status: Financial visibility policy approved; aggregation design, complete role matrix, inference risk and security tests remain open.
L3-04 — Ambiguous expiry dates (P0)
Original PRD: Edge case, line 349, proposes start-of-expiry-date classification pending approval.
Panel concern: Ambiguous dates and unapproved interpretation could cause unsafe classification.
Question: How should complete, month/year-only, and missing or unreadable dates be handled?
User decision and rationale: Manual verification and entry should be supported without requiring a barcode. The user expects missing expiry labels to be uncommon in Nigeria; this is an unvalidated hypothesis. The user approved the safeguards below.
Agreed requirements: Accept valid complete dates. Preserve original date precision and apply a pharmacist-approved rule for month/year-only labels. Flag missing, unreadable or uncertain dates as Verification Required and notify the pharmacist. Authorized staff can enter verified batch-specific information from reliable evidence. Never invent a date or assume a shared manufacturer/distributor implies identical expiry. Keep uncertain stock visible but block ordinary stock issuance until verified. Manual verification is available on both plans. Expired stock remains blocked from ordinary issuance; physical handling follows Round 2.
Proposed implementation safeguards: Record verification evidence, actor, timestamp and prior value; distinguish unverified inventory from usable stock. Apply the same validation to manual, barcode and bulk-import workflows. Keep invalid spreadsheet rows in the import recovery workflow until corrected; do not silently count them as usable stock.
Acceptance criteria: Complete valid dates are accepted; month/year dates retain original precision and use only an approved interpretation; missing or uncertain dates cannot be issued; verified corrections are auditable; different batches cannot inherit dates without evidence.
Status: Product workflow approved; actual pharmacist approval of exact expiry-day and month/year rules, operational validation and engineering tests remain P0 gates. RXINTEL does not control physical dispensing.
Panel rebuttal and remaining gates
The panel warns that documentation does not establish operational feasibility. Record acceptance evidence before release. Commercial terms, full permission matrix, exact expiry interpretation and testing remain unresolved. No implementation or repository modification has been performed. Append this document to CHANGELOG.md after review.
Round 4 — Quality, reliability and operating costs
L4-01 — Operating budget (P1)
Original requirement: PRD line 250: proposed ₦100,000 monthly budget and free-tier quotas.
Issue: Actual provider charges and retries may exceed the budget.
Question: Should RXINTEL enforce a monthly operating budget and automatically limit chargeable services?
Your decision: Yes. Cover hosting, SMS, email and AI; preserve essential in-app expiry warnings.
Fix: Meter expenditure, reserve essential infrastructure capacity and stop additional chargeable usage at the approved cap. Panel proposes an administrator warning at 80%.
Acceptance: Simulated cap exhaustion limits chargeable usage without hiding expiry warnings or shutting down essential infrastructure.
Status: Principle approved; actual budget, quotas and provider quotes pending.
L4-02 — Mobile responsiveness (P1)
Original requirement: PRD line 244: desktop-first with essential mobile read-only and recovery actions.
Issue: Mobile tasks and accessibility checks were insufficiently specified.
Question: Should mobile support full operations or primarily monitoring?
Your decision: Desktop remains the primary operational platform. Mobile provides dashboard overview, available stock, expired and upcoming-expiry stock, and alerts. No adding or modifying inventory on mobile.
Fix: Provide responsive read-only monitoring, sign-in and account recovery on mobile; full authorized operational tasks on desktop. Panel proposes testing at 360 px and keyboard-only desktop import and error recovery.
Acceptance: Mobile monitoring and recovery work without clipped controls; mobile inventory mutations are unavailable; desktop tasks have no keyboard traps. Verify WCAG 2.2 AA.
Status: Scope approved; accessibility and usability testing pending.
L4-03 — Offline access and privacy (P0)
Original requirement: PRD line 240: trusted-device read-only snapshot, maximum 24 hours.
Issue: Disconnected devices cannot receive immediate remote revocation; shared computers could expose sensitive data.
Question: Who should have offline access and what should they be able to see or do?
Your decision: Owners only, on approved personal devices, may view previously loaded stock and expiry information for up to 24 hours. No financial information, staff data, additions, modifications or report downloads.
Fix: Explicit trusted-device enrollment, dated snapshot, no supplier contacts or sensitive data, no offline writes, no shared-device caching. Block access after expiry or local logout; refresh and enforce revocation on reconnection. Disable caching if safe enforcement cannot be demonstrated.
Acceptance: Staff/shared devices cannot cache; expired snapshots cannot be accessed; no prohibited fields or operations are available offline.
Status: Policy approved; security testing and disconnected-revocation residual risk remain release gates.
L4-04 — Backup and disaster recovery (P0)
Original requirement: PRD line 246: daily backups, recovery point up to 24 hours, recovery time up to eight hours.
Issue: Losing a day of stock movements may undermine inventory accuracy.
Question: Launch with a phased affordable backup plan or pay for faster recovery immediately?
Your decision: Adopt the phased plan and upgrade when subscriber revenue makes the more expensive option affordable.
Fix: Initial plan: automatic backups every six hours, encrypted and separately stored; additional backups before major database updates; test updates in a safe environment; target restoration within four hours. Notify affected owners after recovery, display last confirmed recovery time, mark inventory as requiring reconciliation, and require authorized sign-off before ordinary movements resume. Later, introduce more frequent backups, point-in-time recovery and faster restoration.
Acceptance: Restore exercise verifies backup integrity, recovery targets, notification and reconciliation lock. Confirm pharmacy tolerance for potential loss of up to six hours of changes under the target; failed backups may increase actual loss. Unsaved changes during outages are not guaranteed recoverable.
Status: Phased approach approved; provider feasibility, costs, backup retention, recovery tests and pharmacy acceptance pending.

Round 4 rebuttal: Documented policies are not proof of feasibility. Record acceptance evidence before release, especially for offline privacy and recovery.

RXINTEL — Round 5 decision changelog
Date: 30 November 2026
Status: Partial decision closure; not build approval.
Sources: RXINTEL PRD v0.1 and Product Debate Report, Round 5; subsequent discussion.
Purpose: Update the PRD and AGENT.md in Antigravity after reviewing this register.
L5-01 — Product ownership and approval (P0)
- Original requirement: PRD line 290 asks who owns approval and what team/budget is available.
- Concern: Unapproved requirements may be treated as binding.
- Question: Who has final decision authority?
- Discussion: The user said “You are the sole final decision maker.” The assistant subsequently interpreted this as the user being the sole product owner. This ambiguity requires explicit confirmation; AI cannot independently authorize real-world business commitments.
- Proposed fix: Identify a human accountable approver; agents must escalate unresolved business rules and record decisions, dates and evidence. Obtain approval of P0 policies, scope, budget and pilot targets.
- Acceptance: Named human approver and recorded approvals; no invented business rules.
- Status: Clarification required; team and budget remain pending.
L5-02 — Freemium limits and inventory safety (P1)
- Original requirement: PRD line 363 preserves records and in-app expiry visibility at plan limits.
- Concern: Capacity limits could block safe corrections and disposition.
- Question: Should new batches be blocked while existing safety actions remain available?
- User response: “That's that's nice, that's nice.”
- Agreed fix: At the approved capacity limit, block new batch creation, including through imports, while preserving authorized corrections, recorded expired-stock removals, existing records and essential in-app warnings. Retain history and existing permissions.
- Acceptance: At capacity, authorized correction and write-off succeed; new batch creation fails with a clear explanation; existing warnings remain visible.
- Status: Policy accepted; exact quotas and implementation tests pending.
L5-03 — Concurrent stock changes and network retries (P0)
- Original requirement: PRD lines 347, 355 and 361 address retries, interrupted adjustments and conflicting changes.
- Concern: Uncertain commits and retries may duplicate or lose movements.
- Question for confirmation: If two staff each attempt to remove seven units from a batch of ten, should the second conflicting action be rejected, and should retrying a saved operation return its original result without deducting again?
- Panel fix: Every confirmed import or movement has a recoverable outcome. Reject conflicting operations safely; retry an uncertain commit without repeating the movement.
- Acceptance: One seven-unit removal leaves three units; the conflicting removal fails; retry of the successful operation leaves three units.
- Status: Resolved in simulated panel only; user confirmation and engineering tests outstanding. No implementation evidence.
L5-04 — Units and pack conversion (P0)
- Original requirement: PRD line 157 leaves units of measure undecided and originally makes acquisition cost optional.
- Concern: Incorrect pack conversion can distort quantities and financial loss.
- Prior user input: Purchase price is compulsory; barcode workflow should accept box count and units per box, e.g. 50 boxes × 4 units = 200 units.
- Question for confirmation: Should each product have one approved base stock unit, with explicit pack conversions for all receipt methods?
- Proposed fix: Preserve original pack quantities, require verified conversion, reject unknown or inconsistent units, and normalize acquisition cost per base unit. Apply to manual entry, imports and barcode workflows. Do not silently infer conversions.
- Acceptance: 50 boxes of four units reconcile to 200 units; unknown conversion blocks confirmation; total acquisition value reconciles with unit cost.
- Status: Prior user preference recorded; full conversion policy and pharmacist validation pending.
Supplemental decisions (not original Round 5 issue IDs)
Pricing and subscriptions
- Source: PRD line 297; debate L3-01.
- Question: Set prices now or defer?
- User decision: “Let's leave pricing for now.”
- Fix: Preserve previously agreed free/premium feature boundaries; do not invent prices, numerical quotas, billing rules or payment commitments.
- Acceptance: Pricing remains explicitly pending; no unapproved commercial claims.
- Status: Deferred; commercial validation before paid launch.
Legal and regulatory compliance
- Source: PRD lines 238, 283 and 299.
- Question: Specify Nigerian obligations now or research before launch?
- User decision: Research before launch; no specific rules identified yet.
- Fix: Track applicable privacy, pharmacy and other legal obligations as a pre-launch gate. Recommended interim approach: planning and synthetic-data prototyping only until relevant obligations for real data use are reviewed.
- Acceptance: Document applicable obligations and review evidence; no unsupported compliance claims.
- Status: Research pending; compliance not established.
Customer support
- Question: Commit to a response time or defer?
- User decision: Provide support without a response-time target for now.
- Fix: Document support availability without promising an SLA, hours or response times. Support channels, staffing and training arrangements remain undecided.
- Acceptance: No unapproved response-time promises in product or documentation.
- Status: Support commitment accepted; operational details pending.
Handoff to Antigravity
- Update PRD and AGENT.md with confirmed decisions only.
- Preserve pending items as explicit questions, not invented requirements.
- Obtain clarification on ownership and confirmation of L5-03 and L5-04.
- Record acceptance evidence and rerun failed reliability checks before binding build approval.
- No repository files have been changed by this changelog.


---

## Audit Findings Resolution Register (30 November 2026)

Status legend: `Open` | `Approved — awaiting documentation correction` | `Documentation corrected` | `Validation pending` | `Verified` | `Deferred` | `Blocked`
*(Note: Documentation corrections do not mark implementation, security testing, or domain validation as `Verified`.)*

| Finding ID | Severity | Summary | Resolution Notes | Status |
|---|---|---|---|---|
| **F01** | P0 | Stale `PRD.md` reference in `AGENT.md` §1 | Updated `AGENT.md` §1 to reference `docs/PRD_v0.3.md` as authoritative PRD. | Documentation corrected |
| **F02** | P0 | `CHANGELOG.md` referenced in `AGENT.md` §1 did not exist | Created structured root `CHANGELOG.md`. | Documentation corrected |
| **F03** | P0 | AI scope contradiction across PRD v0.2, `fix-log.md`, and `AGENT.md` | Resolved by **D01**: RXINTEL Intelligence approved as Premium MVP feature built after core inventory. | Validation pending *(model, privacy, quotas, accuracy)* |
| **F04** | P1 | PRD v0.2 backup target ("daily / ≤24h") outdated vs L4-04 phased plan | Updated `docs/PRD_v0.3.md` §Layer 4 to reflect approved phased strategy; 6h/4h targets marked `[VALIDATION REQUIRED]`. | Validation pending *(provider feasibility, costs, restore test)* |
| **F05** | P1 | `AGENT.md` §5 backup gate lacked phased plan & reconciliation lock detail | Updated `AGENT.md` §5 production gate to reference phased strategy, 6h/4h validation gates, and post-restore reconciliation lock. | Validation pending |
| **F06** | P1 | Barcode scanning missing PRD feature card despite L3-01 | Resolved by **D03**: Added `F22 Barcode scanning` to `docs/PRD_v0.3.md` §Layer 3 including stock-out support. | Validation pending *(hardware & packaging tests)* |
| **F07** | P1 | Missing Free vs Premium feature-to-tier mapping table | Resolved by **D09**: Added full 16-category Subscription Entitlement Matrix in `docs/PRD_v0.3.md` §Layer 3 §4. | Documentation corrected *(exact quotas/pricing Deferred)* |
| **F08** | P1 | `DESIGN_SYSTEM.md` referenced as existing in `AGENT.md` §1 | Marked `DESIGN_SYSTEM.md` as a future file (skip if absent) in `AGENT.md` §1. | Documentation corrected |
| **F09** | P1 | `AGENT.md` lacked Rounds 2–5 & post-audit behaviour enforcement | Translated D01–D10 and Rounds 2–5 decisions into `AGENT.md` §3 technical enforcement rules. | Documentation corrected |
| **F10** | P1 | Root `CHANGELOG.md` missing as canonical change record | Created root `CHANGELOG.md` with supported historical backfill and current consolidation entries. | Documentation corrected |
| **F11** | P1 | Ambiguous relationship between shared-device PINs and Supabase Auth | Resolved by **D04-B**: Supabase Auth primary + server-validated 6-digit PINs with full session switching. | Validation pending *(security architecture validation)* |
| **F12** | P2 | Technology stack duplicated in PRD v0.2 §Layer 4 §2 | Replaced PRD v0.3 §Layer 4 §2 stack prose with concise cross-reference to `AGENT.md`. | Documentation corrected |
| **F13** | P2 | Verification gates and open questions duplicated without ownership | Separated product/pharmacist/commercial gates (`PRD_v0.3.md` §Layer 5) from technical verification gates (`AGENT.md` §6). | Documentation corrected |
| **F14** | P2 | PRD revision history missing R5 supplemental & post-audit decisions | Updated `docs/PRD_v0.3.md` Revision History with R5-S1–S3 and D01–D10. | Documentation corrected |
| **F15** | P2 | Missing cross-references between PRD and `AGENT.md` | Added bidirectional cross-references in `AGENT.md` §1/§3/§6 and `docs/PRD_v0.3.md` Header/§Layer 4/§Layer 5. | Documentation corrected |
| **F16** | P2 | PRD M6 milestone lacked cross-reference to `AGENT.md` §5 release gates | Added explicit cross-reference in `docs/PRD_v0.3.md` §Layer 5 §4. | Documentation corrected |
| **F17** | P2 | `AGENT.md` §2 AI detail appeared unconditional before scope approval | Resolved by **D01**: Scoped AI as Premium MVP built after core inventory, subject to pending verification gates. | Validation pending *(model, balance, privacy, quotas)* |
| **F18** | P2 | Customer support without SLA (R5-S3) absent from PRD | Recorded in `docs/PRD_v0.3.md` Revision History (R5-S3) and §Layer 5 §2 (#4). | Deferred *(channels/staffing pending)* |
| **F19** | P3 | `TASKS.md` referenced as existing in `AGENT.md` §1 | Marked `TASKS.md` as a future file (skip if absent) in `AGENT.md` §1. | Documentation corrected |
| **F20** | P3 | PRD §Layer 4 §3 referenced `./idea.md` relative path | Verified: `PRD_v0.3.md` sits in `docs/`, so `./idea.md` correctly resolves to `docs/idea.md`. | Documentation corrected |
| **F21** | P3 | PRD Reading Convention unclear on confirmed vs proposed items | Updated `docs/PRD_v0.3.md` Reading Convention to distinguish confirmed decisions (including D01–D10) from assumptions/pending validations. | Documentation corrected |


---

## Security Architecture Consolidation Register (4 December 2026)

Status legend: `Documentation corrected` | `Validation pending` *(No application code or security testing has been performed.)*

| ID | Summary | Documentation Status | Remaining Validation / Testing |
|---|---|---|---|
| **SEC-01** | Hybrid Device-Bound Server Session (Approach A: Supabase Auth + MFA, Argon2id 6-digit PINs, `HttpOnly` opaque employee sessions, prior-session invalidation) | Documentation corrected | Implementation-level security testing (PIN switch, token replay, MFA gate, Argon2id) |
| **SEC-02** | Server-Side Tenant-Scoped DAL + PostgREST RLS Lockdown (free & premium) | Documentation corrected | Automated cross-tenant isolation tests (DAL, PostgREST, exports, jobs, AI, realtime) |
| **SEC-03** | Owner-only read-only offline access on personal devices (Option A; non-financial only; residual risk accepted) | Documentation corrected | Technical validation of cache TTL, encryption feasibility, offline identity & key management |
| **SEC-04** | Audit log & stock movement immutability (`REVOKE UPDATE, DELETE` for normal app role; compensating corrections; 5-yr retention) | Documentation corrected | DB privilege/inheritance verification, compensating correction & archival tests |
| **SEC-05** | PIN lockout (5 attempts / 15 min + Owner alert) & shared-device timeouts (15 min idle / 8h max, manual lock, immediate switch/revocation) | Documentation corrected | Technical validation of rate-limiting/anti-DoS, recovery process & lockout notification delivery |


---

## Skills Debate Resolution Register — S01–S16 (4 December 2026)

Source: `docs/audit/skills-debate.md` (preserved unchanged as audit record).
*(Note: Documentation corrections do not mark pharmacist sign-off, technical validation, or implementation testing as complete.)*

| ID | Priority | Verification Result | Documentation Action | Affected Files | Remaining Blocker / Validation |
|---|---|---|---|---|---|
| **S01** | P0 | Valid | Replaced stale `PRD v0.2` citations with verbatim `docs/PRD_v0.3.md` quotations & IDs (`F01–F23`, `D01–D10`, `SEC-01–SEC-05`). | All 8 skills | None on documentation |
| **S02** | P0 | Valid | Preserved pharmacist validation gates (`D06-A`, `D08`, `L2-04`) without inventing sign-off. | `pharmacy-expiry-safety.md`, `inventory-integrity.md` | Qualified pharmacist sign-off required |
| **S03** | P0 | Valid | Preserved `SEC-03` / `D07` validation gate and disable-if-unsafe requirement. | `offline-data-security.md` | Cache TTL, encryption & key-management validation |
| **S04** | P1 | Valid | Added provider callback authenticity, deduplication, no state regression, and no blind resend rules. | `expiry-notifications.md` | Termii/Resend webhook verification & delivery tests |
| **S05** | P1 | Valid | Consolidated concurrency/idempotency ownership into `inventory-integrity.md`; added explicit dependent-skill loading. | `inventory-integrity.md`, `pharmacy-expiry-safety.md`, `AGENT.md` | Concurrency & restart-retry implementation tests |
| **S06** | P1 | Valid | Added interrupted import recovery (`committed`/`rejected`/`pending`/`uncertain`), idempotency, and `CWE-1236` export sanitization. | `inventory-import.md` | Import recovery & formula-injection tests |
| **S07** | P1 | Valid | Added PIN lockout abuse/anti-DoS/recovery testing requirements without weakening `SEC-05`. | `authentication-and-tenant-security.md` | Rate-limit, anti-DoS & recovery technical validation |
| **S08** | P1 | Valid | Added `OWASP LLM01/LLM02` grounding, RBAC cost-stripping, provider downtime, and concurrent spend-cap rules. | `ai-inventory-intelligence.md` | DeepSeek model, privacy & quota verification |
| **S09** | P1 | Valid | Distinguished accidental repeated scans from intentional quantity increments via confirmation. | `barcode-processing.md` | Hardware & real-packaging tests (`D03`) |
| **S10** | P1 | Valid | Added DB-role `REVOKE UPDATE, DELETE` verification (`SEC-04`) across `audit_logs` & `stock_movements`. | `authentication-and-tenant-security.md`, `inventory-integrity.md` | PostgreSQL privilege & inheritance tests |
| **S11** | P1 | Valid | Added plain-language, actionable user-facing recovery message rules and examples. | All 8 skills | Pharmacy user usability validation |
| **S12** | P1 | Valid | Replaced negative AI quote with positive `docs/PRD_v0.3.md` `F23` (`D01`) justification. | `ai-inventory-intelligence.md` | Core inventory built first; DeepSeek verification |
| **S13** | P1 | Valid | Distinguished incoming receipt (cost required) from outgoing stock-out (FEFO/no cost entry). | `barcode-processing.md` | Packaging & workflow tests |
| **S14** | P2 | Valid | Removed repeated `AGENT.md` boilerplate and duplicated transaction mechanics across skills. | All 8 skills | None |
| **S15** | P2 | Valid | Fixed `cSV`/`aI` capitalization and standardized 7-part structure (<100 lines each). | All 8 skills | None |
| **S16** | P2 | Requires owner approval | Verified native discovery requires `.agents/skills/<name>/SKILL.md` at project root; documented pending migration in `AGENT.md` §7 without moving files unapproved. | `AGENT.md` §7 | Owner approval to migrate `docs/.agents/skills/<name>/<name>.md` → `.agents/skills/<name>/SKILL.md` |
