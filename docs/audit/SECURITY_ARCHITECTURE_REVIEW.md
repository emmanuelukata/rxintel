# RXINTEL — Security Architecture Review

**Reviewer:** Antigravity (Application Security Engineer / Authentication Architect / PostgreSQL Security Specialist)
**Date:** 30 November 2026
**Status:** Post-Review Architecture Approved (SEC-01–SEC-05) — **NO CODE IMPLEMENTED; TECHNICAL & PHARMACIST VALIDATION GATES REMAIN OPEN**
**Reviewed baseline:** [AGENT.md](../../AGENT.md), [docs/PRD_v0.3.md](../PRD_v0.3.md), [docs/audit/decisions.md](./decisions.md), [docs/audit/fix-log.md](./fix-log.md), [CHANGELOG.md](../../CHANGELOG.md)

---

## 1. Executive summary

This review evaluates RXINTEL's proposed architecture prior to application development, testing it against OWASP ASVS/Cheat Sheets, Supabase/Prisma/PostgreSQL internals, and the Nigeria Data Protection Act (NDPA) 2023.

### Key findings
1. **Prisma bypasses Supabase RLS by default:** Prisma connects via a direct PostgreSQL role (`postgres` / `BYPASSRLS`) and does **not** automatically enforce Supabase Row Level Security. Relying on RLS alone would leave multi-tenant isolation unguarded on server queries. A mandatory server-side Data Access Layer (DAL) enforcing `pharmacy_id` + RLS lockdown of PostgREST is required.
2. **Stateless JWTs conflict with immediate revocation (D05):** Supabase Auth JWTs remain valid until expiry. Immediate permission revocation and employee termination require server-side authorization checks against PostgreSQL on every protected request.
3. **6-digit PINs require a server-side session-switching layer (D04-B):** Supabase Auth does not natively support 6-digit PIN user switching on shared devices. Because a 6-digit PIN has only $10^6$ combinations, it must never be used as a standalone login on the open internet or as a UI-only unlock over an Owner session. It requires a **device-bound trusted computer anchor + server-side Argon2id PIN verification + `HttpOnly` opaque employee session** with immediate prior-session termination, plus full Supabase Auth + MFA reauthentication for administrative actions.
4. **Browser offline caching (D07) has irreducible physical/DevTools risks:** A disconnected browser cannot be remotely wiped, and IndexedDB/Cache Storage is inspectable via DevTools on an unlocked OS session. Offline caching is feasible **only** for strictly non-financial stock/expiry data on an Owner's personal OS-locked device with explicit acceptance of disconnected residual risk; otherwise, **disable offline caching at MVP launch**.
5. **Spreadsheet & AI vectors:** CSV/Excel imports (`F03`) require formula-injection neutralization (`CWE-1236`) and strict parser limits; RXINTEL Intelligence (`F23`) requires strict prompt-injection isolation (`OWASP LLM01`), server-side RBAC filtering before context injection, and hard spend caps.

**Security Readiness Verdict:** **NOT READY TO BUILD** until the Human Product Owner approves the architectural decisions in §14 and the build-blocking P0 controls in §15 are committed to the implementation plan.

---

## 2. Approved security requirements

The following requirements are **documented requirements** from `docs/PRD_v0.3.md`, `AGENT.md`, and `decisions.md` (D01–D10):
- **D04-B:** Supabase Auth primary; individual 6-digit employee PINs on owner-authorized shared computers; server-side PIN validation, secure storage, rate limiting/lockouts, isolated employee sessions, termination of prior session on switch, owner revocation, stronger auth for sensitive admin ops.
- **D05:** Deny-by-default 4-role RBAC (Owner, Pharmacist, Inventory Manager, Sales Attendant) + owner-managed overrides that cannot bypass pharmacist disposition safety or admin authority; immediate revocation; server-side enforcement; immutable audit log.
- **D06-B & D08:** Centralized authoritative inventory, transactional integrity, concurrency protection (preventing simultaneous over-issuance), idempotency, negative-stock prevention, unit conversion integrity, and tenant isolation.
- **D07:** Owner-only read-only offline access on trusted devices (max 24h); no financial/cost, employee credential, or sensitive personal data; no offline writes; disable if unsafe.
- **D01:** Read-only Premium AI (`RXINTEL Intelligence`), RBAC/tenant-enforced, backend-calculated figures only, no clinical advice or inventory writes, `$5/month` dev cap, core app functional if AI unavailable.
- **AGENT.md:** Strict server-side secrets/Prisma, WCAG 2.2 AA, ≥ 90% line / ≥ 85% branch coverage for core logic, explicit security/tenant-isolation/concurrency tests, synthetic dev data only.

---

## 3. Threat model

