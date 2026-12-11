---
name: authentication-and-tenant-security
description: Enforce device-bound sessions, RBAC, PIN lockouts, tenant isolation and audit protection. Load when authentication, protected endpoints, database access, permissions, exports or private data subscriptions.
---

# authentication-and-tenant-security

**Load when:** Authentication, protected endpoints, database access, permissions, exports, or subscriptions to private data.
**Skip when:** Public static content with no protected data or authentication behavior.

## PRD justification
`docs/PRD_v0.3.md` — `F02` & `F01` (`SEC-01`, `SEC-02`, `SEC-05`):
> Deny-by-default server-side enforcement via Tenant-Scoped DAL matches the D05 permission matrix.

## Instructions
1. Enforce `SEC-01`, `SEC-02`, `SEC-04`, `SEC-05`, and the `D05` 4-role permission matrix on every protected route, export, job, AI query, and realtime channel.
2. Use Supabase Auth + MFA for Owner/admin operations and shared-device enrollment (`rx_device` `HttpOnly` cookie); never allow PIN-only sessions to access admin, billing, cost, or device-management actions.
3. Hash 6-digit employee PINs with Argon2id (+ salt and server pepper); issue server-side `HttpOnly` opaque `employee_sessions` bound to `(pharmacy_id, employee_id, device_id)`—never a UI-only lock or inherited Owner session.
4. Enforce server-side PIN lockout (5 failed attempts → 15-min lockout + Owner notification), 15-min idle / 8h absolute shared-device timeouts, manual lock, immediate prior-session invalidation on switch, and anti-DoS/distributed-guessing protections (`SEC-05`).
5. Compute effective permissions and `employee.status` server-side from PostgreSQL on every request (never rely on stale JWT claims); block pharmacist-only disposition overrides for non-pharmacists.
6. Route all queries through a mandatory Server-Side Tenant-Scoped DAL deriving `pharmacy_id` from the verified session (never client input), and enforce PostgREST RLS lockdown because Prisma uses `BYPASSRLS` by default.
7. Send `Cache-Control: no-store` on authenticated responses and force multi-tab mismatch detection on user switch.
8. Verify `REVOKE UPDATE, DELETE` on `audit_logs` and `stock_movements` for the normal app DB role, checking inherited privileges and table ownership.
9. Show clear, non-leaking user messages (e.g., *"You don't have permission to perform this action. Contact your pharmacy owner."*).
10. Test cross-tenant isolation (Pharmacy A vs B), PIN lockout abuse/recovery, session switching, multi-tab leakage, and DB-role audit immutability.

## Done checklist
- [ ] Hybrid device-bound PIN switching, lockouts, timeouts, and anti-DoS tests pass.
- [ ] Server-side RBAC (`D05`) and immediate revocation verified (no stale JWT bypass).
- [ ] Cross-tenant isolation verified across DAL, PostgREST, exports, AI, and realtime.
- [ ] DB-role `UPDATE`/`DELETE` restrictions on `audit_logs` and `stock_movements` verified.

## Example
A Pharmacy A employee requests a Pharmacy B batch ID; the server denies access without revealing existence. After 5 wrong PINs on a shared PC, that employee/device locks for 15 minutes and notifies the Owner without locking out other pharmacies.
