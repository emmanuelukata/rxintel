# RXINTEL --- Product Requirements Document

**Version:** 0.3 | **Date:** 4 December 2026 (updated with SEC-01–SEC-05) | **Owner:** Human Product Owner (D02)
**Status:** NOT READY TO BUILD — documentation consolidated; P0 technical, security, pharmacist, and commercial validation gates remain open
**Launch market:** Nigeria | **Launch platform:** Desktop-first web application
**Authoritative technical & agent policy:** See [AGENT.md](../AGENT.md) for approved technical architecture, development standards, testing, security enforcement, and implementation workflow.

**Reading convention:** Requirements confirmed by [idea.md](./idea.md), discovery answers, [decisions.md](./audit/decisions.md), or post-audit owner decisions (D01–D10) are stated as confirmed product direction. Proposed details, targets, or rules not yet validated or approved by the owner/pharmacist are marked **\[ASSUMPTION Axx\]**, **\[PENDING OWNER APPROVAL\]**, or **\[VALIDATION REQUIRED\]** and registered in Layer Five. Feature table priorities and proposed done-when conditions remain subject to acceptance testing. No source code or database schema is included.

---

## Revision history

Previous versions: 0.1, 0.2 (preserved at [PRD_v0.2.md](./PRD_v0.2.md) as historical documentation).

| ID / Decision | Reference | Change / Decision Summary | Reason | Status |
|---|---|---|---|---|
| L1-01 – L1-04 | PRD v0.2 Layer 1 | Zero-baseline loss rule; onboarding timer including corrections/abandonment; separate generation vs delivery reporting; problem validation hypothesis. | Metric integrity & evidence discipline | Documentation corrected (L1-04 validation pending) |
| L2-01 – L2-04 | PRD v0.2 Layer 2 | Single-location workspace isolation; shared-device session isolation; read-only threshold view for unauthorized staff; physical segregation & confirmation for expired stock. | Operational safety & multi-user accountability | Documentation corrected (L2-01/L2-04 validation pending) |
| L3-01 – L3-04 | PRD v0.2 Layer 3 | Freemium boundaries; explicit partial-import confirmation & rejected-row recovery; deny-by-default RBAC; expiry precision preservation. | Commercial clarity, data integrity & safety | Superseded/refined by D01, D03, D05, D06-A, D09 |
| L4-01 – L4-04 | PRD v0.2 Layer 4 | Monthly operating cost cap & 80% warning; 360 px read-only mobile scope & keyboard accessibility; owner-only offline cache; phased backup & post-restore reconciliation lock. | Cost control, accessibility, offline privacy & recovery | Documentation corrected (provider/security/pharmacist validation pending) |
| L5-01 – L5-04 | PRD v0.2 Layer 5 | Accountable owner gate; quota exceptions preserving corrections/write-offs; concurrent stock integrity & idempotent replay; base stock units & pack conversion. | Governance & inventory integrity | Refined by D02, D06-B, D08 |
| R5-S1 – R5-S3 | fix-log.md R5 | Pricing & exact quotas deferred; Nigerian regulatory/privacy compliance research required before launch; customer support offered without SLA. | Commercial & legal realism | Deferred / Pending research / Accepted |
| **D01** | Post-audit D01 | Approved **RXINTEL Intelligence** (AI inventory assistant) as a **premium MVP feature** at initial public launch, built after core inventory; read-only, DeepSeek initial provider, $5/mo dev ceiling. | Resolve AI scope contradiction (F03/C02) | Approved direction — model, privacy, quotas & accuracy validation pending |
| **D02** | Post-audit D02 | Confirmed **Human Product Owner** as sole final product approval authority; AI acts as adviser; Antigravity as implementation agent; qualified pharmacists validate domain rules. | Resolve ownership gap (A01/L5-01) | Approved |
| **D03** | Post-audit D03 | Approved **Barcode scanning** as a **premium MVP feature** at initial public launch, supporting USB/2D/GS1 DataMatrix, internal catalogue, manual fallback, and stock-out workflows. | Resolve barcode scope gap (F06/C06) | Approved direction — hardware & packaging validation pending |
| **D04-A** | Post-audit D04-A | Approved **Direct stock-out recording** for authorized sales attendants and staff using FEFO recommendations (POS/payment remains excluded). | Enable daily stock-out tracking without POS | Approved direction |
| **D04-B** | Post-audit D04-B | Approved **Supabase Auth** as primary auth plus **individual 6-digit employee PINs** on owner-authorized shared pharmacy computers with full session switching. | Resolve shared-device auth ambiguity (F11/C11) | Approved direction — security validation pending |
| **D05** | Post-audit D05 | Approved **4-role deny-by-default RBAC matrix** (Owner, Pharmacist, Inventory Manager, Sales Attendant) with owner-managed overrides that cannot bypass pharmacist/admin safety gates. | Complete permission matrix (L3-03) | Approved |
| **D06-A** | Post-audit D06-A | Defined **Expiry date interpretation** (complete date; month/year valid through final day of month pending pharmacist validation; year-only/missing/ambiguous flagged for review). | Resolve expiry interpretation (L3-04) | Approved direction — pharmacist validation pending |
| **D06-B** | Post-audit D06-B | Formalized **Centralized real-time inventory synchronization**, server-authoritative balances, concurrency protection, and idempotency. | Prevent stock drift & double-deduction | Approved direction — timing targets proposed |
| **D07** | Post-audit D07 | Confirmed **Owner-only read-only offline access** on authorized trusted devices (no financial/sensitive employee data, no offline writes, manual outage fallback + reconciliation). | Resolve offline privacy & revocation risk | Approved direction — security validation pending |
| **D08** | Post-audit D08 | Approved **Flexible stock units and conversion** (bulk incoming, smallest permitted internal unit, automatic cost/quantity allocation, historical preservation). | Support real pharmacy packaging | Approved direction — pharmacist validation pending |
| **D09** | Post-audit D09 | Approved **Free vs Premium feature distribution table** (16 categories mapped; SMS/Advanced reports/Barcode/AI are Premium-only; exact prices & quotas deferred). | Complete entitlement matrix (F07/C07) | Approved |
| **D10** | Post-audit D10 | Confirmed **Service providers and cost controls** (Vercel, Supabase, Resend, Termii, DeepSeek, local Windows PostgreSQL/pgAdmin); free tiers where permitted; explicit spend approval. | Align provider & budget governance | Approved direction — quotes & limits pending |
| **SEC-01** | Security Review SEC-01 | Approved **Approach A: Hybrid Device-Bound Server Session** (Supabase Auth + MFA for Owner/admin/enrollment; server-side `HttpOnly` opaque employee sessions + Argon2id 6-digit PINs on shared PCs; no PIN-only UI lock). | Reduce counter friction safely while preventing privilege inheritance | Approved — implementation security testing pending |
| **SEC-02** | Security Review SEC-02 | Approved **Server-Side Tenant-Scoped DAL + PostgREST RLS Lockdown** across all queries, caches, exports, jobs, AI, and realtime. | Prevent cross-tenant leaks given Prisma `BYPASSRLS` | Approved — cross-tenant tests pending |
| **SEC-03** | Security Review SEC-03 | Approved **Option A: Retain limited Owner-only read-only offline access** on personal devices (exclude shared PCs & financial/PII data; owner acknowledges disconnected residual risk). | Preserve owner visibility safely; disable if safeguards fail | Approved — cache expiry/encryption/key validation pending |
| **SEC-04** | Security Review SEC-04 | Approved **Audit log & stock movement immutability** (`REVOKE UPDATE, DELETE` for normal app DB role on `audit_logs` and `stock_movements`; compensating corrections; 5-year retention). | Prevent silent historical tampering | Approved — DB privilege & archival tests pending |
| **SEC-05** | Security Review SEC-05 | Approved **PIN lockout & session timeouts** (5 failed PINs → 15m lockout + Owner alert; 15m idle / 8h absolute shared-device session; manual lock; immediate switch invalidation & online revocation). | Bound PIN guessing and stale shared sessions | Approved — rate-limit, recovery & notification validation pending |