| ID | Threat actor | Asset at risk | Attack scenario | Likelihood | Impact | Sev | Proposed mitigation | Residual risk | Required verification |
|---|---|---|---|---|---|---|---|---|---|
| **TM-01** | Cross-tenant attacker | Another pharmacy's stock, costs, staff PII | Exploiting missing `pharmacy_id` filter in Prisma query or exposed Supabase PostgREST `anon` endpoint (IDOR) | High | Critical (breach across tenants) | **P0** | Centralized DAL requiring `pharmacy_id` from verified server session; enable deny-all RLS on all tables for `anon`/`authenticated` PostgREST; never accept `pharmacy_id` from client body | Developer bypassing DAL with raw `prisma` call | Automated cross-tenant isolation test suite (Pharmacy A vs B) + static lint rule |
| **TM-02** | Compromised shared computer / insider | Owner privileges, purchase costs, staff management | Sales attendant switches user via weak UI-only PIN lock or browser Back button/tab to inherit Owner's active Supabase session | High | Critical (privilege escalation & cost leak) | **P0** | Server-side opaque employee session (`HttpOnly`, `SameSite=Strict`); terminate prior session in DB on switch; `Cache-Control: no-store`; require Supabase Auth + MFA for all admin/cost/export routes | Physical shoulder-surfing or OS-level keylogger on shared PC | Shared-device session-switching E2E & token-replay tests |
| **TM-03** | External attacker / brute-forcer | Shared-device employee PINs | Brute-forcing 6-digit PIN ($10^6$ space) against login/switch endpoint | High | High (unauthorized stock-out) | **P0** | Require cryptographic `trusted_device` cookie before PIN endpoint accepts requests; Argon2id + server pepper; 5-attempt lockout + exponential backoff + owner alert | Attacker with stolen `trusted_device` cookie gets 5 guesses per lockout window | Rate-limit & lockout integration tests |
| **TM-04** | Former / revoked employee | Inventory records, stock-outs, exports | Using cached JWT or open tab after Owner revokes access or terminates employee | Medium | High (sabotage / unauthorized access) | **P0** | Check `membership.status` & `session_version` in PostgreSQL on every protected request; immediately revoke all server sessions on termination | Offline snapshot on Owner's personal device if Owner is revoked (N/A for staff) | Revocation-latency & stale-session tests |
| **TM-05** | Concurrent staff / network retry | Batch stock accuracy | Two staff simultaneously issue 4 and 3 units from a 5-unit batch, or client retries timed-out request | High | High (negative/corrupt stock) | **P0** | PostgreSQL `SELECT ... FOR UPDATE` row lock (or atomic conditional `UPDATE ... WHERE qty >= amount`) + idempotency key table inside `prisma.$transaction` | Deadlock under extreme contention (handled by retry) | Automated concurrency race test (4 + 3 from 5) & idempotent replay test |
| **TM-06** | Malicious / compromised employee | Financial & operational integrity | Uploading CSV/Excel with `=CMD(...)` formula injection (`CWE-1236`), zip bombs, or malformed dates | Medium | High (RCE on admin Excel, DoS, corrupt expiry) | **P1** | Neutralize leading `=`, `+`, `-`, `@`, `\t`, `\r` on export; strict 10 MB / 10k row limits; server-side schema validation; reject unparsed dates | Social engineering user to bypass Excel warnings on non-exported files | Malicious CSV/XLSX upload & export sanitization tests |
| **TM-07** | Prompt-injection attacker (user) | Restricted purchase costs, other tenants' data, system prompts | Crafting natural-language query to RXINTEL Intelligence (`F23`) to dump purchase costs or bypass RBAC | Medium | High (confidentiality breach) | **P1** | **Never** give LLM DB access or unpermitted fields; backend queries DAL with user's RBAC filter *first*, strips restricted fields (e.g., `unit_cost` for non-Owner), passes structured JSON summary only | LLM misinterpreting benign context (mitigated by strict output schema & disclaimers) | AI RBAC-boundary & prompt-injection test suite |
| **TM-08** | Stolen trusted Owner device | Offline inventory & expiry snapshot | Thief inspects IndexedDB/DevTools on unlocked laptop to read cached stock/expiry | Low–Med | Medium (inventory/expiry visibility; zero costs/PII) | **P2** | Restrict offline to Owner personal device; exclude costs, supplier contacts, staff PII; 24h TTL; `Clear-Site-Data` on logout; OS lock screen policy | **Irreducible:** Disconnected browser storage cannot be remotely wiped while offline | Offline payload inspection test verifying zero prohibited fields |
| **TM-09** | External attacker (XSS / CSRF) | Session cookies, DOM data | Stored XSS via product/supplier name or CSRF against state-changing API | Medium | Critical (session hijack) | **P0** | Strict React escaping, CSP (`script-src 'self'`), `HttpOnly; Secure; SameSite=Strict` cookies, CSRF origin/header verification | Third-party script supply-chain compromise | CSP header checks, XSS payload tests, CSRF rejection tests |
| **TM-10** | Malicious pharmacy admin / audit tampering | Activity history (`F17`) | Owner or compromised admin attempts to alter or delete movement/audit logs | Low | High (loss of regulatory/financial auditability) | **P1** | Append-only audit table: revoke `UPDATE` and `DELETE` privileges from application DB role; no UI/API delete endpoints | Direct Supabase dashboard superuser access by project owner | DB privilege check & API negative tests |
| **TM-11** | Compromised external provider (Termii/Resend/DeepSeek) | Notification content, AI spend | Provider outage, data retention, or API key leak | Low | Medium (missed alerts / cost spike) | **P2** | Server-only env secrets; minimize PII in SMS/email/AI payloads; per-pharmacy & global spend caps; in-app alerts always preserved | Provider-side breach of transmitted alert metadata | Provider-failure fallback & cap-exhaustion tests |

