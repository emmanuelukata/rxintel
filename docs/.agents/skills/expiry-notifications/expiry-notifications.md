---
name: expiry-notifications
description: Run deterministic expiry alerts with reliable delivery, callback verification and cost controls. Load when expiry jobs, thresholds, email/SMS delivery, retries or notification quotas.
---

# expiry-notifications

**Load when:** Expiry jobs, thresholds, email/SMS delivery, retries, or notification quotas.
**Skip when:** Static notification layout changes with no delivery or business-rule changes.

## PRD justification
`docs/PRD_v0.3.md` — `F10`, `F11`, `F12` (`D09`, `D10`):
> Alerts reach verified addresses; generation vs delivery outcomes tracked separately; bounded retries; respects free/premium quotas and budget cap.

## Instructions
1. Load `authentication-and-tenant-security` (tenant-scoped jobs/recipients) and `pharmacy-expiry-safety` (deterministic expiry classification).
2. Confirm `D09` tier entitlements (SMS is Premium-only), `D10` provider verification (Termii quote/delivery tests, Resend domain/limits), and approved budget caps; mark unverified provider webhook behavior as pending.
3. Run deterministic expiry evaluation on the `Africa/Lagos` schedule and create tenant-scoped, deduplicated in-app alerts first.
4. Enqueue independent delivery jobs with bounded retries and track `generated`, `submitted`, `delivered` (only when provider-confirmed), and `failed` states separately.
5. Verify provider webhook/callback authenticity using provider-supported signatures/secrets before accepting status updates; reject forged or unauthenticated callbacks.
6. Persist processed callback/event IDs to prevent duplicate callback side effects and block state regression (e.g., never regress `delivered` back to `submitted`).
7. Do not blindly resend chargeable SMS/email when delivery status is delayed or unknown; surface unknown/pending delivery status cleanly.
8. Warn admin at 80% budget/quota and stop chargeable external sends at cap while always preserving in-app alerts (e.g., *"You've reached your SMS limit. Your expiry alerts are still available in RXINTEL."*).
9. Test repeated cron runs, forged/duplicate/delayed callbacks, provider outages, and cap exhaustion.

## Done checklist
- [ ] In-app alerts deduplicated and always preserved when SMS/email quotas or caps are hit.
- [ ] Provider callback authenticity verified; duplicate callbacks and state regression prevented.
- [ ] Unknown delivery status does not trigger blind resends or false `delivered` states.
- [ ] Tenant isolation, bounded retries, and spending-cap tests pass.

## Example
If a Termii delivery callback arrives twice, the second is ignored idempotently without state regression. If the SMS cap is reached, chargeable sends stop and the UI shows: *"You've reached your SMS limit. Your expiry alerts are still available in RXINTEL."*