---

# Layer One --- What is this app?

## 1. Product definition

RXINTEL is a desktop-first freemium inventory and expiry management web application for Nigerian pharmacies. It helps pharmacy owners, pharmacists, inventory managers, and sales attendants monitor stock across batches, manage suppliers, record incoming and outgoing stock, track expiry dates, receive timely alerts, and download operational reports. It replaces manual stock tracking with a secure, centralized digital workflow. The initial release is a focused MVP; full sales/POS checkout remains deferred.

## 2. Problem

The original idea note identifies manual stock tracking as a suspected cause of missed expiry dates and financial losses; prevalence and impact require validation with representative Nigerian pharmacies (L1-04). RXINTEL addresses this by making batch-level stock, expiry risk, and financial exposure accessible and actionable. Secure authentication, strict tenant isolation, and protection of stock, alert, and private user information are essential.

## 3. Goals and success metrics

All numerical targets below are **\[ASSUMPTION A02\]**. They are proposed pilot targets, not existing performance claims. Establish a baseline before rollout and compare equivalent periods and pharmacies.

| Goal | Proposed target | Measurement |
|---|---|---|
| Reduce expiry-related loss | 25% reduction within 90 days | Report absolute NGN loss and loss per NGN of stock received; calculate percentage change only for nonzero comparable baselines (zero baseline displays N/A, not 100% improvement) (L1-01). Report stock-volume changes alongside result. |
| Reduce administrative work | 50% less time tracking stock | Median weekly inventory administration minutes before versus after adoption, using comparable tasks. |
| Simplify onboarding | 80% of pilot pharmacies complete first valid import within 15 minutes | Measure elapsed time from onboarding start including corrections; report spreadsheet preparation separately and count abandoned sessions as failures (L1-02). |
| Improve expiry visibility | 95% of eligible expiry alerts generated within 24 hours of threshold crossing | Report generation latency and channel delivery outcomes separately; record overdue generation events and unknown delivery outcomes (unconfirmed SMS is never counted as delivered) (L1-03). |
| Encourage adoption | 70% of onboarded pilot pharmacies active in week four | Pharmacies completing an inventory or expiry-management action in week four / onboarded pharmacies eligible for four-week measurement. |

Review metrics weekly during a proposed 90-day pilot (A02). Loss reduction is an outcome to validate, not a guarantee. Financial reporting requires reliable purchase-cost and write-off inputs.

---

# Layer Two --- Who is it for?

## 1. Target users

1. **Owner / Administrator** — oversees purchasing, staff, financial exposure, subscriptions, and compliance across the pharmacy.
2. **Pharmacist** — reviews expiry risks, validates uncertain expiry dates, quarantines medications, approves expired stock disposition, and records stock-outs.
3. **Inventory Manager / Inventory Officer** — registers products, defines unit conversions, imports spreadsheets, records incoming stock and authorized corrections, and records stock-outs.
4. **Sales Attendant** — records outgoing stock (direct stock-out) using FEFO guidance on authorized devices without payment/POS processing.

**Pilot & workspace boundary:** Pilot targets a single pharmacy location per workspace across small, medium, and large Nigerian pharmacies (L2-01). An owner with multiple locations manages each location as an isolated workspace (owner phone/email may receive location-identified alerts without centralized multi-branch orchestration). Centralized multi-branch management remains later scope.