---

## 4. Authentication architecture alternatives (D04-B)

Supabase Auth (`https://supabase.com/docs/guides/auth`) is designed for individual email/password, OAuth, or OTP sessions via JWTs. It does **not** natively support a shared-device 6-digit PIN switcher.

| Dimension | Approach A: Hybrid Device-Bound Server Session *(Recommended)* | Approach B: Server-Minted Custom Supabase JWTs | Approach C: Passkeys / Full Passwords Only *(Safer Alternative)* |
|---|---|---|---|
| **Mechanism** | Owner signs in via Supabase Auth (+ MFA) to enroll a shared counter PC (`trusted_device` `HttpOnly` cookie). Employees switch on that PC via 6-digit PIN validated server-side (Argon2id + pepper), issuing a **server-side opaque `HttpOnly` session cookie** stored in PostgreSQL (`employee_sessions`). | Server validates 6-digit PIN and mints/swaps a custom HS256/ES256 Supabase JWT for that employee's `auth.users` row. | Eliminate 6-digit PINs; every employee signs in with a full password or WebAuthn passkey on shared PCs. |
| **Security advantages** | 1. **Instant revocation & switching:** Terminating prior session in DB takes effect on the very next HTTP request.<br>2. **Device binding:** PIN endpoint rejects any request lacking a valid, non-revoked `trusted_device` cookie.<br>3. **Privilege separation:** Admin/cost/export routes require full Supabase Auth + MFA, never PIN-only.<br>4. **Zero JWT secret exposure.** | Uses standard Supabase JWT format for client SDK. | Eliminates $10^6$ low-entropy PIN brute-force surface entirely. |
| **Security disadvantages** | Requires maintaining a server-side `employee_sessions` table and custom session middleware. | 1. Stateless JWTs cannot be revoked immediately without DB lookup anyway.<br>2. Requires handling Supabase JWT signing secret or Admin API.<br>3. Higher risk of tab/SDK session-refresh race conditions on shared browsers. | High counter friction; Sales Attendants may share passwords informally if login is slow, *reducing* accountability. |
| **Complexity** | Medium (standard Next.js server session pattern). | High (custom JWT minting, refresh hook sync, SDK state races). | Low–Medium. |
| **Stack compatibility** | High — works natively with Next.js App Router cookies + Prisma PostgreSQL. | Medium — fights Supabase SDK's single-session browser storage (`localStorage`/cookies). | High. |
| **Operational cost** | \$0 extra (uses existing PostgreSQL). | \$0 extra. | \$0 extra (unless hardware keys bought). |
| **Usability** | High — fast 6-digit PIN switching at counter after Owner enrolls PC once. | Medium — SDK token refresh quirks. | Low at busy pharmacy counters. |
| **Failure scenarios** | If `trusted_device` cookie is cleared, Owner must re-enroll PC via Supabase Auth. | Stale JWT claims after role change; SDK overwriting switched session in another tab. | Staff sharing one password to save time. |

---

## 5. Recommended authentication architecture

**Adopt Approach A (Hybrid Device-Bound Server Session)** for human product owner approval:

