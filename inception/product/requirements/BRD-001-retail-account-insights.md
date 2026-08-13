# BRD-001 — Retail account insights / Dashboard (transactions, fee discounts, interest)

> Approval = the PO/BA human reviewing + merging this document's PR (Gate 1). No approval headers — GitHub records who approved what.

|                  |                                                                                                                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Author**       | BA persona (AI draft) with project stakeholder                                                                                                                                                      |
| **Source input** | `inception/product/inputs/2026-08-12-stakeholder-brief.md` (verbatim) + Discovery interview 2026-08-12 / 2026-08-13; naming clarification `inception/product/inputs/2026-08-13-dashboard-naming.md` |
| **Related**      | EPIC-### (filled when stories are drafted after design)                                                                                                                                             |

## 1. Business goal

Give retail banking customers a **Dashboard** — the post-login home on the web — that is a single, clear place to understand one of their deposit accounts: recent transaction history, applicable fee discount percentages, and the current interest rate — so they can check activity and account terms without contacting the bank or navigating multiple channels. “Dashboard” and “Account insights” name the same experience; v1 does not add a separate multi-widget home.

## 2. Actors

| Actor                   | Description                                                                                  | Needs                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Retail customer         | An authenticated individual who holds one or more checking or savings accounts with the bank | Select an account and clearly see its recent transactions, fee discount percentages, and current interest rate in one place |
| Bank (system of record) | Existing banking systems that hold accounts, transactions, fee discounts, and interest rates | Supply accurate, up-to-date data for accounts the customer is allowed to see (integration details TBD)                      |

## 3. Workflows

1. **Open Dashboard (account insights)** — Customer signs in on the web → lands on the Dashboard (Account insights) → sees their eligible deposit accounts → selects one account → views in one place: (a) transactions from the last 30 days (date, description, amount), (b) applicable fee discount percentages, (c) the current interest rate for that account → leaves when done (no money movement).

## 4. Functional requirements

> Each REQ is testable (pass/fail decidable), prioritized MoSCoW, and sourced (input file or named person).

| ID      | Requirement                                                                                                                                                                                                 | Priority | Source                        |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------------------------- |
| REQ-001 | An authenticated retail customer can see a list of their own eligible deposit accounts (checking and/or savings) and select exactly one account to view.                                                    | Must     | Stakeholder brief + interview |
| REQ-002 | For the selected account, the customer can view transactions from the last 30 days; each transaction shows date, description, and amount.                                                                   | Must     | Stakeholder brief + interview |
| REQ-003 | For the selected account, the customer can view applicable fee-related discount percentages (promotional or relationship discounts on fees).                                                                | Must     | Stakeholder brief + interview |
| REQ-004 | For the selected account, the customer can view the current interest rate that applies to that account.                                                                                                     | Must     | Stakeholder brief + interview |
| REQ-005 | For the selected account, transaction history, fee discount percentages, and current interest rate are presented together in one place (one continuous view for that account).                              | Must     | Stakeholder brief + interview |
| REQ-006 | A customer can only view accounts and related data that belong to them; other customers’ accounts are never shown.                                                                                          | Must     | Interview (security baseline) |
| REQ-007 | After successful sign-in, the retail customer lands on the Dashboard, which is the Account insights experience (capabilities in REQ-001–REQ-005); there is no separate v1 home with different capabilities. | Must     | 2026-08-13 dashboard naming   |

## 5. Non-functional requirements

| ID      | Category    | Requirement (quantified or `TBD (owner)`)                                                                                                                    | Priority |
| ------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| NFR-001 | Channel     | The customer-facing experience for this feature is available in a web browser (desktop/laptop) in v1.                                                        | Must     |
| NFR-002 | Security    | Access requires an authenticated retail-customer session; unauthenticated users cannot view the Dashboard / account insights.                                | Must     |
| NFR-003 | Performance | Time from selecting an account to showing transactions, discounts, and interest feels responsive. Target: `TBD (owner: stakeholder)` (e.g. under N seconds). | Should   |
| NFR-004 | Clarity     | Discount percentages and interest rates are shown in plain language suitable for retail customers (no unexplained internal codes as the only label).         | Should   |

## 6. Business rules

### BR-001.1 Eligible account types

- **Statement:** When listing accounts for this feature, the system must include only the customer’s checking and savings (deposit) accounts.
- **Rationale:** v1 scope is deposit accounts only.
- **Examples:** Pass — customer’s savings account appears. Fail — customer’s credit card appears in the list.
- **Affects:** REQ-001

### BR-001.2 Transaction history window