## 2. Personas

The following fictional profiles, device preferences, data budgets, and specific frustrations are **\[ASSUMPTION A03\]** and require user interviews.

| Persona | Role & goal | Device | Data budget | Frustration |
|---|---|---|---|---|
| **Ada** — Independent Pharmacy Owner | Oversees purchasing, losses, and staff; wants visibility without constant checking | Windows laptop | 5 GB/month | Cannot easily quantify losses from handwritten records |
| **Musa** — Pharmacist | Reviews expiry risks during daily operations; quarantines/disposes expired stock safely | Shared desktop | 3 GB/month | Searching paper records interrupts work and risks issuing expired stock |
| **Chidinma** — Inventory Manager | Receives supplier stock, configures pack conversions, and reconciles batch quantities | Desktop with occasional laptop access | 10 GB/month | Re-entering spreadsheets and reconciling inconsistent pack/batch records |
| **Tunde** — Sales Attendant | Issues stock quickly to customers using FEFO guidance on a shared counter desktop | Shared counter desktop | Pharmacy Wi-Fi / 2 GB/month | Unsure which batch expires soonest; manual stock-out logs get lost |

## 3. User journeys

**\[ASSUMPTION A04\]** Illustrative journeys; validate with actual users.

### Journey A — Inventory manager onboarding & monitoring

| Stage | Action | Emotion / frustration | Product opportunity |
|---|---|---|---|
| Discover | Notices stock close to expiry | Worried about loss | Explain expiry visibility clearly |
| Onboard | Creates account (or accepts invite) and uploads CSV/Excel | Hopeful but anxious about formatting | Provide template, column mapping, preview, and clear row validation |
| Organize | Resolves rejected rows, sets base units/conversions, checks batches | Frustrated by inconsistent records | Recover rejected rows without losing valid work; enforce explicit conversions |
| Monitor | Views expiry monitor (read-only if unpermitted to edit thresholds) | Relieved to have a prioritized view | Show threshold, batch, quantity, and expiry status |
| Act | Records incoming receipt or authorized correction | Confident when quantities reconcile | Show confirmation, updated balances, and audit history |
| Review | Owner downloads expiry and loss report | More in control; concerned about missing costs | Flag missing cost data and distinguish actual write-offs from value at risk |

### Journey B — Shared-device staff session & direct stock-out (D04-A, D04-B, L2-02)

1. Pharmacy computer has an owner-authorized shared-device context under Supabase Auth.
2. Sales attendant (**Tunde**) enters his individual 6-digit PIN; server validates PIN and starts Tunde's own authenticated session (terminating any prior employee session so Tunde cannot see prior user data or inherit higher privileges).
3. Tunde searches for a product or scans its barcode (Premium), views eligible available batches, and sees the **FEFO recommendation** (nearest valid expiry date).
4. Expired or quarantined batches are blocked from ordinary stock-out selection.
5. Tunde confirms the actual physical batch issued, enters outgoing quantity and permitted unit, and submits.
6. Centralized inventory updates immediately across authorized users/devices; Tunde signs out or switches user cleanly.

### Journey C — Physical expiry handling (L2-04)

1. System flags expired batch and blocks it from ordinary stock-out issuance.
2. Pharmacist (**Musa**) identifies the affected batch in the Expiry Monitor, physically segregates/quarantines the stock in the pharmacy, and marks it quarantined in RXINTEL.
3. After approved physical disposal/return, Musa confirms actual quantity removed (`Confirm removal`, not `Delete`), recording batch, quantity, purchase cost, expiry date, removal timestamp, and actor.
4. Active dashboard clears the removed batch while retaining full historical audit and appraisal records.

## 4. User flow — First inventory import and expiry review (steps only)

**\[ASSUMPTION A04\]**
1. Open RXINTEL and sign in or register as Owner.
2. Open Inventory and select Import.
3. Download the template or select a CSV/Excel file.
4. Map columns, select explicit date format, and validate rows.
5. Choose to correct invalid rows in-app/via download or explicitly confirm partial import of valid rows only.
6. View import summary (committed vs rejected counts) and open Inventory.
7. Open Expiry settings and save positive day thresholds (Owner, or explicitly permitted staff).
8. Open Expiry monitor, inspect affected batches, and quarantine/confirm removal if expired.
9. Open Reports (Owner or explicitly granted staff) and download the selected report.

---

# Layer Three --- What are we building?

## 1. Scope

**Included (confirmed):**
- Desktop-first web application for Nigerian pharmacies (single-location isolated workspace per pharmacy).
- Secure account access (Supabase Auth) + individual 6-digit employee PINs on owner-authorized shared computers (D04-B).
- Role-based access control with 4 default roles and owner-managed permission overrides (D05).
- CSV/Excel bulk inventory upload with partial-import confirmation and rejected-row recovery (L3-02).
- Inventory, batch, and supplier management with flexible stock units and verified conversions (D08).
- Direct incoming stock, authorized corrections, and direct outgoing stock-out recording using FEFO guidance (D04-A).
- Centralized real-time inventory synchronization with transactional concurrency protection and idempotency (D06-B).
- Customizable expiry thresholds; in-app, email, and (Premium) SMS alerts; physical expiry quarantine and removal confirmation.
- Downloadable inventory, expiry, and financial-loss reports.
- Limited owner-only read-only offline access on authorized trusted devices (D07).
- Freemium access with approved Free vs Premium feature distribution (D09).
- **Premium MVP features at initial public launch:**
  - **Barcode scanning** (USB/2D/GS1 DataMatrix, internal catalogue, manual fallback, stock-out support) (D03).
  - **RXINTEL Intelligence** (read-only AI inventory assistant, DeepSeek initial provider, $5/mo dev ceiling, built after core inventory) (D01).

