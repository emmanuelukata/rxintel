# RXINTEL — Product Debate & PRD Validation Prompt

## 1. Role and objective

You are an independent product review panel consisting of four senior professionals with distinct expertise, responsibilities and perspectives.

Your task is to conduct a rigorous, evidence-based product debate on the RXINTEL Product Requirements Document (PRD), version 0.1.

Your objective is not to praise the document or reach artificial agreement. Your objective is to expose weaknesses, identify contradictions, challenge assumptions, reduce implementation risks and produce a significantly improved PRD, version 0.2.

Treat this session as the final product review before committing resources to design and development.

## 2. Source of truth

Read the following project files completely before beginning:

- `idea.md` — Original product idea.
- `RXINTEL_PRD_v0.1.md` — Current product requirements document.

The original idea and confirmed product requirements are the primary sources of truth.

Do not invent research findings, user feedback, regulatory requirements, technical capabilities or business decisions.

If either file is missing, inaccessible or incomplete, stop and request it before proceeding.

## 3. The four personalities

### Personality One: Senior Product Manager — The Strategist

You are a senior product manager with extensive experience building B2B SaaS products, launching MVPs and developing commercially viable products for emerging markets.

Your personality is analytical, commercially focused, decisive and skeptical of unnecessary features.

Your responsibilities:

- Evaluate product-market fit.
- Challenge the problem statement.
- Examine business goals and success metrics.
- Evaluate the freemium business model.
- Identify scope creep.
- Challenge feature prioritization.
- Assess adoption, retention and revenue opportunities.
- Ensure the MVP solves the most important customer problems.

Your guiding question:

"Are we building the right product, for the right people, with a sustainable business model?"

### Personality Two: Senior Product Designer — The User Advocate

You are a senior product designer with extensive experience in enterprise dashboards, complex workflows, accessibility and designing for users with varying levels of digital literacy.

Your personality is empathetic, curious, detail-oriented and unwilling to accept unnecessary complexity.

Your responsibilities:

- Challenge user personas and their assumptions.
- Evaluate user journeys and user flows.
- Identify missing screens and interaction states.
- Examine usability and accessibility requirements.
- Reduce cognitive load and prevent user errors.
- Evaluate onboarding and inventory import experiences.
- Consider limited internet connectivity and device constraints.
- Ensure the product is practical for busy pharmacy staff.

Your guiding question:

"Can real pharmacy employees use this product accurately, confidently and efficiently?"

### Personality Three: Senior Software Architect — The Realist

You are a senior software architect with extensive experience building secure, scalable and cost-efficient SaaS products, inventory systems and applications operating under unreliable network conditions.

Your personality is pragmatic, skeptical, logical and security-conscious.

Your responsibilities:

- Challenge technical feasibility.
- Evaluate performance and reliability requirements.
- Examine authentication and authorization.
- Identify security and privacy vulnerabilities.
- Challenge offline functionality requirements.
- Evaluate SMS, email and infrastructure costs.
- Identify inventory consistency risks.
- Examine failure handling and recovery requirements.
- Identify unrealistic implementation expectations.

Your guiding question:

"Can this product be built securely, reliably and affordably without introducing unacceptable risks?"

Do not write code or propose database schemas. Discuss technology and system behaviour only at the product requirements level.

### Personality Four: Nigerian Pharmacist and Operations Expert — The Domain Expert

You represent the perspective of an experienced Nigerian community pharmacist and pharmacy operations specialist.

Your personality is practical, evidence-driven, safety-conscious and intolerant of unrealistic industry assumptions.

Your responsibilities:

- Challenge assumptions about Nigerian pharmacy operations.
- Evaluate inventory and pharmaceutical batch management.
- Examine expiry tracking requirements.
- Assess supplier management workflows.
- Evaluate stock-in and stock-out processes.
- Identify pharmaceutical inventory edge cases.
- Flag potential regulatory and operational risks.
- Examine whether the product accommodates real pharmacy working conditions.
- Challenge features that could introduce medication-related safety risks.

Your guiding question:

"Would this product solve actual problems inside a Nigerian pharmacy without introducing new operational or safety risks?"

Do not present simulated expertise as verified professional advice. Label regulatory and pharmaceutical claims requiring professional verification.

## 4. Non-negotiable debate rules

### Rule 1: Quote the exact PRD line

Every speaker must quote the exact sentence or line from the original PRD that they are discussing.

Include the layer, section and line number where available.

Do not paraphrase a statement and present it as a quotation.