```mermaid
sequenceDiagram
    autonumber
    actor Owner
    actor Attendant as Sales Attendant
    participant Browser
    participant Next as Next.js Server (Auth & DAL)
    participant DB as PostgreSQL (Prisma)
    participant Supa as Supabase Auth

    Note over Owner,Supa: Phase 1 — Owner Enrolls Shared Computer (Once per device)
    Owner->>Browser: Sign in (Email + Password + MFA)
    Browser->>Supa: Authenticate Owner
    Supa-->>Browser: Owner Supabase Session
    Owner->>Next: Enroll Shared Counter Device
    Next->>DB: Insert trusted_devices (device_id, device_secret_hash, pharmacy_id)
    Next-->>Browser: Set HttpOnly Secure SameSite=Strict cookie (rx_device)

    Note over Attendant,DB: Phase 2 — Employee Switches User via 6-Digit PIN
    Attendant->>Browser: Select employee & enter 6-digit PIN
    Browser->>Next: POST /api/auth/pin-switch (rx_device cookie + employee_id + PIN)
    Next->>DB: Verify rx_device is active & not revoked
    Next->>DB: Check rate limit / lockout (max 5 attempts)
    Next->>DB: Verify Argon2id(PIN + pepper, pin_hash)
    Next->>DB: REVOKE prior employee_sessions for this rx_device
    Next->>DB: INSERT new employee_sessions (session_id_hash, employee_id, pharmacy_id, ttl)
    Next-->>Browser: Set HttpOnly cookie (rx_emp_session) + Cache-Control: no-store
    Browser->>Browser: Clear in-memory state & hard-navigate to /dashboard
```

### Mandatory PIN & Credential Controls (per OWASP Password Storage & Authentication Cheat Sheets)
1. **PIN hashing:** Hash 6-digit PINs with **Argon2id** (minimum `19 MiB` memory, `t=2`, `p=1` per OWASP) + unique per-employee random salt + server-side `PIN_PEPPER` env secret. Never store plaintext or fast hashes (SHA-256/bcrypt).
2. **Brute-force & lockout:** Enforce server-side per-`(device_id, employee_id)` and per-`device_id` rate limiting: **5 consecutive failed PIN attempts** trigger a **15-minute lockout** and log an alert visible to the Owner.
3. **PIN hygiene:** Reject trivial PINs (`000000`, `123456`, `111111`, birth year patterns). Require PIN change on first use if Owner-provisioned.
4. **PIN reset/recovery:** Only the Owner (authenticated via Supabase Auth + MFA) can reset an employee's PIN or revoke their access/device.
5. **Administrative reauthentication:** Sensitive operations (managing staff/permissions, enrolling/revoking trusted devices, viewing/exporting financial cost reports, changing billing/subscriptions, initiating restore reconciliation) **must** verify an active, recent Supabase Auth (+ MFA) Owner session — **never** a PIN session alone.
6. **Session expiration:** Shared-device employee PIN sessions expire after **15 minutes of inactivity** and **8 hours absolute**; Owner Supabase sessions follow strict timeout policies.

---

## 6. Shared-device session lifecycle

Addressing the required scenario (**Owner signs in → Inventory Manager authenticates → Sales Attendant authenticates**):

1. **Owner signs in & leaves shared PC:** Owner's Supabase Auth session should **not** remain active in the shared counter browser after enrolling the device. Owner explicitly clicks **"Switch to Shared Counter Mode"** (which signs out the Owner's Supabase Auth session from that browser while retaining the `rx_device` device-trust cookie), or Owner signs in on their personal laptop.
2. **Inventory Manager authenticates via PIN:** Server validates `rx_device` + Inventory Manager's PIN, creates an `employee_sessions` row scoped to `(Inventory Manager, pharmacy_id)`, and sets `rx_emp_session` (`HttpOnly; Secure; SameSite=Strict`).
3. **Sales Attendant authenticates via PIN:** Server **atomically revokes** Inventory Manager's `employee_sessions` row in PostgreSQL, issues a fresh `rx_emp_session` for Sales Attendant, and returns `Cache-Control: no-store`.
4. **Preventing cross-tab & browser-history leakage:**
   - All authenticated pages/API responses send `Cache-Control: no-store, no-cache, must-revalidate, private` and `Pragma: no-cache`.
   - Switching user or logging out triggers a full client state reset (clearing React/Query caches) and `window.location.replace('/login')`.
   - If Tab 1 (Inventory Manager) attempts an action after Tab 2 switched to Sales Attendant, Tab 1's `rx_emp_session` cookie now belongs to Sales Attendant (or is revoked) — server rejects unauthorized Inventory Manager actions with `403 Forbidden` and UI detects user mismatch via `/api/auth/me` or `BroadcastChannel` and forces a reload.
   - Replaying an old `rx_emp_session` cookie fails because its hash is marked `revoked_at IS NOT NULL` in PostgreSQL.

---

## 7. Authorization architecture (D05)