**Excluded (confirmed):**
- Full Sales and POS checkout / payment processing (F20 — future release requiring separate PRD).
- Centralized multi-branch chain orchestration (F21 — later scope).
- Clinical advice, diagnosis, medication prescribing, or patient/prescription records.
- Advanced predictive analytics (deferred per D01).
- Native mobile or desktop apps at launch; offline writes/stock-outs in MVP (D07).
- Paid external pharmaceutical barcode catalogues without explicit owner approval (D03).

## 2. Feature requirements and acceptance criteria

Must have = MVP launch gate; Should have = desirable without blocking launch; Later = outside MVP. Test every criterion with representative authorized and unauthorized roles, including revoked sessions and cross-workspace isolation.

| ID / Feature | Plain description | Priority | Done when (Acceptance criteria) |
|---|---|---|---|
| **F01 Account access** | Register owner, sign in via Supabase Auth, recover access, sign out, manually lock, and switch via 6-digit PIN on authorized shared counter computers (D04-B, SEC-01, SEC-05) | Must have | Valid users authenticate; invalid credentials reject without exposing account existence; recovery, logout, and manual session locking work. On shared devices, server validates 6-digit PIN (Argon2id + device binding), immediately invalidates prior employee session, enforces 5-attempt / 15-min lockout with Owner notification, enforces 15-min idle & 8h absolute timeouts, and never inherits Owner privileges. Admin/sensitive ops require Supabase Auth + MFA. |
| **F02 Workspace & permissions** | Owner invites staff, assigns roles (Owner, Pharmacist, Inventory Manager, Sales Attendant), and grants/revokes overrides (D05, SEC-02) | Must have | Deny-by-default server-side enforcement via Tenant-Scoped DAL matches the D05 permission matrix. Owner can assign multiple roles and toggle permitted overrides for Pharmacists/Inventory Managers without bypassing pharmacist disposition gates or admin authority. Online revocation takes effect immediately on the next protected request; cross-workspace data is inaccessible. |
| **F03 Bulk import** | Import CSV and Excel inventory with template, column mapping, explicit date format, unit validation, and partial-import recovery (L3-02) | Must have | Preview shows valid and rejected counts; user must explicitly confirm partial import or correct rows; rejected rows are downloadable/recoverable and persistently flagged; retries after uncertain commit are idempotent and never duplicate stock. |
| **F04 Inventory & units** | Search, filter, register products, and configure approved base stock units and pack conversions (D08) | Must have | Each product uses one smallest permitted base stock unit; Inventory Managers define verified conversions (e.g., 50 boxes × 4 units = 200 units); invalid/unknown conversions are rejected; historical transactions remain accurate if packaging changes; missing cost/supplier does not block expiry tracking. |
| **F05 Batch management** | Track quantities, purchase cost, and expiry per batch with D06-A expiry precision | Must have | Multiple batches of one product remain distinct; product totals equal sum of batch totals. Complete dates and month/year dates (proposed: valid through final day of month, pending pharmacist validation) preserve original printed precision; year-only/missing/uncertain dates are flagged `Verification Required` and blocked from ordinary stock-out until pharmacist-verified. |
| **F06 Stock movement & direct stock-out** | Record incoming stock, direct outgoing stock-outs (FEFO-guided), authorized compensating corrections, quarantine, and confirmed expiry removals (D04-A, L2-04, D06-B, SEC-04) | Must have | Authorized staff record incoming/compensating corrections (Owner/Inventory Manager) and direct stock-outs (all 4 roles) with batch confirmation, quantity, unit, actor, reason, and timestamp. FEFO recommends nearest valid expiry batch; expired/quarantined/unverified batches are blocked from ordinary stock-out. Transactional concurrency prevents negative stock and double-deduction; idempotent retries return original outcome. Original `stock_movements` are immutable (no UI/app-role edits or deletions). Quarantine and `Confirm removal` require Pharmacist authorization. No POS/payment checkout. |
| **F07 Supplier management** | Maintain supplier directory and associate receipts/batches | Must have | Users can add, edit, search, and associate suppliers; archiving a supplier preserves historical batch/movement references. |
| **F08 Expiry thresholds** | Configure positive day warning intervals | Must have | Owner (or explicitly permitted staff) saves positive day thresholds; affected batches re-evaluate without duplicate alerts; unauthorized staff see settings read-only. |
| **F09 Expiry monitor** | View expired, quarantined, verification-required, and upcoming-expiry batches | Must have | Filter by status, date, and product; displays batch, quantity, and expiry; status cues do not rely on colour alone. |
| **F10 In-app alerts** | Show expiry and low-stock warnings inside RXINTEL | Must have | Eligible batches generate visible alerts; repeated evaluation does not duplicate alerts; users can mark alerts read; in-app alerts remain active even if external quotas or plan limits are reached. |
| **F11 Email alerts** | Send expiry notifications via Resend to configured verified recipients | Must have | Alerts reach verified addresses; generation vs delivery outcomes tracked separately; bounded retries; respects free/premium quotas and budget cap. |
| **F12 SMS alerts** | Send expiry notifications via Termii (Premium only per D09) | Must have | Premium workspaces send alerts to verified Nigerian numbers; unconfirmed sends are never marked delivered; quota exhaustion and failures are visible and fall back to in-app/email. |
| **F13 Dashboard** | Summarize stock, expiry risk, and authorized financial exposure | Must have | Counts match centralized authoritative balances; loading, empty, and error states present; purchase cost figures hidden from roles without cost permission (D05). |
| **F14 Reports** | View and download inventory, expired/expiring, and financial-loss reports (CSV) | Must have | Date-filtered reports match source records; restricted to Owner or explicitly granted staff (D05); actual write-offs separated from value at risk; missing costs flagged, not treated as zero. |
| **F15 Limited offline access** | Owner-only read-only cached snapshot on authorized personal devices (D07, SEC-03) | Must have | Only Owners on explicitly enrolled personal trusted devices (excluding shared counter PCs) may view previously loaded non-financial inventory/expiry snapshot; zero purchase costs, financial reports, employee credentials, or sensitive personal data cached; zero offline mutations permitted (staff use manual outage logs + post-reconnect reconciliation); displays offline status, last sync time, and stale-data warning; enforces approved cache expiry and deletion controls; disabled if required security safeguards cannot be demonstrated. |
| **F16 Freemium access** | Enforce Free vs Premium entitlements, quotas, and safety exceptions (D09, L5-02) | Must have | Tier entitlements match D09 matrix; hitting capacity limits blocks new capacity-consuming records only while preserving authorized corrections, expiry write-offs, existing records, and in-app expiry warnings. Exact pricing/quotas pending commercial approval. |
| **F17 Activity history** | Immutable audit log of sensitive inventory, permission, security, verification, and restore events (SEC-04) | Must have | Authorized owner can inspect actor, action, timestamp, reason, and affected records; normal application DB role cannot `UPDATE` or `DELETE` `audit_logs` or `stock_movements`; silent historical edits blocked; 5-year retention and separately controlled archival policy preserved. |
| **F18 Low-stock warnings** | Flag quantities below configured minimum | Should have | Saved minimum triggers visible warning when available stock falls below threshold. |
| **F19 Enhanced reports** | Excel/PDF exports and richer summaries (Premium only per D09) | Should have | Premium users export Excel/PDF matching selected filters and permission boundaries. |
| **F20 Sales / POS** | Process customer sales and payment checkout | Later (confirmed) | Separate future PRD approved before development; excluded from MVP. |
| **F21 Multi-branch management** | Centralized oversight across multiple pharmacy locations | Later | Future PRD defines cross-branch consolidation and permissions. |
| **F22 Barcode scanning** | Premium scanning for product registration, incoming stock, and direct stock-out (D03) | Must have (Premium) | USB keyboard-style and 2D/GS1 DataMatrix scanners populate verified product, batch, and expiry fields; unknown barcodes allow authorized manual registration; different expiry dates stay separate batches; pack count × units/pack calculates quantity; human confirmation required before saving; duplicates prevented. Hardware & packaging validated before release. |
| **F23 RXINTEL Intelligence (AI)** | Premium read-only AI inventory assistant built after core inventory (D01) | Must have (Premium) | Answers natural-language inventory queries, summarizes expiry risks, low-stock insights, potential financial loss explanations, and inventory performance using verified backend calculations only. Respects tenant isolation and user RBAC (e.g., never exposes purchase costs to unauthorized roles); never fabricates figures, gives clinical/prescribing advice, or mutates inventory; core app remains fully functional if AI is unavailable. |

