---
name: inventory-integrity
description: Authoritative owner of batch quantities, unit conversions, atomic transactions, concurrency and idempotency. Load when receipts, stock-out, corrections, conversions, synchronization or recovery.
---

# inventory-integrity

**Load when:** Receipts, stock-out, corrections, conversions, synchronization, or recovery.
**Skip when:** Read-only presentation changes with no effect on balances or calculations.

## PRD justification
`docs/PRD_v0.3.md` — `F06` (`D06-B`, `D08`, `SEC-04`):
> Transactional concurrency prevents negative stock and double-deduction; idempotent retries return original outcome. Original `stock_movements` are immutable (no UI/app-role edits or deletions).

## Instructions
1. Load `authentication-and-tenant-security` for all protected mutations; load `pharmacy-expiry-safety` whenever stock eligibility or expiry applies.
2. Confirm `D06-B`, `D08`, `SEC-04`, and pharmacist-validated unit conversions; stop if required unit configurations are unvalidated.
3. Store and calculate quantities internally in the product's smallest permitted base unit; preserve `source_quantity`, `source_unit`, and conversion factor on historical records.
4. Execute balance checks and stock updates atomically inside `prisma.$transaction` using PostgreSQL `SELECT ... FOR UPDATE` row locks; reject negative stock and concurrent conflicts (`409 Conflict`).
5. Require a client-generated durable `idempotency_key` scoped to `(pharmacy_id, operation)` and persisted atomically with the movement; return the original committed outcome on retry and reject key reuse with a different payload.
6. Block offline stock writes; handle post-outage manual records and post-restore reconciliation locks (`L4-04`) before resuming ordinary movements.
7. Append immutable `stock_movements` and `audit_logs` rows (`REVOKE UPDATE, DELETE` for normal app DB role); record authorized corrections only as new compensating transactions with actor, reason, and timestamp.
8. Flag missing purchase costs rather than treating them as zero; use exact arithmetic without silent rounding drift.
9. Return plain user-facing recovery messages for conflicts (*"Stock has changed. Please check the available quantity."*), duplicates (*"This stock movement has already been recorded."*), and lost confirmations (*"We couldn't confirm whether your stock movement was saved. Check its status before trying again."*).
10. Test simultaneous `4 + 3` against `5`-unit races, server restarts/interrupted commits, idempotent retries, and DB-role immutability.

## Done checklist
- [ ] `FOR UPDATE` concurrency, negative-stock prevention, and unit conversion math verified.
- [ ] Durable idempotency survives server restarts and lost-response retries without double-deduction.
- [ ] `stock_movements` and `audit_logs` immutability verified against normal app DB role; compensating corrections work.
- [ ] Plain-language conflict/unknown-outcome recovery messages and sync tests pass.

## Example
Five units remain; concurrent requests for four and three cannot both succeed. If four commits first and the response is lost, retrying with the same `idempotency_key` returns the original result and one unit remains; the three-unit request fails with *"Stock has changed. Please check the available quantity."*
