---
name: inventory-import
description: Validate, secure and recover CSV/Excel imports without duplicate stock. Load when CSV/Excel uploads, column mapping, validation, partial imports or retries.
---

# inventory-import

**Load when:** CSV/Excel uploads, column mapping, validation, partial imports, or retries.
**Skip when:** Manual single-record entry or unrelated UI work.

## PRD justification
`docs/PRD_v0.3.md` — `F03` (`L3-02`):
> Preview shows valid and rejected counts; user must explicitly confirm partial import or correct rows; rejected rows are downloadable/recoverable and persistently flagged; retries after uncertain commit are idempotent and never duplicate stock.

## Instructions
1. Load `authentication-and-tenant-security` (`Import inventory` permission & tenant isolation), `inventory-integrity` (atomic commits & idempotency), and `pharmacy-expiry-safety` (expiry validation).
2. Enforce file limits (`≤ 10 MB`, `≤ 10,000` rows), allowed extensions/MIME types, and safe spreadsheet parsing; never execute macros or formulas.
3. Require explicit column mapping and date format selection; preview normalized quantities, base units, purchase costs, and expiry dates.
4. Classify rows distinctly as `committed`, `rejected`, `pending`, or `uncertain`; flag ambiguous identities and uncertain expiry rather than silently merging or overwriting batches.
5. Present valid vs rejected counts and require explicit user confirmation before committing a full or partial import.
6. Persist an import batch `idempotency_key` and row-level commit markers so interrupted imports or retries resume/report already-committed rows without duplicating stock.
7. Sanitize all downloadable rejected-row CSV/Excel exports against formula injection (`CWE-1236`: neutralize leading `=`, `+`, `-`, `@`, `\t`, `\r`).
8. Display clear status messages (e.g., *"90 records were saved. 10 records need correction."* or *"We couldn't confirm whether your import finished. Check the import summary before retrying."*).
9. Test mixed files, interrupted mid-batch commits, idempotent retries, formula-injection payloads, and unauthorized uploads.

## Done checklist
- [ ] File size/row limits, safe parsing, and formula-injection export sanitization verified.
- [ ] Partial import requires explicit confirmation; `committed`, `rejected`, `pending`, and `uncertain` rows tracked.
- [ ] Interrupted import recovery and retries cannot duplicate committed stock.
- [ ] Plain-language import summary and rejected-row download work.

## Example
A 100-row upload is interrupted after 60 rows commit; recovery identifies the 60 committed rows, prevents re-committing them on retry, and lets the user confirm or download the remaining rows with *"60 records were saved. 40 records need review."*
