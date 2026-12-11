RXINTEL — DECISIONS.md
Date: 30 November 2026

Questions below are condensed from the AI's approval questions; answers are the user's transcript wording. Decision summaries are interpretations, not quotations. Where the user said to continue, acceptance is identified as inferred from the conversational progression. Superseded proposals are not active policy.
1. Layer 1 — Context
AI question: Do you approve the project summary and documentation structure?

Your answer: Yes, yes, yes, I do.

Decision: Desktop-first freemium Nigerian pharmacy inventory/expiry app; seven context files; flag contradictions.
2. Layer 2 — Stack
AI question: Should we decide the stack now?

Your answer: We should decide the the stack now

Decision: Proceed with stack selection.
3. Layer 2 — Stack
AI question: Do you approve Next.js, React, TypeScript, Tailwind, shadcn/ui, Node LTS, npm and Git/GitHub?

Your answer: Sure, yeah

Decision: Core stack approved.
4. Layer 2 — Database
AI question: Would you approve Supabase and Prisma together?

Your answer: Okay, Supabase for database and authentication, and authentication and then Prisma for, uh server side queries. Is this the best we can do for this

Decision: Combined approach selected; subsequent production-readiness discussion accepted.
5. Layer 2 — Production
AI question: Do you want evidence-based production readiness rather than an unsupported guarantee?

Your answer: Yes

Decision: Security, isolation, integrity, monitoring, load, backups/restore, staging, rollback and compliance gates.
6. Layer 2 — Hosting
AI question: Host Next.js on Vercel and database/auth on Supabase?

Your answer: Okay, yeah, yeah, yeah, for now until I get my particular domain, yeah

Decision: Approved; custom domain later; costs pending.
7. Layer 3 — SMS
AI question: Do you approve Termii subject to quotation and delivery tests?

Your answer: Okay, let's go with Termii for now

Decision: Conditional approval; grouping, deduplication, caps and in-app fallback.
8. Layer 3 — Email
AI question: Do you approve Resend starting free with usage controls?

Your answer: Yeah, yeah, yeah, that's cool

Decision: Approved; domain and limits to verify.
9. Layers 3–5
AI question: Do you approve coding standards, boundaries and workflow as proposed?

Your answer: Yes, I approve but these permission you You say that some, uh, testing needs explicit sign off including exact dependency and all that. Can we tackle that so that we know that agent.md file is done

Decision: Approved strict TypeScript, lint/format, naming, separation, security, accessibility, agent boundaries and read-plan-build-verify-correct-document-report workflow; close technical gaps.
10. Layer 2 — Dependencies
AI question: Approve stable compatible pinned dependencies, lockfile and permission for major upgrades?

Your answer: Yes

Decision: Approved; exact versions pending.
11. Layer 2 — Commands
AI question: Restrict commands to npm install, dev, lint, typecheck and tests unless authorized?

Your answer: Yes

Decision: Approved; later Git policy adds necessary local Git commands.
12. Layer 2 — Architecture
AI question: Approve feature-based modular monolith with strict server-side boundaries?

Your answer: Yeah

Decision: Approved; one app/database per environment, modular folders, no microservices initially.
13. Layer 2 — Scheduling
AI question: Approve Supabase Cron and persistent PostgreSQL job queue?

Your answer: Okay, let's continue

Decision: Treated as acceptance in conversation; daily local-time expiry checks, retries, monitoring, caps; implementation pending.
14. Layer 2 — AI
AI question: Approve hosted AI with read-only inventory access, permissions and monthly limits?

Your answer: Yeah we, yeah, we so continue

Decision: Approved approach; provider subsequently selected.
15. Layer 2 — Runtime
AI question: Approve Node.js 24 LTS and npm subject to compatibility checks?

Your answer: I do because I, I observe no twenty-four, the LT, no twenty-four LTS is the recent. So let's continue

Decision: Approved major runtime version; exact patch/npm versions pending.
16. Layer 2 — Local database
AI question: Approve native PostgreSQL on Windows, no Docker, Supabase staging/production and Prisma?

Your answer: Okay, let's continue

Decision: Treated as acceptance following explicit Windows correction; pgAdmin proposed as part of setup.
17. Layer 2 — Testing
AI question: Approve Vitest and Playwright alongside ESLint and Prettier?

Your answer: Sure

Decision: Approved.
18. Layer 2 — Coverage
AI question: Approve 90% line and 85% branch coverage for core logic?

Your answer: Sure, let's continue