## 3. Default role & permission matrix (D05)

Enforced **deny-by-default** on every server-side operation, export, API route, and AI query. Owners may grant/revoke specific overrides for Pharmacists and Inventory Managers, but overrides **cannot** bypass pharmacist-specific safety requirements (quarantine/disposition) or protected administrative authority. Multiple roles may be assigned to an employee.

| Permission | Owner | Pharmacist | Inventory Manager | Sales Attendant |
|---|---|---|---|---|
| View inventory | Yes | Yes | Yes | Yes |
| View expiry dates | Yes | Yes | Yes | Yes |
| Record outgoing stock (direct stock-out) | Yes | Yes | Yes | Yes |
| Register products & unit conversions | Yes | No | Yes | No |
| Record incoming stock | Yes | No | Yes | No |
| Correct stock quantities | Yes | No | Yes | No |
| Import inventory (CSV/Excel) | Yes | No | Yes | No |
| Quarantine medications | Yes | Yes | No | No |
| Approve expired stock disposition (`Confirm removal`) | Pharmacist authorization required | Yes | No | No |
| View purchase costs | Yes | No | No | No |
| View financial reports | Yes | No | No | No |
| Export reports | Yes | No | No | No |
| Manage alert thresholds | Yes | No | No | No |
| Manage employees & permissions | Yes | No | No | No |
| Manage subscriptions & billing | Yes | No | No | No |

## 4. Subscription entitlement matrix (D09)

Essential medication safety and inventory integrity never depend on a paid subscription. Exact prices, user/batch limits, email caps, and AI usage allowances remain pending market research and cost analysis.

| Feature category | Mapped PRD IDs | Free tier | Premium tier |
|---|---|---|---|
| Inventory management | F04 | Included | Included |
| Batch and expiry tracking | F05, F08, F09 | Included | Included |
| Incoming and outgoing stock | F06 | Included | Included |
| Flexible stock units & conversions | F04, F06 | Included | Included |
| Real-time synchronization | F06, F13 | Included | Included |
| Staff accounts and permissions | F01, F02 | Limited | Expanded |
| CSV and Excel import | F03 | Limited | Expanded |
| In-app notifications | F10 | Included | Included |
| Email notifications | F11 | Limited | Expanded |
| SMS notifications | F12 | Not included | Included |
| Basic financial insights | F13 | Included | Included |
| Basic reports (CSV) | F14 | Included | Included |
| Advanced reports (Excel/PDF) | F19 | Not included | Included |
| Barcode scanning | F22 | Not included | Included |
| AI inventory assistant | F23 | Not included | Included |
| Owner-only offline access | F15 | Included | Included |
| Low-stock warnings | F18 | Included | Included |