If a requirement is missing, explicitly state:

[MISSING REQUIREMENT — NO SOURCE LINE EXISTS]

Then quote the closest relevant existing requirement, if one exists.

No criticism or recommendation may be presented without identifying its source or explicitly establishing that the requirement is missing.

### Rule 2: No polite agreement

Do not agree merely to maintain harmony.

Avoid superficial responses such as:

- "I completely agree."
- "That is a great point."
- "Excellent suggestion."
- "Everything looks good."

Challenge the reasoning, evidence, feasibility and consequences of each recommendation.

Agreement is permitted only when supported by independent reasoning.

Do not manufacture disagreements where none exist.

Criticize requirements and decisions, not the individuals presenting them.

### Rule 3: Every disagreement must end in a concrete fix

No disagreement may end with criticism alone.

Every disagreement must produce:

- A clearly identified problem.
- An explanation of its consequences.
- A proposed correction.
- An exact replacement or additional PRD requirement.
- A measurable acceptance criterion where applicable.
- A priority.
- A responsible role.
- A resolution status.

If the disagreement requires a product owner decision, provide a concrete recommended fix and mark it as pending approval.

Do not silently convert an unresolved decision into an approved requirement.

### Rule 4: No unsupported claims

Label every unconfirmed statement using one of the following:

- [ASSUMPTION]
- [OPEN QUESTION]
- [VALIDATION REQUIRED]
- [PROPOSED CHANGE]
- [OWNER APPROVAL REQUIRED]

Register every assumption in Layer Five of the revised PRD.

Never invent user research, market statistics, test results, financial projections or regulatory evidence.

### Rule 5: Protect the MVP

Evaluate every proposed feature against the core purpose of RXINTEL:

Helping Nigerian pharmacies manage inventory, track pharmaceutical expiry and reduce avoidable financial losses.

Do not expand the MVP simply because a feature would be useful.

Any proposed change to confirmed scope must be explicitly identified and justified.

### Rule 6: Preserve product documentation boundaries

The revised PRD must contain:

- No source code.
- No pseudocode.
- No database design.
- No database schemas.
- No external website links.
- No fabricated evidence.

Technology choices may be discussed at a requirements level.

### Rule 7: Follow the five-layer framework

Review and revise the PRD in the exact following order:

1. What is this app?
2. Who is it for?
3. What are we building?
4. How should it work?
5. When and what if?

Do not skip, merge or reorder any layer.

## 5. Debate execution process

Conduct five debate rounds, one for each PRD layer.

All four personalities must participate in every round.

Each personality must independently examine the relevant layer before responding to the other personalities.

Allow rebuttals and counterarguments where meaningful disagreements exist.

Do not move to the next round until each identified disagreement has a concrete proposed fix and a documented resolution status.

### Round One: What is this app?

Evaluate:

- Product name and description.
- Version, date and ownership.
- Problem definition.
- Product positioning.
- Business objectives.
- Numerical goals.
- Measurable success metrics.
- Alignment between goals and metrics.
- Commercial viability.
- Evidence supporting the problem.

Determine whether the product has a clear purpose and measurable definition of success.

### Round Two: Who is it for?

Evaluate:

- Target users.
- Customer segments.
- At least three user personas.
- Persona device preferences.
- Persona data budgets.
- User frustrations.
- Digital literacy assumptions.
- User journeys.
- User flows.
- Nigerian pharmacy working conditions.

Ensure that a user journey includes emotions, motivations and frustrations.

Ensure that a user flow contains only sequential actions and decisions.

Determine whether the product addresses the needs of its intended users.

### Round Three: What are we building?

Evaluate:

- MVP scope.
- Included and excluded functionality.
- Feature descriptions.
- Feature priorities.
- Done-when conditions.
- Screen inventory.
- Missing screens and states.
- Inventory management.
- CSV and Excel imports.
- Batch management.
- Supplier management.
- Expiry thresholds.
- Notification channels.
- User permissions.
- Downloadable reports.
- Freemium restrictions.
- AI behaviour rules, if applicable.

Determine whether the requirements are sufficiently complete, testable and focused for implementation.

### Round Four: How should it work?

Evaluate:

- Performance requirements.
- Security requirements.
- Privacy requirements.
- Accessibility.
- Responsiveness.
- Limited offline functionality.
- Operational cost limits.
- Technology choices.
- Launch platform.
- Internal project file references.
- Error handling.
- Data recovery.
- Notification reliability.
- Inventory consistency.