Decision: Approved; critical journeys/security tests regardless of coverage; decorative UI excluded from numeric targets.
19. Layer 4 — Migrations
AI question: Approve migration preparation by agent, authorized execution, local/staging tests, production approval and backup?

Your answer: Yeah, that's good

Decision: Approved; no independent reset/deletion; exact production operator not designated.
20. Layer 4 — Git
AI question: Approve feature branches, local commits after tests, permission before push/merge and no secrets?

Your answer: Yes, I do, I do

Decision: Approved; no force-push/history rewrite/branch deletion without permission.
21. Layer 5 — Plan
AI question: Approve plan approval and one objective, maximum five implementation files per step?

Your answer: Yes, I do

Decision: Approved; larger steps require permission.
22. Layer 2 — Barcode
AI question: Approve hybrid barcode architecture with standard USB/2D, GS1 DataMatrix, internal catalogue and manual fallback?

Your answer: Sure, yeah

Decision: Approved for premium; verify extracted fields, prevent duplicates, test packaging/hardware; no paid catalogue initially.
23. Layer 2 — AI approach
AI question: Approve balanced cost, accuracy, reliability and privacy approach?

Your answer: Yeah, yeah, yeah

Decision: Approved; backend computes, AI explains; provider-independent, read-only, premium, usage caps.
24. Layer 2 — AI provider
AI question: Approve $5/month development budget or free allowances?

Your answer: Apparently, I have, um, an API with Open Coach. I pay API with, with, um, DeepSeek. So, I five dollar monthly development budget with DeepSeek that I've already paid for. So, we can choose that

Decision: DeepSeek selected; $5/month development ceiling, existing credits; no extra purchases without approval. Exact model/balance pending.
Clarifications and superseded proposals
- User asked why Prisma was not considered; AI explained Prisma is an ORM and Supabase supplies database/auth. Both selected.
- User requested production guarantees; AI explained no stack guarantees zero failures. Evidence-based release gates accepted.
- User requested local database as well as Supabase and corrected the device: “I'm not using a MacBook, remember? I'm using a Windows PC, not a MacBook”. Windows native PostgreSQL replaces Homebrew and cloud-only development.
- User asked whether barcode could be better; hybrid 2D approach replaces basic-only proposal.
- User asked the benefit of coverage; AI explained regression detection and cost reduction before approval.
Pending verification (not approved facts)
Exact versions and scripts; local/cloud compatibility; infrastructure plans and costs; Termii quotation; Resend limits and domain; scheduling limits; backup/recovery and uptime/load targets; DeepSeek model, balance, privacy and production quotas; scanner tests; compliance and release evidence. No repository or Antigravity files were inspected or changed.


---

## Post-Audit Product Owner Decisions (30 November 2026)

*Distinction note: Decisions D01–D10 below are explicit product owner approvals resolving the 30 November 2026 documentation audit. Technical enforcement notes in `AGENT.md` and proposed SLA benchmarks (e.g., A16 sync timing) are engineering interpretations/proposals pending validation, not independent owner commitments.*

### D01 — Premium AI inventory assistant
- **Decision description:** Approve RXINTEL Intelligence as a premium MVP feature available at initial public launch, built after the core inventory system. Read-only natural-language inventory queries, expiry risk summaries, low-stock insights, financial loss explanations, performance summaries, and record-based recommendations. DeepSeek initial provider (provider-independent adapter), `$5/month` dev ceiling, core app must work if AI is unavailable, predictive analytics deferred.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Resolve the PRD vs `fix-log.md` vs `AGENT.md` AI scope contradiction while protecting core inventory delivery and clinical safety.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F23, §4), `AGENT.md` §3.
- **Related audit findings:** F03, F07, F17.
- **Outstanding validation:** Exact DeepSeek model selection, provider privacy terms, production quotas, accuracy testing, and operational costs.
- **Superseded decisions:** Supersedes `PRD_v0.2.md` §Layer 3 §5 / A05 exclusion of AI from MVP.

### D02 — Product ownership
- **Decision description:** Human product owner is the sole final product approval authority. AI acts as adviser; Antigravity acts as implementation agent within approved boundaries; qualified pharmacists validate pharmaceutical domain requirements.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Resolve ambiguity in L5-01/A01 so no AI agent can approve its own work, alter scope, or authorize production release.
- **Affected requirements:** `docs/PRD_v0.3.md` Header, §Layer 5; `AGENT.md` §1, §4, §5.
- **Related audit findings:** F13, F21.
- **Outstanding validation:** None on governance structure; ongoing owner sign-off required for build/release gates.
- **Superseded decisions:** Resolves `PRD_v0.2.md` A01 (`[OPEN QUESTION] TBD`) and `fix-log.md` L5-01 ambiguity.