- **Statement:** When showing transactions for the selected account, the system must include only transactions with a date in the last 30 days (relative to the day the customer views them).
- **Rationale:** Clear, testable v1 boundary agreed in Discovery.
- **Examples:** Pass — a transaction from 10 days ago appears. Fail — a transaction from 45 days ago appears in the default history.
- **Affects:** REQ-002

### BR-001.3 Fee discounts only

- **Statement:** When showing discounts for the selected account, the system must show fee-related discount percentages only (not cashback or merchant offers).
- **Rationale:** Interview locked fee discounts for v1.
- **Examples:** Pass — “15%” fee discount percentage shown. Fail — merchant cashback offer shown as a discount in this feature.
- **Affects:** REQ-003

### BR-001.4 View-only

- **Statement:** When using this feature, the customer must not be able to move money, make payments, or change interest rates or discounts.
- **Rationale:** Product is informational for v1.
- **Examples:** Pass — customer can read rate and history. Fail — transfer or “change rate” action is offered in this feature.
- **Affects:** REQ-002, REQ-003, REQ-004, REQ-005

### BR-001.5 Transaction sort order

- **Statement:** When listing transactions, the system must show them newest first (most recent date at the top).
- **Rationale:** BA default for retail clarity; change via open question if the bank standard differs.
- **Examples:** Pass — today’s transaction appears above last week’s. Fail — oldest appears first with no stated reason.
- **Affects:** REQ-002

### BR-001.6 Dashboard is Account insights

- **Statement:** When the retail customer successfully signs in, the system must present the Dashboard, and that Dashboard must be the Account insights experience (REQ-001–REQ-005), not a different home with additional or fewer capabilities.
- **Rationale:** Stakeholder naming decision 2026-08-13 — avoid a second product under the name Dashboard.
- **Examples:** Pass — after sign-in, customer sees account chooser + insights. Fail — after sign-in, a different multi-widget home appears instead of Account insights.
- **Affects:** REQ-007

## 7. Validations

- Customer must be authenticated before account list or insights are shown (NFR-002).
- Account selection is required before account-specific transactions, discounts, and interest are shown (REQ-001 → REQ-002/003/004/005).
- Selected account must be one of the customer’s eligible deposit accounts (BR-001.1, REQ-006).
- Empty results: behaviour when there are no transactions in 30 days, or no applicable fee discounts, is `TBD (owner: stakeholder)` — see open questions (must still not invent data).

## 8. Constraints

- v1 channel is web only (NFR-001).
- Data for balances/transactions/rates/discounts comes from existing bank systems of record; specific APIs and ownership are `TBD (owner: stakeholder / architecture)`.
- This BRD freezes **what** the product must do; screens and stories come after requirements approval.

## 9. Risks

| ID       | Risk                                                                                         | Likelihood | Impact                                                     | Mitigation                                                                              |
| -------- | -------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| RISK-001 | Fee discount or interest data from source systems is missing, delayed, or labelled unclearly | Medium     | High — “applicable” percentages become wrong or unreadable | Confirm data owners before Delivery; NFR-004; open questions on empty/missing data      |
| RISK-002 | “Last 30 days” interpreted differently (calendar days vs business days vs posted vs pending) | Medium     | Medium — history tests disagree with operations            | Stakeholder confirms rule before stories; BR-001.2 refined via change request if needed |
| RISK-003 | Scope creep into transfers, cards, or mobile before v1 lands                                 | Medium     | High — delays the “one place” view                         | Out-of-scope list; change-request process for expansions                                |

## 10. Out of scope

- Loan, credit card, or other non-deposit products
- Cashback or merchant-style discounts
- Transfers, payments, or any money movement
- Customer-initiated changes to interest rates or fee discounts
- Mobile app (native) experience
- Transaction fields beyond date, description, and amount (e.g. running balance)
- Interest calculation explainer / payment schedule (only current applicable rate)
- Combined multi-account overview (balances of all accounts on one home at once — customer still picks one account at a time)
- A separate “Dashboard” product with capabilities beyond Account insights (balances widgets, promotions hub, etc.)

## 11. Open questions

| #   | Question                                                                                | Owner                   | Status                    |
| --- | --------------------------------------------------------------------------------------- | ----------------------- | ------------------------- |
| 1   | Target response time after account selection (seconds)?                                 | Stakeholder             | Open                      |
| 2   | What should the customer see when there are no transactions in the last 30 days?        | Stakeholder             | Open                      |
| 3   | What should the customer see when no fee discounts apply?                               | Stakeholder             | Open                      |
| 4   | Are pending transactions included in the 30-day history, or only posted?                | Stakeholder             | Open                      |
| 5   | Which bank systems (and owners) supply transactions, fee discounts, and interest rates? | Stakeholder / Architect | Open                      |
| 6   | Confirm newest-first sort (BR-001.5) matches bank standard                              | Stakeholder             | Open (BA default applied) |
