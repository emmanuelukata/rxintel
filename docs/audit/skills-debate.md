# RXINTEL — Skills Debate

Date: 2026-12-04
Status: Proposed corrections; implementation not authorized.
Suggested location: `docs/audit/skills-debate.md`

## Scope and limitations

Review of eight specialized skills, including the updated pharmacy expiry safety skill. This records the preceding simulated debate, not independent expert sign-off, real-user research or implementation testing. The debate used PRD v0.2 references and previously approved product and security decisions; the current workspace PRD and skill files must be checked before applying findings. Findings below are proposals to verify, not proof of defects in the latest files.

## Round 1 — Product Manager

Checks PRD alignment, scope and business requirements. Retain eight skills subject to current PRD justification. Replace stale references; establish positive justification for AI, not merely its restrictions. Distinguish barcode receipt cost requirements from outgoing stock. Do not paywall essential safety, corrections or authorized expiry write-offs.

Verdict: Approve with corrections.

## Round 2 — Skeptical Engineer

Checks feasibility and failure handling. Instructions must produce testable guarantees, not merely promises.

| Skill | Challenge |
|---|---|
| Pharmacy expiry safety | Quarantine and stock-out must use compatible transaction safeguards. |
| Inventory integrity | Idempotency must survive restarts and repeated requests. |
| Authentication | PIN lockouts must not allow one employee to lock out an entire pharmacy. |
| Inventory import | Interrupted imports require recoverable outcomes under the approved import policy. |
| Notifications | Handle missing, delayed and duplicate provider callbacks where supported. |
| Barcode processing | Distinguish accidental duplicates from intentional quantity increases. |
| Offline security | Disconnected devices cannot guarantee immediate remote revocation. |
| AI intelligence | Provider downtime and concurrent requests must not break core operations or defeat spending controls. |

Stress tests:
- Five tablets remain; concurrent requests for four and three cannot both succeed. If four commits first, one remains.
- Quarantine commits before stock-out: reject the issue. If stock-out commits first, preserve its history and quarantine remaining stock.
- Database commits but response is lost: retry the same operation identity without a second deduction.
- Duplicate delivery callback: no duplicate effects; missing callback is not proof of failure.
- Import of 100 rows interrupted after 60 committed: if partial commits are permitted, identify committed rows and safely recover remaining rows; otherwise verify atomic rollback.

Verdict: Feasible in principle; failure tests required.

## Round 3 — Context Engineer

Checks duplication, conflicts and context cost. General workflow, approval and reporting belong in AGENT.md. Keep specialized safeguards in their owning skill and require dependent skills to load when applicable.

| Responsibility | Owner |
|---|---|
| Medication eligibility and expiry | pharmacy-expiry-safety |
| Transactions, concurrency, idempotency | inventory-integrity |
| Identity, permissions, tenant isolation | authentication-and-tenant-security |
| Spreadsheet processing | inventory-import |
| Delivery and callbacks | expiry-notifications |
| Barcode interpretation | barcode-processing |
| Offline caching | offline-data-security |
| AI behavior and provider access | ai-inventory-intelligence |
| General workflow and approvals | AGENT.md |

Previously reported line counts: expiry safety 51; seven other skills 35 each; total 296. Recount current files rather than treating these as current measurements. Correct reported capitalization issues if present. No ninth skill. Keep each skill under 100 lines and load only relevant skills.

Verdict: Approve with corrections.

## Round 4 — AI Trust and Security Reviewer

Checks privacy, authorization, AI safety and abuse resistance.

| Risk | Proposed safeguard |
|---|---|
| Cross-pharmacy exposure | Test every protected data path for tenant isolation. |
| PIN brute force | Server-side rate limits and secure recovery; test lockout abuse. |
| Malicious spreadsheets | Upload limits and safe parsing/export against formula injection. |
| Malicious barcode input | Treat scanner input as untrusted. |
| Forged callbacks | Verify authenticity using provider-supported mechanisms. |
| Duplicate callbacks | Persist and deduplicate event identities; prevent state regression. |
| Prompt injection | Prompts cannot override authorization or trusted instructions. |
| AI misinformation | Ground numerical claims in authoritative backend results. |
| Stolen offline devices | Test local protection and document disconnected residual risk. |
| Audit manipulation | Verify database-level restrictions on application-role updates/deletes. |

Example: if the backend reports ₦45,000 at risk of expiry, AI may explain that figure but must not invent ₦70,000 or recommend issuing unsafe medication. No clinical advice or AI writes. Core operations must work without AI.

Verdict: Conditional approval of documentation direction, not security certification.

## Round 5 — Pharmacy User (simulated)

Checks language and realistic recovery. Technical terms are appropriate in agent instructions, but the interface should tell employees what happened, whether information was saved, and what to do next.

