---
name: ai-inventory-intelligence
description: Provide read-only, permission-aware AI inventory explanations from verified backend data. Load when AI retrieval, DeepSeek integration, prompt construction, usage controls or AI responses.
---

# ai-inventory-intelligence

**Load when:** AI retrieval, DeepSeek integration, prompt construction, usage controls, or AI responses.
**Skip when:** Deterministic expiry calculations and ordinary non-AI reporting.

## PRD justification
`docs/PRD_v0.3.md` — `F23` (`D01`, `D09`):
> Answers natural-language inventory queries, summarizes expiry risks, low-stock insights, potential financial loss explanations, and inventory performance using verified backend calculations only.

## Instructions
1. Load `authentication-and-tenant-security` to enforce `D09` Premium entitlement, tenant isolation, and `D05` role permissions before any retrieval.
2. Confirm `D01` pre-conditions (core inventory built first, DeepSeek model/privacy/zero-retention terms, and `$5/month` dev ceiling); stop if required verifications are missing.
3. Use a provider-independent adapter with server-only API credentials; never expose DB credentials or write/mutation tools to the LLM.
4. Compute all inventory counts, expiry risks, and financial figures deterministically in backend code; omit `unit_cost`/financial fields from AI context whenever the user lacks `View purchase costs`.
5. Treat user prompts and inventory text as untrusted data (`OWASP LLM01`) using strict delimiters; sanitize/escape AI output (`OWASP LLM02`) without raw HTML injection.
6. Ground every numerical claim in backend outputs; explicitly state insufficient data and strictly refuse clinical advice, prescribing, or inventory modifications.
7. Enforce atomic server-side per-pharmacy quotas and global spending limits even under concurrent AI requests.
8. Handle provider downtime/timeouts gracefully without breaking core inventory workflows, showing a clear message (*"AI assistance is temporarily unavailable. You can still manage your inventory."*).
9. Test prompt injection, cross-tenant leakage, unauthorized cost omission, fabricated-number detection, concurrent spend-cap enforcement, and provider outages.

## Done checklist
- [ ] Positive `F23` scope, RBAC cost-stripping, and tenant isolation verified.
- [ ] Backend math authoritative; zero fabricated numbers, clinical advice, or DB writes.
- [ ] Concurrent spending caps, prompt-injection, and provider-downtime fallback tests pass.
- [ ] Core inventory operations remain 100% functional when AI is unavailable.

## Example
If the backend reports ₦45,000 at expiry risk for an Owner, RXINTEL Intelligence explains that figure; for a Sales Attendant it omits cost figures. If DeepSeek is down, it shows: *"AI assistance is temporarily unavailable. You can still manage your inventory."*