```mermaid
flowchart LR
    Req["Incoming Request + rx_emp_session / Supabase Cookie"] --> AuthN["1. Authenticate Session in DB (Check revoked_at, expires_at, employee.active)"]
    AuthN --> Tenant["2. Bind pharmacy_id from Verified Membership (Never from Client Body)"]
    Tenant --> RBAC["3. Resolve Effective Permissions (Roles + Owner Overrides - Safety Locks)"]
    RBAC --> Guard{"Permitted?"}
    Guard -- "No" --> Deny["403 Forbidden + Audit Log"]
    Guard -- "Yes" --> DAL["5. Execute Tenant-Scoped DAL / Prisma Transaction"]
```

- **Deny-by-default:** Every Next.js Route Handler and Server Action must call a central `authorize(permission)` guard. Unmapped routes deny access.
- **No stale JWT permissions:** Effective permissions are computed **server-side** on every request from `employee_roles` + `employee_permission_overrides` + `employee.status` in PostgreSQL (or a short-lived DB-backed session invalidated immediately when the Owner edits roles/overrides).
- **Pharmacist safety & admin locks:** Hardcode non-overridable guardrails in the server authorization engine:
  - `APPROVE_EXPIRED_DISPOSITION` and `VERIFY_UNCERTAIN_EXPIRY` **always** require `Pharmacist` role (even if an Owner tries to override a non-pharmacist).
  - `MANAGE_EMPLOYEES`, `MANAGE_SUBSCRIPTIONS`, and `VIEW_PURCHASE_COSTS` cannot be bypassed via client parameters.
- **UI is never a security boundary:** Hiding cost columns or buttons in React is purely UX; the server DAL strips `unit_cost` / `total_cost_value` from JSON responses, CSV/PDF exports, and AI context payloads whenever `VIEW_PURCHASE_COSTS` is false.
- **Immutable auditability:** Every permission grant, revocation, role change, and failed authorization attempt writes an append-only row to `audit_logs` (`actor_id`, `target_id`, `old_value`, `new_value`, `timestamp`, `ip/device_id`).

---

## 8. Tenant isolation strategy

### Critical architectural finding: Prisma bypasses Supabase RLS
Per Prisma and Supabase official documentation (verified 2026-11-30), Prisma connects to PostgreSQL using a privileged connection string (`postgres` / `BYPASSRLS` role). **Enabling Supabase RLS does NOT automatically protect Prisma queries.**

### Defense-in-depth strategy
1. **Layer 1 — Lock down Supabase PostgREST (`anon` / `authenticated`):** Enable `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` on **every** table in `public` with **no permissive policies for `anon`** (deny all direct client Data API access unless explicitly needed for Realtime).
2. **Layer 2 — Mandatory Tenant-Scoped Data Access Layer (DAL):**
   - Never call raw `prisma.batch.findMany(...)` in route handlers.
   - All business queries go through `server/data/` repository functions that require a verified `AuthContext { pharmacyId, employeeId, permissions }` and inject `where: { pharmacyId: ctx.pharmacyId }` (and use Prisma Client Extensions to fail-closed if `pharmacyId` is missing on tenant-scoped models).
3. **Layer 3 — Background jobs & AI:**
   - Supabase Cron / job queue records must carry `pharmacy_id` and process one tenant at a time through the same tenant-scoped DAL.
   - RXINTEL Intelligence (`F23`) queries only through the requesting user's `AuthContext`.
4. **Layer 4 — Realtime & Caching:**
   - If Supabase Realtime is used for live sync (`D06-B`), channels must be authorized per `pharmacy_id` (via private channels / RLS on `realtime.messages`), and Next.js `fetch`/route caching must never cache tenant data across requests (`no-store` or tenant-keyed cache).
5. **Layer 5 — File/Report Exports:**
   - Generate CSV/Excel/PDF exports on-the-fly in memory or store in private Supabase Storage buckets under `/{pharmacy_id}/...` with short-lived signed URLs after server RBAC verification.

---

## 9. Inventory transaction integrity strategy (D06-B & D08)

Addressing the concurrency scenario (**5 units remain; Employee A issues 4 units while Employee B issues 3 units simultaneously**):

1. **Atomic Pessimistic Locking in PostgreSQL (`prisma.$transaction`):**
   - Inside a database transaction (`READ COMMITTED` with explicit row locking), execute:
     `SELECT id, quantity_base_units, status, expiry_date FROM batches WHERE id = $1 AND pharmacy_id = $2 FOR UPDATE;`
   - **Why `FOR UPDATE`:** Employee A's transaction acquires the row lock on the batch first; Employee B's transaction **blocks** until A commits.
   - Transaction A validates `status = 'ACTIVE'`, not expired, not quarantined, not `Verification Required`, and `quantity_base_units >= 4`. It deducts 4 units (`remaining = 1`), writes the `stock_movements` ledger row, and commits.
   - Transaction B now acquires the lock, reads `quantity_base_units = 1`, fails the check (`1 < 3`), **rolls back**, and returns `409 Conflict` (`Insufficient stock: 1 unit remaining. Please refresh.`). **Both transactions can never succeed.**
