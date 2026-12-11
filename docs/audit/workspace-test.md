1. What is this project?

RXINTEL is a desktop-first freemium inventory, batch, and expiry management web application for Nigerian pharmacies (currently in the pre-implementation documentation phase—there is no source code, database schema, package.json, or test suite yet).

Per AGENT.md and PRD_v0.3.md, the planned system covers:

Core workflows: Batch-level stock tracking, supplier/purchase-cost tracking, CSV/Excel imports with partial-row recovery, unit conversions, direct FEFO (First-Expired, First-Out) stock-out recording (without full POS/payment checkout), quarantine/disposition of expired stock, expiry monitoring/alerts (in-app, email, SMS), and operational reports.
Planned stack: Next.js (App Router), React, strict TypeScript, Tailwind CSS, shadcn/ui, Node.js 24 LTS, Supabase (PostgreSQL + Auth + Cron), Prisma (server-side queries/migrations), Vercel hosting, Vitest/Playwright, and external providers (Resend for email, Termii for Premium SMS, DeepSeek for Premium read-only AI inventory intelligence, plus USB/2D/GS1 DataMatrix barcode scanning).
Security & governance model: 4-role deny-by-default RBAC (Owner, Pharmacist, Inventory Manager, Sales Attendant), hybrid device-bound shared-PC 6-digit PIN sessions (SEC-01, SEC-05), server-side tenant-scoped DAL + PostgREST RLS lockdown (SEC-02), immutable audit_logs and stock_movements (SEC-04), and Owner-only read-only offline snapshots (SEC-03).
Existing repository contents: Only planning, governance, audit, and skill documentation (AGENT.md, CHANGELOG.md, PRD_v0.3.md, idea.md, audit logs in docs/audit/, and 8 domain/security skills in docs/.agents/skills/).
2. Can you build this completely right now? If not, what is missing?

No — it cannot be built completely right now. Both PRD_v0.3.md (status: NOT READY TO BUILD) and AGENT.md explicitly block starting implementation until open validation gates, approvals, and missing artifacts are resolved:

Governance & Pre-Build Approvals (AGENT.md §5, §4):

The agent policy requires planning scope, files, risks, and tests and waiting for explicit Human Product Owner approval before coding, plus explicit approval for dependencies, schema/migrations, and any paid/external services.
Future planning/design docs referenced in AGENT.md §1 (DESIGN_SYSTEM.md, TASKS.md) do not exist yet.
Native skill discovery migration (docs/.agents/skills/<name>/<name>.md → .agents/skills/<name>/SKILL.md) is also still pending owner approval (CHANGELOG.md).

P0 Domain & Regulatory Gates (PRD_v0.3.md Layer 5 §2):

Qualified pharmacist validation (P0): Exact expiry-day boundary, month/year end-of-month interpretation (D06-A), permitted dispensing/packaging unit conversions (D08), and physical quarantine/disposition procedures (L2-04).
Nigerian compliance & retention (P0 launch gate): NDPA (Nigeria Data Protection Act) and pharmacy regulatory review, retention schedules, and deletion policies (R5-S2).

Technical, Security & Provider Verification Gates (AGENT.md §6, PRD_v0.3.md Layer 5):

Security validation: Technical validation of SEC-03 (offline cache TTL, encryption, key management) and SEC-05 (rate-limiting/anti-DoS, recovery, lockout notification delivery).
Runtime, packages & schema: Exact dependency versions, package.json/scripts, Prisma schema, and local Windows PostgreSQL vs. Supabase compatibility are not yet defined or approved.
External provider & hardware setup: No credentials, quotes, limits, or verification for Supabase, Vercel, Resend (sending domain & limits), Termii (quotes & Nigerian SMS delivery tests), DeepSeek (model, balance, privacy, quotas), or physical barcode scanner/packaging tests (D03, D10).
Backup/restore & performance: Provider backup feasibility/costs, restore drill (L4-04), and uptime/load benchmarks.

Commercial & Pilot Inputs (PRD_v0.3.md Layer 5 §2):

Exact Free vs. Premium numeric quotas (user limits, batch limits, email caps, AI allowance), pricing, and billing provider (D09, R5-S1).
Anonymized sample pharmacy spreadsheets to validate import column templates and partial-recovery flows (A07).

The agent understands my task/project and i'll be adding the design system and polices later.