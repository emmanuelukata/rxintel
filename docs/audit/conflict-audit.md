# RXINTEL — PRD and AGENT.md Audit

Act as a senior software architect, product manager and technical documentation auditor.

Perform a comprehensive audit of `PRD.md` and `AGENT.md` in the RXINTEL project. Read both files completely before drawing conclusions. Consult `DECISIONS.md` and `CHANGELOG.md`, if available, to verify previously approved decisions.

## 1. Ownership Rule

Enforce the following separation of responsibilities:

- **PRD.md:** Owns the product, objectives, users, features, business requirements, functional requirements, product constraints and acceptance criteria.
- **AGENT.md:** Owns how the AI agent behaves, including technical standards, permissions, development workflow, testing, security practices and definition of done.

Where a topic concerns both files, establish one authoritative source and use a concise cross-reference in the other.

## 2. Ownership Table

Create a table containing:

| Topic | Current Location | Correct Owner | Issue Identified | Recommended Action |
|---|---|---|---|---|

Classify every major topic in both documents.

## 3. Duplications, Gaps and Bloat

Identify:

- Duplicated requirements and instructions.
- Contradictions between documents.
- Missing requirements or agent instructions.
- Content located in the wrong document.
- Unnecessary repetition, excessive explanations and redundant instructions.
- Ambiguous requirements that could cause incorrect implementation.
- Unapproved assumptions or technical decisions.

For every finding, reference the relevant file and section.

Do not classify necessary security controls or complementary product and engineering requirements as unnecessary duplication.

## 4. Fixes Ranked by Severity

Rank every recommended fix using:

- **P0 — Critical:** Security risks, data integrity risks or blocking contradictions.
- **P1 — High:** Missing requirements, conflicting instructions or significant ownership problems.
- **P2 — Medium:** Ambiguity, duplication or maintainability concerns.
- **P3 — Low:** Formatting, wording and minor documentation bloat.

For each finding, provide its severity, location, explanation, proposed fix and expected benefit.

## 5. Proposed Change Log

Create a proposed change log using this structure:

| Change ID | Severity | File | Section | Proposed Change | Reason | Approval Status |
|---|---|---|---|---|---|---|

Classify each proposed change as Add, Remove, Move, Rewrite, Merge or Cross-reference.

Mark all proposed changes as awaiting approval.

## 6. Audit Summary

Provide:

- Overall documentation quality.
- Number of findings by severity.
- Whether the ownership rule is satisfied.
- Outstanding decisions requiring clarification.
- Recommended order of corrections.
- Whether the documentation is sufficiently consistent to guide development.

## 7. Mandatory Restrictions

- Perform a read-only audit first.
- Do not modify either source file without my explicit approval.
- Do not change previously approved product or technical decisions.
- Do not invent missing requirements.
- Do not silently resolve contradictions.
- Do not remove important security or testing safeguards to reduce document length.
- Distinguish verified findings from recommendations.
- Report missing files or unavailable information.
- Follow the existing permissions and task-size restrictions in AGENT.md.

Present the complete audit report and proposed change log for my review.

Stop and wait for my approval before implementing any corrections.

After approval, apply corrections in manageable steps, verify the revised documents and record the actual changes in CHANGELOG.md. Do not record proposed changes as completed changes.