### D03 — Premium barcode scanning
- **Decision description:** Approve barcode scanning as a premium MVP feature at initial public launch, supporting USB keyboard-style and 2D/GS1 DataMatrix scanners, internal verified catalogue, manual registration/correction fallback, duplicate prevention, human verification before saving, and authorized stock-out workflows. No paid external catalogues without approval.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Align PRD with `fix-log.md` L3-01 and `AGENT.md` §2/§3, and extend barcode support to stock-out workflows.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F22, §4), `AGENT.md` §3.
- **Related audit findings:** F06, F07.
- **Outstanding validation:** Hardware compatibility, actual pharmaceutical packaging, and supported barcode formats before release.
- **Superseded decisions:** Supersedes `PRD_v0.2.md` A05 exclusion of barcode scanning from MVP.

### D04-A — Direct stock-out recording
- **Decision description:** Authorize sales attendants (and Owner, Pharmacist, Inventory Manager per D05) to record outgoing stock directly in RXINTEL as an inventory operation (not POS/payment checkout), with FEFO batch recommendation, physical batch confirmation, unit/quantity entry, centralized inventory update, and prevention of negative stock, duplicates, and expired/quarantined issuance.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Enable accurate real-time stock-out tracking at the pharmacy counter without introducing POS/payment scope.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 2 (Persona Tunde, Journey B), §Layer 3 (F06, §6).
- **Related audit findings:** Complements F09, F11.
- **Outstanding validation:** Usability and FEFO workflow validation with pharmacy staff.
- **Superseded decisions:** Expands `PRD_v0.2.md` F06 stock movement scope while preserving F20 POS exclusion.

### D04-B — Staff authentication
- **Decision description:** Supabase Auth is the primary authentication system; support individual 6-digit employee PINs on owner-authorized shared pharmacy computers with server-side validation, secure storage, rate limiting/lockouts, full session switching (terminating prior employee session), individual permissions, and owner revocation.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Resolve architectural ambiguity between Supabase Auth and shared-device PINs so PINs never act as a thin UI lock over another user's privileges.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 2 (Journey B), §Layer 3 (F01), §Layer 4; `AGENT.md` §3.
- **Related audit findings:** F09, F11.
- **Outstanding validation:** Security validation of exact authentication and session-switching architecture before implementation.
- **Superseded decisions:** Refines `fix-log.md` L2-02 with explicit server-side session isolation requirements.

### D05 — Flexible roles and permissions
- **Decision description:** Approve deny-by-default RBAC with 4 default roles (Owner/Administrator, Pharmacist, Inventory Manager, Sales Attendant) and the 15-permission default matrix. Owners may assign multiple roles and grant/revoke overrides for Pharmacists and Inventory Managers without bypassing pharmacist disposition gates or protected admin authority.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Establish an authoritative, server-enforced permission matrix and add the Sales Attendant role.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 2 §1, §Layer 3 (F02, §3); `AGENT.md` §3.
- **Related audit findings:** F09, F13.
- **Outstanding validation:** Security and role-matrix testing (UI, API, exports, AI).
- **Superseded decisions:** Supersedes `PRD_v0.2.md` L3-03 3-role proposal and refines L2-03 (threshold management defaults to Owner-only unless explicitly granted).

### D06-A — Expiry date interpretation
- **Decision description:** Support complete dates and month/year formats (proposed: valid through final day of specified month, subject to pharmacist validation); year-only, missing, ambiguous, or unreadable dates require pharmacist review and are blocked from ordinary stock-out. Preserve original printed precision; never allow AI to guess expiry dates.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Provide clear operational handling for Nigerian pharmaceutical packaging while keeping safety boundaries under pharmacist validation.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F05, §5), §Layer 5.
- **Related audit findings:** F09.
- **Outstanding validation:** Qualified pharmacist validation of exact expiry boundaries, month/year rule, and Nigerian requirements before implementation.
- **Superseded decisions:** Refines `PRD_v0.2.md` L3-04 ("never infer month-end silently") with a proposed end-of-month rule subject to pharmacist validation.