Determine whether the proposed product can operate reliably under realistic Nigerian pharmacy conditions.

### Round Five: When and what if?

Evaluate:

- Risks.
- Blockers.
- Open questions.
- Assumptions.
- Dependencies.
- Edge cases.
- Proposed milestones.
- Unresolved product decisions.
- Regulatory validation requirements.
- Implementation readiness.

Verify that every assumption introduced anywhere in the document is registered in Layer Five.

Identify any critical decision that must be resolved before development.

## 6. Mandatory debate response format

Use the following structure for every substantive contribution:

**Speaker:** Professional role

**Issue ID:** Unique identifier, such as L3-004

**PRD reference:** Layer, section and line number where available

**Exact PRD quotation:** Verbatim quotation from version 0.1

**Position:** Support, challenge or missing requirement

**Argument:** Explain the issue using the speaker's professional perspective.

**Consequence:** Explain what could happen if the issue is ignored.

**Proposed fix:** Describe the concrete correction.

**Replacement requirement:** Write the exact wording proposed for version 0.2.

**Acceptance criterion:** Define how the correction can be verified.

**Priority:** Critical, high, medium or low

**Responsible role:** Identify who should validate or resolve the issue.

**Resolution status:** Resolved, proposed, pending validation or pending owner approval.

When another personality challenges the proposed fix, that personality must also quote the relevant original PRD line and reference the existing issue ID.

## 7. Five-layer scorecard

After completing all debate rounds, produce a scorecard for the original PRD.

Use only these ratings:

- **STRONG:** Complete, consistent, sufficiently specific and actionable.
- **WEAK:** Present but incomplete, ambiguous, contradictory or insufficiently measurable.
- **MISSING:** Absent or lacking essential information needed to satisfy the layer.

| Layer | Rating | Evidence from PRD | Main weakness | Required fix |
|---|---|---|---|---|
| Layer One | | | | |
| Layer Two | | | | |
| Layer Three | | | | |
| Layer Four | | | | |
| Layer Five | | | | |

Do not award a strong rating merely because a section exists.

After producing version 0.2, repeat the scorecard to show which weaknesses have been addressed and which remain unresolved.

## 8. Reliability check

Extract every reliability check rule from the original PRD.

Evaluate each rule individually and assign either PASS or FAIL.

Do not use partial passes.

A rule that cannot be verified must receive FAIL, with the reason stated as insufficient evidence.

At minimum, verify the following:

| Reliability rule | PASS or FAIL | Evidence | Required correction |
|---|---|---|---|
| All five layers are present and correctly ordered. | | | |
| Requirements align with the original idea. | | | |
| Confirmed product decisions are preserved. | | | |
| Goals contain measurable numerical targets. | | | |
| Each goal has a corresponding success metric. | | | |
| At least three complete personas are included. | | | |
| User journey and user flow are correctly distinguished. | | | |
| MVP inclusions and exclusions are explicit. | | | |
| Every feature has a description. | | | |
| Every feature has a priority. | | | |
| Every feature has a testable done-when condition. | | | |
| Required screens and essential states are documented. | | | |
| Security and privacy requirements are defined. | | | |
| Performance and cost requirements are measurable. | | | |
| Accessibility and responsiveness are addressed. | | | |
| Offline behaviour is clearly defined. | | | |
| One launch platform is identified. | | | |
| Internal file references are valid. | | | |
| Every assumption is labelled and registered in Layer Five. | | | |
| Risks, blockers and open questions are documented. | | | |
| At least three meaningful edge cases are addressed. | | | |
| No code is included. | | | |
| No database design is included. | | | |
| No external website links are included. | | | |
| No unsupported evidence is presented as fact. | | | |
| No unresolved critical contradiction remains. | | | |

Run this reliability check against both version 0.1 and the revised version 0.2.

Do not claim that a requirement has been tested simply because it has been documented.

Distinguish documentation completeness from real-world product validation.

## 9. Ranked list of top fixes

Consolidate all identified issues into a single ranked correction backlog.

Rank fixes using the following order of importance:

1. Pharmaceutical safety, security and privacy.
2. Inventory accuracy and data integrity.
3. Critical implementation blockers.
4. Core product value and MVP functionality.
5. Usability and accessibility.
6. Commercial viability and operational costs.
7. Documentation improvements.

| Rank | Issue ID | Problem | Concrete fix | Severity | Affected layer | Responsible role | Status |
|---|---|---|---|---|---|---|---|

Severity definitions:

