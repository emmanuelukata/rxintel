---
name: barcode-processing
description: Decode supported barcodes safely and verify product, batch and stock information. Load when scanner input, GS1 DataMatrix, catalogue lookup or barcode-assisted stock movements.
---

# barcode-processing

**Load when:** Scanner input, GS1 DataMatrix, catalogue lookup, or barcode-assisted stock movements.
**Skip when:** Manual entry without scanner or catalogue changes.

## PRD justification
`docs/PRD_v0.3.md` — `F22` (`D03`):
> USB keyboard-style and 2D/GS1 DataMatrix scanners populate verified product, batch, and expiry fields; unknown barcodes allow authorized manual registration; different expiry dates stay separate batches; pack count × units/pack calculates quantity; human confirmation required before saving; duplicates prevented.

## Instructions
1. Load `authentication-and-tenant-security` (`D09` Premium check & RBAC), `inventory-integrity` (transactions, conversions & idempotency), and `pharmacy-expiry-safety` (expiry & FEFO eligibility).
2. Confirm `D03` hardware and real pharmaceutical packaging test evidence; never introduce paid external catalogues without owner approval.
3. Treat all scanner input (USB keyboard-wedge and 2D/GS1 DataMatrix) as untrusted input; validate length, character set, and structure server-side.
4. Extract only fields actually encoded in the barcode; never infer or fabricate missing batch numbers, expiry dates, or serials.
5. Resolve identifiers against the internal verified catalogue; for unknown or unreadable codes, fall back to authorized manual registration/entry with a clear message (*"We couldn't read this barcode. Enter the product details manually."*).
6. Distinguish **incoming receipts** (purchase cost required per `D08`/`L3-01`; pack count × units/pack calculated) from **outgoing stock-outs** (cost entry not required; FEFO batch confirmation & permission checks enforced).
7. Distinguish accidental repeated scans (e.g., rapid double-scan of the same serialized/active item within a short window or duplicate submission) from intentional quantity increases by requiring explicit quantity/scan confirmation before committing.
8. Route all barcode-assisted receipts and stock-outs through `inventory-integrity` and `pharmacy-expiry-safety`; never bypass expiry, quarantine, or concurrency rules.
9. Test real packaging, malformed/malicious scanner strings, accidental double-scans, receipt vs stock-out flows, and Premium gating.

## Done checklist
- [ ] Untrusted scanner input validated; zero fabricated batch/expiry fields.
- [ ] Receipt (cost required) vs stock-out (FEFO/no cost entry) rules enforced.
- [ ] Accidental repeated scans distinguished from intentional quantity increments via confirmation.
- [ ] Manual fallback, Premium entitlement, and safety-gate tests pass.

## Example
Scanning the same box twice during a stock-out prompts confirmation instead of silently doubling the deduction; an unreadable code displays: *"We couldn't read this barcode. Enter the product details manually."*