| Situation | Suggested interface language |
|---|---|
| Transaction conflict | Stock has changed. Please check the available quantity. |
| Confirmed duplicate operation | This stock movement has already been recorded. |
| Unknown outcome | We couldn't confirm whether your stock movement was saved. Check its status before trying again. |
| Ineligible batch | This batch cannot be issued. Please check its expiry or quarantine status. |
| Stale cache | You're offline. This information may be out of date. |
| Unreadable barcode | We couldn't read this barcode. Enter the product details manually. |
| SMS limit | You've reached your SMS limit. Your expiry alerts are still available in RXINTEL. |
| AI unavailable | AI assistance is temporarily unavailable. You can still manage your inventory. |
| Partial import | 90 records were saved. 10 records need correction. |
| Permission denied | You don't have permission to perform this action. Contact your pharmacy owner. |

Only report a saved outcome when confirmed. Actual pharmacy user testing remains pending.

Verdict: Approve with language improvements.

## Round 6 — Cross-panel debate

**Product Manager:** No functionality without PRD justification.

**Engineer:** Failure handling is necessary for existing features to work reliably.

**Context Engineer:** Put reusable transaction safeguards in inventory integrity; other skills reference them.

**Security Reviewer:** References must trigger mandatory loading where relevant. Safety and authorization cannot be optional.

**Pharmacy User:** When something goes wrong, tell me what happened and what I should do.

**Product Manager:** Include recovery messages in existing acceptance criteria.

**Engineer:** Test failures as well as successful operations.

**Context Engineer:** No ninth skill is necessary.

**Security Reviewer:** Do not claim safeguards work without evidence.

Consensus: Retain eight justified skills, clarify ownership and make failure handling part of done criteria.

## Findings register

P0 = blocker for affected feature; P1 = important correction before implementation; P2 = quality/efficiency improvement. All findings require current-source verification.

| ID | Priority | Finding / proposed fix |
|---|---|---|
| S01 | P0 | Verify exact PRD quotations and requirement IDs against the authoritative version. |
| S02 | P0 | Preserve pharmacist validation gates for medication safety; do not invent sign-off. |
| S03 | P0 | Preserve offline security validation and disable-if-unsafe gate. |
| S04 | P1 | Define missing, delayed, duplicate and forged callback handling where supported. |
| S05 | P1 | Assign reusable transaction safeguards to inventory integrity and require dependent loading. |
| S06 | P1 | Specify interrupted import recovery and committed-row tracking consistent with approved policy. |
| S07 | P1 | Test PIN lockout abuse and safe recovery without weakening approved controls. |
| S08 | P1 | Strengthen AI grounding, output verification and failure tests. |
| S09 | P1 | Distinguish accidental repeated scans from intentional quantity increases. |
| S10 | P1 | Test application database role restrictions on audit and movement history. |
| S11 | P1 | Require plain-language failure messages and truthful recovery status. |
| S12 | P1 | Establish positive current PRD justification for AI functionality. |
| S13 | P1 | Distinguish barcode purchase-cost requirements for receipts versus issues. |
| S14 | P2 | Remove unnecessary duplication of AGENT.md and other skills. |
| S15 | P2 | Correct capitalization and standardize descriptions if needed. |
| S16 | P2 | Verify native skill discovery and filename convention; escalate if it prevents mandatory loading. |

Total: 16 findings — 3 P0, 10 P1, 3 P2.

## Proposed corrections by skill

| Skill | Correction |
|---|---|
| pharmacy-expiry-safety | Preserve race and interruption examples, eligibility gates and recovery messages. |
| inventory-integrity | Own concurrency, durable idempotency, atomic stock movements and immutable history safeguards. |
| authentication-and-tenant-security | Strengthen PIN abuse, revocation, tenant isolation and database privilege tests. |
| inventory-import | Define recoverable import outcomes and safe spreadsheet processing. |
| expiry-notifications | Handle callback authenticity, duplicates, delays and missing confirmations without blind resends. |
| barcode-processing | Clarify repeated scans, untrusted input, receipt/issue distinction and fallback. |
| offline-data-security | Strengthen stale-data warnings, reconnection checks and release gates. |
| ai-inventory-intelligence | Strengthen grounding, prompt injection defenses, provider failure and spending safeguards. |

## Final decision and release gates

All five simulated reviewers recommend retaining the eight skills with corrections, subject to current PRD justification. Every skill must remain under 100 lines with name, description, load when, skip when, exact PRD justification, steps, done checklist and short example. No additional skills or unapproved scope.

The debate does not authorize application implementation or establish pharmacist sign-off, security effectiveness, provider verification or release readiness. Record unresolved decisions and actual evidence separately. The owner retains final approval authority.
