1 Quote one line from your PRD that, if deleted, would force the agent to guess. What would it
guess?
"desktop-first web application (no native mobile/desktop apps at launch)"
it would guess the platform we're to build for first.

2 Quote your user journey and your user flow. Explain the difference using your own app.

## User journeys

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

## User flow — First inventory import and expiry review (steps only)

1. Open RXINTEL and sign in or register as Owner.
2. Open Inventory and select Import.
3. Download the template or select a CSV/Excel file.
4. Map columns, select explicit date format, and validate rows.
5. Choose to correct invalid rows in-app/via download or explicitly confirm partial import of valid rows only.
6. View import summary (committed vs rejected counts) and open Inventory.
7. Open Expiry settings and save positive day thresholds (Owner, or explicitly permitted staff).
8. Open Expiry monitor, inspect affected batches, and quarantine/confirm removal if expired.
9. Open Reports (Owner or explicitly granted staff) and download the selected report.

There are mulitple user journey in my App, the Inventory, the Owner and sales person, while the user flow 


3 Pick one must have feature. Quote its done when condition. How would you check it is truly done?

**F10 In-app alerts** 
Show expiry and low-stock warnings inside RXINTEL
 "Eligible batches generate visible alerts; repeated evaluation does not duplicate alerts; users can mark alerts read; in-app alerts remain active even if external quotas or plan limits are reached."

 I will check it is truly done when the four conditions has been met, especially when there's a visible alert that users can see  and interact with.

4 Name two things you kept out of your PRD on purpose. Where does each one live instead, and
why?

I did not keep anything out, but i  kept idea of  the barcode as an upgrade after the MVP been lauched.

5 Quote your migration rule and your Git rule from agent.md. What could go wrong for your users
without each one?

"Git & migrations
- **Git:** Feature branches; task-scoped local commits only after checks pass. No push/merge to `main`, force-push, history rewrite, or branch deletion without owner approval. Never commit `.env` or secret files.
- **Migrations:** Prepare reviewed Prisma/SQL migrations after schema approval; explain impact/risks. Run local/staging migrations only with permission. Production requires explicit owner approval, verified pre-migration backup, and recovery plan; no independent reset/deletion."

The database of my users will not be properly saved and users will have issues synching and adding data.

6 Name one conflict your conflict audit found. Which file owns that topic now, and why that file?



7 Pick one skill. Explain its load when and skip when lines. What happens to your tokens if those
lines are removed?

# pharmacy-expiry-safety
It loads when there's an ineligiable batch and uncertain outcomes, and skips when it's not a safety issue but a UI issue.

I will Rapidly hits context limits / drains token budge if the load and skip lines are removed

8 Describe the non-happy path your sensitive skill handles. Walk through what the user sees.


9 Why is agent.md in the root folder and not in docs?

When an agent is initialized in a repository, its very first action is to scan the root directory to understand what kind of project it is looking at, and file at the root tells the agent: "These instructions apply to every single file and folder in this repository

10 Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules,
and what is one sewing recipe?

11 Name one decision where you chose differently from what the AI suggested. Why did you choose
that?

I choose web for desktop instead of native apps for easy adoption.

12 Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.
Nothing changed exactly, but two improvement in my idea are the barcode and ai intelligence.

The barcode helps in identifying stocks while the AI Intelligence helps to predict and expiry information by sending reminders and automated alert to owners. 