---
name: pharmacy-expiry-safety
description: Enforce validated expiry interpretation, FEFO, quarantine and safe batch eligibility. Load when expiry classification, FEFO, quarantine, disposition or stock issue eligibility.
---

# pharmacy-expiry-safety

**Load when:** Expiry classification, FEFO, quarantine, disposition, or stock issue eligibility.
**Skip when:** Purely visual changes that cannot affect safety rules.

## PRD justification
`docs/PRD_v0.3.md` — `F05` & `F06` (`D06-A`, `L2-04`):
> Complete dates and month/year dates (proposed: valid through final day of month, pending pharmacist validation) preserve original printed precision; year-only/missing/uncertain dates are flagged `Verification Required` and blocked from ordinary stock-out until pharmacist-verified.

## Instructions
1. Load `inventory-integrity` and `authentication-and-tenant-security` for any protected stock mutation or batch eligibility update.
2. Verify `D06-A`, `D08`, and `L2-04` pharmacist sign-off status; stop and flag if unresolved expiry rules are required for implementation.
3. Preserve original printed expiry text and date precision; flag missing, year-only, conflicting, or ambiguous dates as `Verification Required`.
4. Classify expiry using deterministic server logic in `Africa/Lagos` time only—never AI.
5. Recommend earliest-expiring eligible batches (FEFO) for stock-out, requiring human confirmation of the actual physical batch issued.
6. Recheck batch expiry, quarantine, and verification status inside the `inventory-integrity` transaction; reject ineligible batches.
7. Keep expired stock visible until pharmacist-authorized quarantine and `Confirm removal` disposition; never auto-deduct expired stock.
8. Return plain, actionable user-facing messages for ineligible batches and uncertain outcomes (e.g., *"This batch cannot be issued. Please check its expiry or quarantine status."*).
9. Test date boundaries, month/year formats, leap years, quarantine-first vs stock-out-first races, and quota-exhausted safety access.

## Done checklist
- [ ] Pharmacist validation gates (`D06-A`, `D08`, `L2-04`) verified or flagged as open blockers.
- [ ] Expired, quarantined, and `Verification Required` batches rejected server-side for ordinary stock-out.
- [ ] Original printed expiry precision preserved; FEFO recommends nearest valid batch.
- [ ] Boundary, quarantine-vs-issue race, and plain-language recovery message tests pass.

## Example
If quarantine commits before a concurrent stock-out, the stock-out is rejected with: *"This batch cannot be issued. Please check its expiry or quarantine status."* If a batch has an unreadable expiry, it is flagged `Verification Required` for pharmacist review.