## 5. Inventory, expiry, synchronization & reporting rules

- **Import & required fields (A07, L3-02):** Product name, batch identifier, quantity, expiry date, and unit purchase cost (per L1-02 / L3-01) are required; SKU and supplier are optional. Explicit date format selection; non-negative whole quantities; non-negative NGN costs. Accept expired records and flag them.
- **Units & conversion (D08):** Track internally in smallest permitted unit; bulk incoming converts automatically to base unit and allocates unit cost; preserve historical transaction accuracy when packaging changes.
- **Expiry interpretation (D06-A):** Complete date = exact date per validated boundary; Month/Year = proposed valid through final day of specified month (subject to pharmacist validation); Year-only/missing/ambiguous/unreadable = `Verification Required` (blocked from ordinary stock-out). Preserve original printed precision; never allow AI to guess dates.
- **Centralized synchronization (D06-B):** Server is authoritative; incoming/outgoing/corrections update centralized balances, batch quantities, expiry exposure, low-stock indicators, and movement history transactionally with concurrency locks and idempotency keys. Proposed synchronization SLA: **[ASSUMPTION A16]** reflected to active online clients within 5 seconds under normal connectivity (pending benchmark).

## 6. Screen inventory

**\[ASSUMPTION A08\]** Complete MVP screen map; dialogs/states may be nested within parent screens.

| Screen / view | User action | Features |
|---|---|---|
| Sign in / PIN switch | Authenticate via Supabase Auth or shared-device 6-digit PIN | F01 |
| Registration / setup | Create owner account and workspace | F01–02 |
| Recovery / reset | Restore access | F01 |
| Staff invitation acceptance | Join assigned workspace | F02 |
| Dashboard | Review stock, expiry risk, and authorized financial summaries | F13 |
| Inventory list | Search, filter, open product, start import | F03–04 |
| Import wizard & results | Upload CSV/Excel, map columns, resolve/download rejected rows, confirm partial import | F03 |
| Product details / unit config | Edit product details, base stock unit, and pack conversions | F04–05 |
| Batch details / verification | Review expiry precision, verify uncertain dates, quarantine, confirm removal | F05, F06 |
| Direct stock-out / movement | Record FEFO-guided outgoing stock, incoming receipt, or authorized correction (with optional Premium barcode scan) | F06, F22 |
| Movement & activity history | Review stock changes, audit events, and post-restore reconciliation gate | F06, F17 |
| Supplier directory & editor | Manage suppliers and view batch associations | F07 |
| Expiry monitor | Filter expired, quarantined, verification-required, and upcoming batches | F09 |
| Notification centre | Review and mark in-app alerts read | F10 |
| Expiry & notification settings | Set thresholds, recipients, and channels | F08, F11–12 |
| Reports | Filter, review, and download CSV / (Premium) Excel/PDF reports | F14, F19 |
| Staff & permissions | Invite staff, assign roles, manage overrides, revoke access/devices | F02 |
| Account & security settings | Manage owner MFA, sessions, and trusted offline devices | F01, F15 |
| Plan & usage | Review Free/Premium tier limits, quota exceptions, and upgrade path | F16 |
| RXINTEL Intelligence (Premium) | Read-only natural-language inventory assistant drawer/view | F23 |
| Offline / reconnect view | Owner-only dated read-only snapshot and stale-data warning | F15 |
| Access denied / error views | Understand restriction and recover safely | All |

All screens include loading, empty, error, and success states; destructive actions require confirmation.

---

# Layer Four --- How should it work?

## 1. Quality requirements

Targets below are **\[ASSUMPTION A09\]** unless marked confirmed.

| Area | Requirement & verification |
|---|---|
| Speed | Inventory and dashboard usable ≤ 3s at p75 (desktop, 5 Mbps, 100 ms latency); search ≤ 1s at p95 for 10,000 batches; centralized sync reflected ≤ 5s **[ASSUMPTION A16]**. Benchmark before launch. |
| Import | Support ≥ 10,000 rows or 10 MB per file; process 10,000 valid rows ≤ 60s; clear progress and failure recovery. |
| Data efficiency | Initial compressed transfer ≤ 1.5 MB excluding user files; avoid repeated full inventory downloads. |
| Security | Encrypted transport/storage; Hybrid Device-Bound Server Session (SEC-01: Supabase Auth + MFA for Owner/admin/enrollment; server-side `HttpOnly` opaque employee sessions + Argon2id 6-digit PINs on shared PCs; 5-attempt/15-min lockout + Owner alert; 15-min idle / 8h absolute timeouts per SEC-05); deny-by-default RBAC (D05); Server-Side Tenant-Scoped DAL + PostgREST RLS lockdown (SEC-02); immutable `audit_logs` & `stock_movements` for normal app role with 5-year retention (SEC-04). |
| Privacy | Minimize collected data; no patient/prescription data; minimize SMS/email content; publish retention/deletion policies; complete Nigerian data protection & pharmacy regulatory review before launch (R5-S2). |
| Offline privacy | **Option A approved (SEC-03):** Owner-only on explicitly enrolled personal devices (excluding shared counter PCs); strictly non-financial inventory/expiry snapshot; zero purchase costs, financial reports, employee credentials, or personal data; displays offline status, last sync time, and stale warnings; no offline mutations; owner acknowledges disconnected-device residual risk; exact cache TTL, encryption feasibility, and key management pending technical validation; disable if safeguards cannot be achieved. |
| Accessibility | Target WCAG 2.2 AA; keyboard access, visible focus, accessible errors, contrast, non-colour status cues. |
| Responsiveness | Desktop-first 1280–1920 px; usable at 1024 px and 768 px; read-only monitoring, alerts, sign-in, and recovery usable at 360 px (no inventory mutations on mobile per L4-02). |
| Backup & recovery | **Approved phased backup strategy (L4-04, Section 8):** Initial proposed targets of automatic encrypted off-site backups every 6 hours, pre-migration backups, and 4-hour restoration target remain **\[VALIDATION REQUIRED\]** pending provider feasibility, cost verification, restore testing, and pharmacy acceptance of potential data loss. Mandatory post-restore reconciliation lock blocks ordinary movements until authorized sign-off. |
| Alert reliability | Separate generated, submitted, delivered, and failed states; bounded retries; never imply SMS delivery from submission alone. |
| Operating cost limits | **D10:** Use free resources where permitted; meter usage; warn admin at 80% of approved budget; stop chargeable external sends/AI at cap while preserving essential in-app alerts. Exact monthly cap and provider quotes pending. |