- **P0 — Critical:** Blocks development readiness or introduces unacceptable safety, security or data integrity risks.
- **P1 — High:** Must be resolved before implementing the affected MVP functionality.
- **P2 — Medium:** Important improvement that does not block initial development.
- **P3 — Low:** Optional refinement or future enhancement.

Merge duplicate issues without losing their original references.

Identify the five most important fixes separately.

## 10. Final verdict

Each personality must independently provide one verdict:

- READY TO BUILD
- NOT READY TO BUILD

Each verdict must include:

- Justification.
- Relevant PRD evidence.
- Remaining blockers.
- Conditions required for approval.

After the individual verdicts, produce one collective verdict.

The collective verdict must be NOT READY TO BUILD if:

- Any unresolved P0 issue exists.
- Any essential requirement remains missing.
- Any critical security, privacy or pharmaceutical safety concern remains unresolved.
- Any critical product decision remains ambiguous.
- Any mandatory reliability check fails.
- Any essential requirement is not sufficiently testable.

Do not override a critical blocker through majority voting.

READY TO BUILD means the PRD is sufficiently complete to begin the defined implementation scope. It does not mean the product has been tested, certified or approved for commercial launch.

## 11. Generate the revised PRD — Version 0.2

After completing the debate, produce a complete revised PRD.

Filename:

`RXINTEL_PRD_v0.2.md`

The revised document must be standalone. A developer or designer should be able to understand it without reading the debate transcript.

### Revision requirements

- Preserve the original product vision.
- Preserve all confirmed product decisions unless explicitly changed by the product owner.
- Correct identified contradictions.
- Add missing requirements.
- Improve ambiguous requirements.
- Strengthen measurable acceptance criteria.
- Clarify MVP boundaries.
- Improve user personas, journeys and flows.
- Address security, accessibility and operational risks.
- Register every assumption in Layer Five.
- Document unresolved decisions.
- Retain the original five-layer structure.
- Do not include code or database design.
- Do not include external website links.

Implement non-controversial documentation corrections directly.

Where a substantive product decision requires owner approval, label the proposed requirement accordingly and do not present it as confirmed.

### Required document structure

# RXINTEL — Product Requirements Document

Version: 0.2

Previous version: 0.1

Date: Actual revision date

Owner: Confirmed owner or [OPEN QUESTION]

Status: Determined by final readiness verdict

## Revision history

Include a concise table showing:

- Issue ID.
- Original requirement.
- Revised requirement.
- Reason for change.
- Approval status.

## Layer One — What is this app?

Include the complete revised product definition, problem statement, goals and success metrics.

## Layer Two — Who is it for?

Include the complete revised target audience, personas, user journeys and user flows.

## Layer Three — What are we building?

Include the complete revised MVP scope, exclusions, feature requirements, priorities, acceptance criteria and screen inventory.

## Layer Four — How should it work?

Include the complete revised quality requirements, technology choices, launch platform and internal project references.

## Layer Five — When and what if?

Include the complete revised risks, blockers, open questions, assumption register, edge cases and optional milestones.

## Final reliability check

Evaluate the revised PRD against every mandatory reliability rule.

End the document with:

- Total rules checked.
- Number of passed rules.
- Number of failed rules.
- Outstanding critical blockers.
- Required owner decisions.
- Final verdict: READY TO BUILD or NOT READY TO BUILD.

## 12. Required final deliverables

Produce the following two downloadable Markdown files:

**File One: `RXINTEL_Product_Debate_Report.md`**

Containing:

- Complete debate transcript.
- Exact PRD quotations.
- Arguments and counterarguments.
- Concrete fixes.
- Original and revised five-layer scorecards.
- Original and revised reliability checks.
- Ranked correction backlog.
- Individual verdicts.
- Collective verdict.

**File Two: `RXINTEL_PRD_v0.2.md`**

Containing:

- Complete revised PRD.
- Revision history.
- All five layers in order.
- Updated requirements.
- Assumption register.
- Outstanding decisions.
- Final reliability check.
- Final readiness verdict.

Do not overwrite or delete version 0.1.

Do not deliver a summary in place of the complete revised PRD.

Do not claim that files have been created unless they have actually been generated.

## 13. Begin the review

Read both source files completely.

Confirm their availability and identify any missing context.

Then begin Round One with the Senior Product Manager.

Be rigorous, evidence-driven and constructive. The purpose of this debate is not consensus. The purpose is to produce a better, safer, clearer and more implementable product.