### D06-B — Centralized real-time inventory synchronization
- **Decision description:** All authorized employees in a pharmacy interact with one authoritative server inventory; incoming/outgoing/correction transactions update batch balances, availability, expiry risk, low-stock indicators, authorized dashboards, and movement history with transactional integrity, concurrency protection, idempotency, and tenant isolation.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Prevent stock drift, negative balances, and double-deduction under concurrent counter and back-office activity.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F06, F13, §5), §Layer 4 (A16); `AGENT.md` §3.
- **Related audit findings:** F09.
- **Outstanding validation:** Concurrency/idempotency tests and network timing benchmarks (A16 ≤ 5s is a technical proposal).
- **Superseded decisions:** Formalizes and expands `fix-log.md` L5-03.

### D07 — Offline access
- **Decision description:** RXINTEL is primarily online; offline access is strictly read-only for Owners on authorized trusted devices (max 24h cache, no financial/sensitive employee/contact data, no offline writes/stock-outs). Employees use manual records during outages and reconcile after reconnection with duplicate prevention. Disable offline if unsafe.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Eliminate offline write conflicts and shared-device data exposure while preserving owner read-only visibility.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F15), §Layer 4; `AGENT.md` §3.
- **Related audit findings:** F09.
- **Outstanding validation:** Trusted-device enrollment, cache expiry, logout clearing, and security validation before release.
- **Superseded decisions:** Consolidates `fix-log.md` L4-03.

### D08 — Flexible stock units and conversion
- **Decision description:** Support product-specific units (cartons, boxes, packs, strips, tablets, capsules, bottles, tubes, vials, etc.), verified conversions defined by Inventory Managers, internal tracking in smallest permitted unit, bulk incoming / smaller-unit outgoing, automatic quantity/cost allocation, batch-specific expiry, and historical preservation on packaging changes.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Reflect real Nigerian pharmacy bulk purchasing vs retail unit issuance without distorting stock or financial loss totals.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F04, F06, §5), §Layer 5; `AGENT.md` §3.
- **Related audit findings:** F09.
- **Outstanding validation:** Pharmacist validation of actual packaging configurations and permitted dispensing units.
- **Superseded decisions:** Formalizes and expands `fix-log.md` L5-04.

### D09 — Free and premium subscription tiers
- **Decision description:** Approve the 16-category Free vs Premium distribution matrix (SMS, Advanced reports, Barcode scanning, AI assistant = Premium-only; Staff/Permissions, CSV/Excel import, Email = Limited in Free / Expanded in Premium; Core inventory, batch/expiry, incoming/outgoing, flexible units, real-time sync, in-app alerts, basic financial insights, basic CSV reports, owner-only offline = Included in both). Exact prices and numeric quotas remain deferred; safety-related quota exceptions preserved.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Provide clear commercial boundaries without blocking medication safety or inventing unvalidated pricing.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 3 (F12, F16, F19, F22, F23, §4); `AGENT.md` §3.
- **Related audit findings:** F07, F13, F14.
- **Outstanding validation:** Market research and operational cost analysis for exact prices, user/batch limits, email caps, and AI quotas.
- **Superseded decisions:** Supersedes `PRD_v0.2.md` §Layer 4 proposed "10 SMS alerts/month" on Free tier (SMS is now Premium-only).

### D10 — Service providers and operational costs
- **Decision description:** Retain Vercel, Supabase PostgreSQL/Auth, Resend, Termii, DeepSeek, local Windows PostgreSQL/pgAdmin, and Git/GitHub. Use free resources where commercially permitted; require explicit owner approval before purchasing services, upgrading plans, or exceeding budgets; enforce usage monitoring/caps while preserving in-app expiry alerts.
- **Owner approval:** Explicitly approved by human product owner (30 November 2026).
- **Rationale:** Keep infrastructure and messaging costs controlled while maintaining provider flexibility and safety alerts.
- **Affected requirements:** `docs/PRD_v0.3.md` §Layer 4, §Layer 5; `AGENT.md` §2, §3, §6.
- **Related audit findings:** F12, F13.
- **Outstanding validation:** Actual provider pricing, commercial terms, limits, privacy terms, and reliability verification before production commitment.
- **Superseded decisions:** Consolidates `decisions.md` entries 3–8, 16, 24 and `fix-log.md` L4-01.


---

## Approved Security Architecture Decisions (4 December 2026)