## 2. Technology choices and launch platform

Confirmed launch platform: desktop-first web application (no native mobile/desktop apps at launch).
For the authoritative technology stack, local Windows PostgreSQL development setup, service providers (Vercel, Supabase, Resend, Termii, DeepSeek), testing tools, and coding standards, see **[AGENT.md](../AGENT.md)**.

## 3. Internal context files

- [Original idea note](./idea.md) — preserved unchanged.
- [Discovery answers](./audit/prd-questions.md) — original Q&A.
- [Owner decisions log](./audit/decisions.md) — historical and post-audit decisions.
- [Debate & audit fix log](./audit/fix-log.md) — Rounds 1–5 and audit resolution status.
- [AGENT.md](../AGENT.md) — technical architecture, agent rules, and engineering verification gates.
- [CHANGELOG.md](../CHANGELOG.md) — chronological project change log.

**\[ASSUMPTION A11\]** Recommended future context files (do not yet exist): `DESIGN_SYSTEM.md`, `TASKS.md`, `user-research.md`, `acceptance-tests.md`, `pricing-policy.md`, `privacy-security.md`.

## 4. Security acceptance criteria (SEC-01 – SEC-05)

All 20 security criteria below are mandatory release gates; **none have been implementation-tested yet**:

1. **Incorrect PIN attempts & lockout:** 5 consecutive wrong 6-digit PINs on a shared device trigger a server-enforced 15-minute lockout; subsequent attempts during lockout are rejected.
2. **Owner security notifications:** Triggering a PIN lockout records and dispatches a security notification to the Owner.
3. **Employee session switching:** Switching employee on an enrolled shared computer issues a new server-side `HttpOnly` opaque session with only the new employee's identity and permissions.
4. **Previous session invalidation:** Switching employees immediately invalidates the prior employee's session in PostgreSQL; replaying the old session token returns `401 Unauthorized`.
5. **Idle & absolute session expiration:** Shared-device employee sessions expire server-side after 15 minutes of inactivity and 8 hours absolute; manual session locking invalidates the active session immediately.
6. **Employee & device revocation:** Revoking an employee or trusted device takes effect immediately on the next protected online request.
7. **Unauthorized administrative access:** Administrative operations (staff/permissions, device enrollment, billing, cost reports, restore reconciliation) reject PIN-only sessions and require Supabase Auth + MFA.
8. **Cross-pharmacy data access attempts:** User/session from Pharmacy A cannot read, mutate, export, or query any record of Pharmacy B via API, DAL, or PostgREST.
9. **Unauthorized permission escalation:** Deny-by-default RBAC blocks unauthorized actions; owner overrides cannot grant pharmacist-only disposition authority or bypass admin gates.
10. **Unauthorized audit log modifications:** Normal application DB role and all UI/API paths cannot `UPDATE` or `DELETE` `audit_logs` records.
11. **Unauthorized stock movement deletion:** Normal application DB role and all UI/API paths cannot `UPDATE` or `DELETE` `stock_movements` records.
12. **Authorized compensating stock corrections:** Authorized corrections create new compensating `stock_movements` rows capturing actor, timestamp, reason, and affected records while preserving original rows.
13. **Concurrent inventory transaction integrity:** Simultaneous `4`-unit and `3`-unit stock-out requests against a `5`-unit batch allow at most one to succeed (`1` unit remaining) and reject the conflicting request (`409 Conflict`).
14. **Duplicate transaction prevention:** Retrying a submitted movement with the same idempotency key returns the original outcome without double-deducting stock.
15. **Offline access from unauthorized devices:** Shared counter computers and non-Owner roles cannot populate or read offline caches.
16. **Offline sensitive-data exposure:** Offline cache contains zero purchase costs, financial reports, employee credentials, or personal data.
17. **Offline inventory mutation attempts:** Offline additions, edits, and stock-outs are blocked; manual outage records reconcile cleanly upon reconnect without duplicates.
18. **AI assistant permission enforcement:** RXINTEL Intelligence omits purchase costs and unpermitted fields from AI payloads for roles without `View purchase costs` and enforces tenant isolation.
19. **Cross-tenant real-time subscription isolation:** Pharmacy A cannot subscribe to or receive Pharmacy B real-time inventory sync events.
20. **Multi-tab session leakage protection:** `Cache-Control: no-store` prevents browser-history exposure; open tabs from a prior employee cannot execute mutations after another employee switches in and detect user mismatch.

---

# Layer Five --- When and what if?

## 1. Risks and blockers

**\[ASSUMPTION A12\]** Prospective risks and release gates.