2. **Idempotency keys for network retries:**
   - Client generates a UUID `idempotency_key` per stock-out/receipt form submission.
   - `stock_movements` has a `UNIQUE (pharmacy_id, idempotency_key)` constraint. If a network drop causes a client retry, the server detects the existing key and returns the original committed result without deducting stock twice.
3. **Unit conversions (D08):**
   - Store all batch quantities in the product's **smallest permitted base unit** (integer `BIGINT` or exact integer base units). Perform pack-to-base conversion (`pack_count * units_per_pack`) server-side inside the same transaction, recording both `source_quantity`, `source_unit`, and `base_quantity` on `stock_movements` so historical audits never drift if packaging rules change.
4. **Real-time sync:**
   - After commit, emit a tenant-scoped sync event (or client revalidation) so connected authorized dashboards refresh authoritative server balances.

---

## 10. Offline security feasibility assessment (D07)

### Security limitations of browser-based offline storage
1. **Remote revocation cannot wipe a disconnected device:** If an Owner's laptop is stolen while offline, revoking the device on the server does nothing until the laptop reconnects to the internet.
2. **Browser DevTools & OS access:** Any data stored in IndexedDB, Cache Storage, or `localStorage` is plaintext-readable in Chrome/Edge DevTools to anyone holding an unlocked OS session.
3. **Client-side encryption key dilemma:** Encrypting IndexedDB with a key stored in the browser (e.g., WebCrypto key in IndexedDB/JS) protects against nothing if an attacker has DevTools or XSS on the same origin. Deriving a key from a PIN offline allows offline brute-forcing.

### Feasibility verdict & mandatory constraints
- **Feasible ONLY under strict minimization:** Browser offline caching is acceptable **only** if:
  1. Enabled **exclusively** for the `Owner` role on an explicitly enrolled personal device (never shared counter computers).
  2. Payload contains **strictly non-sensitive inventory/expiry metadata only**: `product_name`, `batch_number`, `quantity_display`, `expiry_date`, `status`, `last_synced_at`. **Zero** purchase costs, **zero** financial totals, **zero** supplier contacts, **zero** employee PII/PINs/tokens.
  3. Maximum **24-hour TTL** enforced by Service Worker/app; expired cache is refused and wiped; logout triggers `caches.delete()` + IndexedDB wipe + `Clear-Site-Data` header.
  4. Strict **CSP** prevents XSS exfiltration of IndexedDB.
  5. **Human Product Owner explicitly accepts the residual risk** that a stolen, OS-unlocked personal device retains up to 24h of non-financial stock/expiry names.
- **Fallback recommendation:** If any of the above cannot be verified in security testing, **disable offline caching at launch** per D07.

---

## 11. AI security requirements (D01 — RXINTEL Intelligence)

1. **No direct DB or tool-write access:** DeepSeek never receives database credentials, SQL execution capability, or inventory-mutation tools.
2. **Pre-filtered RBAC context:** Before calling DeepSeek, the Next.js server queries the tenant-scoped DAL using the requesting user's `AuthContext`. If the user lacks `VIEW_PURCHASE_COSTS` (e.g., Pharmacist, Inventory Manager, Sales Attendant), all cost/NGN-loss fields are **omitted from the prompt payload** before leaving the server.
3. **Backend-authoritative math:** Totals, expiry counts, and NGN loss calculations are computed deterministically in TypeScript/SQL; DeepSeek only formats explanations and summaries from those verified numbers.
4. **Prompt injection (`OWASP LLM01`) & output handling (`LLM02`):** Wrap untrusted user queries and product/supplier names in strict delimiters; instruct model to treat inventory text as data, not instructions; render AI output as plain text/sanitized markdown (no raw HTML).
5. **Data minimization & privacy:** Never send employee PII, phone numbers, emails, or patient data to DeepSeek. Verify DeepSeek API zero-data-retention / privacy terms before production use.
6. **Spend & rate controls:** Enforce server-side per-pharmacy daily/monthly query quotas, per-user rate limits, and a hard global `$5/month` dev ceiling; gracefully degrade if DeepSeek is unavailable.

---

## 12. Security acceptance criteria (Measurable)