### SEC-01 — Hybrid device-bound authentication
- **Approved option:** Approach A — Hybrid Device-Bound Server Session (Supabase Auth + MFA for Owner/admin/device enrollment; server-side `HttpOnly` opaque employee sessions + Argon2id 6-digit PINs on enrolled shared counter computers; prior session invalidation on switch; no PIN-only UI lock or Owner privilege inheritance).
- **Human product owner approval:** Explicitly approved by human product owner (4 December 2026).
- **Rationale:** Reduce authentication friction and encourage early adoption in busy pharmacy environments while preserving session isolation and privilege boundaries.
- **Related product decisions:** D04-B, D05.
- **Affected requirements:** `docs/PRD_v0.3.md` (F01, Layer 4 §1/§4), `AGENT.md` (§3), `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (§4–§6, §14).
- **Remaining validation requirements:** Implementation-level security testing (PIN switching, token replay, MFA enforcement, Argon2id verification).

### SEC-02 — Multi-tenant isolation
- **Approved option:** Mandatory Server-Side Tenant-Scoped Data Access Layer (DAL) combined with PostgREST Row Level Security (RLS) lockdown across queries, caches, reports, exports, notifications, background jobs, AI requests, and real-time subscriptions.
- **Human product owner approval:** Explicitly approved by human product owner (4 December 2026).
- **Rationale:** Account for privileged Prisma connections bypassing RLS by default and prevent cross-tenant data leakage equally across free and premium tiers.
- **Related product decisions:** D01, D05, D06-B, D09.
- **Affected requirements:** `docs/PRD_v0.3.md` (F02, Layer 4 §1/§4), `AGENT.md` (§2, §3), `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (§8, §14).
- **Remaining validation requirements:** Automated cross-tenant isolation tests (queries, exports, AI, PostgREST `anon`, real-time channels).

### SEC-03 — Owner-only offline access
- **Approved option:** Option A — Retain limited owner-only, read-only offline access on owner-authorized personal devices (excluding shared counter PCs; strictly non-financial inventory/expiry data; zero costs/financials/credentials/PII; offline status, last sync time, stale warnings; no offline mutations; owner acknowledges disconnected-device residual risk).
- **Human product owner approval:** Explicitly approved by human product owner (4 December 2026).
- **Rationale:** Preserve owner read-only visibility during connectivity outages while isolating financial/sensitive data and eliminating offline write conflicts.
- **Related product decisions:** D07.
- **Affected requirements:** `docs/PRD_v0.3.md` (F15, Layer 4 §1/§4), `AGENT.md` (§3), `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (§10, §14).
- **Remaining validation requirements:** Technical validation of exact cache expiration, encryption feasibility, offline identity verification, and key-management mechanisms (disable offline if required safeguards cannot be achieved).

### SEC-04 — Audit log immutability
- **Approved option:** Database-level `REVOKE UPDATE, DELETE` on `audit_logs` and `stock_movements` for the normal application database role alongside least-privilege controls, compensating stock corrections, and preservation of the 5-year retention and archival policy (not represented as absolute protection against privileged DBAs).
- **Human product owner approval:** Explicitly approved by human product owner (4 December 2026).
- **Rationale:** Prevent silent historical modifications (including through owner-facing UI) and maintain traceable inventory reconciliation.
- **Related product decisions:** D04-A, D06-B, L2-04.
- **Affected requirements:** `docs/PRD_v0.3.md` (F06, F17, Layer 4 §1/§4), `AGENT.md` (§3), `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (§7, §9, §14).
- **Remaining validation requirements:** Database role/inheritance privilege tests, compensating correction workflow tests, and separately controlled archival/retention procedure verification.

### SEC-05 — PIN lockout and session timeouts
- **Approved option:** Server-enforced policy: max 5 failed PIN attempts before 15-minute temporary lockout + Owner notification; 15-minute shared-device inactivity timeout; 8-hour shared-device absolute duration; manual session locking; immediate prior-session invalidation on switch; immediate online revocation on next protected access; stronger auth for sensitive admin actions; anti-DoS/distributed-guessing protections.
- **Human product owner approval:** Explicitly approved by human product owner (4 December 2026).
- **Rationale:** Bound brute-force PIN guessing and stale shared-device exposure without relying on client-side timers.
- **Related product decisions:** D04-B, D05.
- **Affected requirements:** `docs/PRD_v0.3.md` (F01, Layer 4 §1/§4), `AGENT.md` (§3), `docs/audit/SECURITY_ARCHITECTURE_REVIEW.md` (§5, §6, §14).
- **Remaining validation requirements:** Technical validation of exact rate-limiting strategy, anti-DoS/distributed-guessing controls, secure account recovery process, and lockout notification delivery mechanism.