| Risk | Impact | Mitigation / release gate |
|---|---|---|
| Inconsistent pharmacy spreadsheets | Incorrect quantities or dates | Obtain anonymized sample files; validate import and partial-recovery flow before pilot. |
| Inaccurate expiry or unit conversion inputs | Missed warnings, unsafe issuance, or distorted loss reports | Pharmacist validation of expiry boundary/month-year rules (D06-A) and packaging units (D08). |
| Shared-device PIN session leakage | Unauthorized cost access or misattributed stock-outs | Security validation of D04-B session-switching architecture before implementation. |
| SMS/AI cost overrun or delivery failure | Unaffordable service or missed alerts | Obtain Termii/Resend/DeepSeek quotes, test Nigerian delivery, enforce caps, preserve in-app alerts (D10). |
| Offline cache exposure on lost/shared devices | Unauthorized data exposure | Restrict to owner-only trusted devices, omit financial/employee data, disable if unsafe (D07). |
| Backup/recovery gap | Data loss during outage | Verify provider backup feasibility/costs, execute restore drill, enforce reconciliation lock (L4-04). |
| Privacy/regulatory obligations | Legal or operational exposure | Complete Nigerian data protection and pharmacy regulatory review before launch (R5-S2). |
| Unvalidated freemium economics | Unsustainable costs | Complete market research and cost analysis before setting prices/quotas (D09). |

## 2. Open product decisions & validation gates

*(Technical/implementation verification gates such as dependency versions, scripts, provider quotes, and hardware tests are tracked in [AGENT.md](../AGENT.md).)*

1. **Pharmacist validation (P0):** Exact expiry-day boundary, month/year end-of-month interpretation (D06-A), permitted dispensing/packaging units (D08), and physical quarantine/disposition procedures (L2-04).
2. **Commercial & quota model (P1):** Exact Free vs Premium numeric limits (user count, batch limit, email cap, AI usage allowance), subscription prices, and billing provider (D09, R5-S1).
3. **Compliance & retention (P0 launch gate):** Applicable Nigerian data protection (NDPA) and pharmacy regulatory obligations, retention schedules, and deletion policies (R5-S2).
4. **Customer support operations (P2):** Support channels, staffing, and training (confirmed: offered without SLA per R5-S3).
5. **Pilot validation (P1):** Problem prevalence validation (L1-04), sample pharmacy spreadsheets, pilot sample size, baseline metrics, and acceptable backup recovery loss tolerance (L4-04).

## 3. Assumption register

| ID | Unconfirmed / pending item | Validation / approval needed |
|---|---|---|
| A02 | Numeric pilot goals, 90-day duration, and weekly cadence | Establish baseline and validate with pilot pharmacies |
| A03 | Fictional personas, devices, data budgets, and frustrations | Interview representative pharmacy staff |
| A04 | Illustrative user journeys and flows | Usability testing with pharmacy staff |
| A07 | Exact default spreadsheet column templates | Review anonymized sample pharmacy files |
| A08 | Screen inventory names and layout groupings | Validate wireframes against task coverage |
| A09 | Performance, import speed, availability, and backup/recovery targets | Benchmark, verify provider feasibility/costs, and test restoration |
| A11 | Recommended future context filenames | Confirm as created |
| A12 | Prospective risks and mitigations | Review with product, engineering, and pilot partners |
| A14 | Proposed milestone sequence (below) | Confirm resources and schedule |
| A16 | Centralized real-time sync timing target (≤ 5s) | Benchmark under Nigerian network conditions |

*(Note: A01 resolved by D02; A05/A06/A10/A13/A15 superseded or incorporated into D01–D10 and confirmed feature requirements.)*

## 4. Proposed milestones

**\[ASSUMPTION A14\]** Sequence only; no dates committed. Production release criteria are additionally governed by [AGENT.md](../AGENT.md) §5.

| Milestone | Exit gate |
|---|---|
| M1 Discovery & domain validation | Sample spreadsheets, pharmacist expiry/unit rules (D06-A, D08), and security architecture (D04-B) validated. |
| M2 Design validation | Key desktop and 360 px mobile journeys tested with representative pharmacy staff. |
| M3 Core inventory & sync | Auth, PIN switching, D05 RBAC, imports, batches, units, FEFO stock-outs, and D06-B sync pass acceptance/security tests. |
| M4 Monitoring, reports & tiers | Thresholds, in-app/email/SMS alerts, reports, and D09 freemium limits/exceptions pass tests. |
| M5 Premium AI, barcode & offline | D03 barcode, D01 AI (post-core), D07 offline, accessibility, performance, and restore tests pass. |
| M6 Pilot & launch decision | Pilot metrics reviewed; critical defects resolved; Nigerian compliance, provider costs, and commercial pricing approved. |

---

## Final reliability and consistency assessment

| Check | Status | Notes |
|---|---|---|
| Five-layer PRD structure | PASS | All five layers present in order |
| Original idea preserved | PASS | Desktop-first Nigerian pharmacy inventory & expiry focus retained |
| Post-audit decisions D01–D10 & SEC-01–SEC-05 integrated | PASS | All product and security architecture decisions incorporated |
| Contradictions resolved | PASS | AI (D01), Barcode (D03), Ownership (D02), Auth/PINs (D04-B/SEC-01/SEC-05), Tenant Isolation (SEC-02), Offline (SEC-03), Immutability (SEC-04), Tiers (D09) reconciled |
| Pharmacist & technical security validation gates | OPEN | Pharmacist validation (D06-A/D08), rate-limit/recovery/offline-encryption validation (SEC-03/SEC-05), provider verification (D10), and NDPA compliance remain unvalidated |
| Implementation & test evidence | NOT STARTED | Documentation only; no code, schema, or tests exist yet |

**Final documentation readiness verdict:** **NOT READY TO BUILD** — documentation is internally consistent and security architecture decisions SEC-01–SEC-05 are approved, but mandatory pre-build P0 pharmacist validation (D06-A/D08) and technical verification gates in [AGENT.md](../AGENT.md) remain open.