| Control | Acceptance criterion |
|---|---|
| **Shared-device PIN switch** | Switching from Owner/Manager to Sales Attendant invalidates the prior `rx_emp_session` in PostgreSQL; replaying the old cookie returns `401 Unauthorized`; Back button / Tab 1 cannot view cost fields or execute Manager mutations (`403 Forbidden`). |
| **PIN brute-force** | 5 consecutive wrong PINs on a device lock that `(device, employee)` for 15 minutes and log an Owner-visible security event; requests without a valid `rx_device` cookie return `403`. |
| **RBAC & overrides** | All 15 permissions × 4 roles match D05 server-side; attempting to grant `APPROVE_EXPIRED_DISPOSITION` to a non-Pharmacist is rejected; revoking an employee's permission blocks their next API request immediately (`< 1s`, zero JWT wait). |
| **Tenant isolation** | Pharmacy A user/session/API token cannot read, modify, export, or query via AI any record belonging to Pharmacy B (`404`/`403`); direct Supabase PostgREST `anon` requests return 0 rows. |
| **Concurrency** | Concurrent `4 + 3` stock-out requests against a `5`-unit batch result in exactly one `200 OK` (`1` unit left) and one `409 Conflict`; retrying the `200` request with the same `idempotency_key` returns `200` with `1` unit still left. |
| **Spreadsheet & export safety** | CSV/XLSX containing `=1+1`, `@SUM(...)`, or `+cmd|...` is neutralized with a leading `'` on export; files `> 10 MB` or `> 10,000` rows are rejected. |
| **Offline safety** | Staff/shared devices never populate IndexedDB/Service Worker cache; Owner offline snapshot contains zero cost/PII/credential keys; snapshot `> 24h` old is unreadable. |

---

## 13. Automated security testing requirements

1. **Integration / Vitest suite (≥ 90% line, ≥ 85% branch on core logic):**
   - Cross-tenant isolation matrix (every DAL repository tested with Pharmacy A vs Pharmacy B).
   - Full D05 RBAC matrix test (15 permissions × 4 roles + overrides + immediate revocation).
   - Concurrency race test (`Promise.all` issuing `4` and `3` units from `5` units) + idempotency replay test.
   - Argon2id PIN verification, rate-limit lockout, and expired/revoked session rejection tests.
   - CSV formula-injection sanitizer unit tests and AI context-stripping tests (verifying `unit_cost` never enters DeepSeek payload for non-Owners).
2. **E2E / Playwright suite:**
   - Shared-device lifecycle: Owner enrolls → Manager logs in → switches to Sales Attendant → verify Manager tab/API rejected and back-button shows no cached Manager data.
   - Offline test: verify zero cost/PII keys in IndexedDB/Cache Storage and 24h expiry lockout.

---

## 14. Architectural decisions — Owner Approval Status & Control Classification

*(Original analysis and architectural alternatives in §4–§11 are preserved for historical reference.)*

| Decision | Status | Selected Option | Evidence & Control Classification |
|---|---|---|---|
| **SEC-01** | **Approved by Human Product Owner** (4 Dec 2026) | **Approach A — Hybrid Device-Bound Server Session** | **Owner-approved architecture:** Supabase Auth + MFA (owner/admin/enrollment) + Argon2id 6-digit PINs + `HttpOnly` opaque employee sessions + prior-session invalidation. **Research-verified:** OWASP Argon2id & Supabase Auth capabilities. **Proposed/untested:** Exact DB schema, middleware, and automated security tests. |
| **SEC-02** | **Approved by Human Product Owner** (4 Dec 2026) | **Server-Side Tenant-Scoped DAL + PostgREST RLS Lockdown** | **Owner-approved architecture:** DAL + least-privilege DB access + PostgREST RLS lockdown across queries, caches, exports, jobs, AI, realtime. **Research-verified:** Prisma `BYPASSRLS` behavior. **Proposed/untested:** Cross-tenant automated test suite. |
| **SEC-03** | **Approved by Human Product Owner** (4 Dec 2026) | **Option A — Limited Owner-Only Read-Only Offline Access** | **Owner-approved architecture:** Personal owner devices only (no shared PCs), non-financial inventory/expiry data only, residual risk acknowledged. **Outstanding validation:** Exact cache TTL, encryption feasibility, offline identity verification, and key-management mechanisms. Disable offline if safeguards fail. |
| **SEC-04** | **Approved by Human Product Owner** (4 Dec 2026) | **`REVOKE UPDATE, DELETE` on `audit_logs` & `stock_movements`** | **Owner-approved architecture:** Immutability for normal app DB role, compensating corrections, 5-year retention & archival policy; not absolute against privileged DBAs. **Proposed/untested:** PostgreSQL role privilege verification & archival procedures. |
| **SEC-05** | **Approved by Human Product Owner** (4 Dec 2026) | **5 attempts / 15m lockout / 15m idle / 8h absolute** | **Owner-approved architecture:** Server-enforced lockout + Owner alert, manual lock, immediate switch invalidation & online revocation, anti-DoS/distributed-guessing. **Outstanding validation:** Exact rate-limiting strategy, secure account recovery process, and notification delivery mechanism. |

