---
name: offline-data-security
description: Restrict offline snapshots to approved owner personal devices and non-sensitive read-only data. Load when service workers, browser storage, offline identity, cache expiration or device enrollment.
---

# offline-data-security

**Load when:** Service workers, browser storage, offline identity, cache expiration, or device enrollment.
**Skip when:** Online-only UI with no caching or offline behavior.

## PRD justification
`docs/PRD_v0.3.md` — `F15` (`D07`, `SEC-03`):
> Only Owners on explicitly enrolled personal trusted devices (excluding shared counter PCs) may view previously loaded non-financial inventory/expiry snapshot; zero purchase costs, financial reports, employee credentials, or personal data cached; zero offline mutations permitted

## Instructions
1. Load `authentication-and-tenant-security` for device enrollment, Owner MFA verification, and revocation checks.
2. Confirm `SEC-03` technical validation (exact cache TTL, encryption feasibility, offline identity verification, and key management); **disable offline caching** and report blocker if safeguards cannot be demonstrated.
3. Allow enrollment exclusively on Owner-authorized personal devices; strictly block shared counter computers and non-Owner roles from caching.
4. Apply a strict allowlist of non-financial inventory/expiry fields (`product_name`, `batch_number`, `quantity`, `expiry_date`, `status`, `last_synced_at`); exclude all purchase costs, financial totals, supplier contacts, credentials, and employee PII.
5. Enforce approved cache expiration, strict CSP (XSS protection), and complete local cache deletion on logout or expiration.
6. Block all offline inventory additions, edits, stock-outs, exports, and settings changes; direct staff to manual outage logging and post-reconnect reconciliation.
7. Always display offline status, last synchronization timestamp, and a clear stale-data warning (*"You're offline. This information may be out of date."*).
8. On reconnect, re-verify identity, device trust, and permissions before refreshing data; purge invalidated caches and document that remote revocation cannot immediately wipe a disconnected device.
9. Test shared-device rejection, payload allowlist (zero cost/PII keys), cache expiry, logout wipe, blocked mutations, and reconnect revocation.

## Done checklist
- [ ] `SEC-03` cache TTL, encryption/key-management feasibility validated (or offline disabled).
- [ ] Shared counter PCs and non-Owner roles cannot cache; offline writes blocked.
- [ ] Zero purchase costs, financials, credentials, or PII in IndexedDB/Cache Storage.
- [ ] Stale-data warning, logout wipe, and reconnect revocation tests pass.

## Example
An Owner loses connectivity on an enrolled laptop and sees *"You're offline. This information may be out of date."* alongside non-financial stock/expiry counts, while costs and stock-outs remain unavailable.