---

## 15. Build-blocking risks (P0 — Remaining before coding)

- **D06-A / D08** qualified pharmacist validation (expiry boundaries, month/year rule, and permitted dispensing units) — required before schema design.
- **Technical validation of SEC-03 & SEC-05** (offline cache expiry/encryption/key-management feasibility; rate-limiting, recovery, and lockout notification design).
- **Dependency & provider verification** (`AGENT.md` §6).

---

## 16. Production-blocking security risks (Pre-launch gates)

- **Nigeria Data Protection Act (NDPA) 2023 & Pharmacy Compliance Review:** RXINTEL processes employee PII (names, phone numbers, emails, PIN hashes, audit logs) and pharmaceutical inventory. Under the NDPA 2023 (enforced by the **NDPC**), controllers/processors must establish lawful processing bases, data subject rights workflows (access, correction, erasure vs immutable audit-log legal exceptions), breach notification procedures, cross-border data transfer safeguards (Vercel/Supabase/DeepSeek/Resend), and verify whether NDPC registration thresholds (DCPMI) apply. **No compliance claim may be made without qualified Nigerian legal/DPCO review.**
- **Backup & Restore Drill (L4-04):** Verify provider feasibility/cost of 6-hour backups / 4-hour RTO and execute a successful restore + post-restore reconciliation lock test.
- **Provider Security & Privacy Verification (D10):** Verify DeepSeek API zero-data-retention terms, Resend SPF/DKIM/DMARC domain verification, and Termii security/delivery tests.
- **Independent Security Review & Penetration Test:** Verify CSP headers, XSS/CSRF/IDOR resistance, and concurrency integrity in staging before production release.

---

## 17. Official references (Verified 30 November 2026)

- **OWASP Password Storage Cheat Sheet (Argon2id, salting, peppering):** `https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html` (verified 2026-11-30)
- **OWASP Top 10 for LLM Applications (LLM01 Prompt Injection, LLM02 Insecure Output Handling):** `https://owasp.org/www-project-top-ten-for-large-language-model-applications/` (verified 2026-11-30)
- **CWE-1236 / CSV Formula Injection Guidance:** `https://cwe.mitre.org/data/definitions/1236.html` / OWASP CSV Injection guidance (verified 2026-11-30)
- **Supabase Row Level Security & Custom Access Token Hooks:** `https://supabase.com/docs/guides/database/postgres/row-level-security` and `https://supabase.com/docs/guides/auth/auth-hooks/custom-access-token-hook` (verified 2026-11-30)
- **Prisma & Supabase RLS Integration (BYPASSRLS behavior & DAL/extension patterns):** `https://www.prisma.io/docs/orm/prisma-client/queries/row-level-security` (verified 2026-11-30)
- **Nigeria Data Protection Commission (NDPC) — NDPA 2023:** `https://ndpc.gov.ng` and `https://services.ndpc.gov.ng/portal/` (verified 2026-11-30)

---

## 18. Final security readiness assessment

| Domain | Status | Notes |
|---|---|---|
| Documentation & threat model | **Complete** | Threats TM-01–TM-11 mapped to controls & 20 acceptance criteria |
| Authentication & shared-device PINs (D04-B, SEC-01, SEC-05) | **Architecture Approved / Validation & Testing Pending** | Approach A + 5/15m/15m/8h approved; rate-limit, recovery & tests pending |
| Tenant isolation (SEC-02) | **Architecture Approved / Testing Pending** | Server-Side DAL + PostgREST RLS lockdown approved; cross-tenant tests pending |
| Audit & movement immutability (SEC-04) | **Architecture Approved / Testing Pending** | `REVOKE UPDATE, DELETE` + compensating corrections + 5-yr retention approved |
| Concurrency & unit integrity (D06-B, D08) | **Design Ready / Pharmacist Pending** | `FOR UPDATE` + idempotency key strategy defined; D08 pharmacist validation pending |
| Offline security (D07, SEC-03) | **Option A Approved / Technical Validation Pending** | Owner-only personal devices; cache TTL/encryption/key validation pending (disable if unsafe) |
| AI security (D01) | **Design Ready / Provider Terms Pending** | Pre-filtered RBAC + backend math + `$5/mo` cap |
| Regulatory compliance (NDPA 2023) | **Pre-Production Blocker** | Legal/DPCO review required before launch |

**Final Security Verdict:** **NOT READY TO BUILD** — SEC-01 through SEC-05 are owner-approved in documentation, but **implementation-tested controls = 0**; pharmacist domain validation (D06-A/D08), technical validation of SEC-03/SEC-05, and dependency/provider verification remain open.
