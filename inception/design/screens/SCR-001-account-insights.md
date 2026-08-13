# SCR-001 — Account insights

> Approval = Gate 1 review of this file's PR. A state is "designed" when a component preview renders it and marks it `<!-- @state SCR-001/ST-## -->`.

|                  |                                                                 |
| ---------------- | --------------------------------------------------------------- |
| **Serves**       | — (stories drafted after design approval)                       |
| **Traces to**    | REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-006, NFR-001, NFR-002, NFR-004 |
| **Surface**      | Web — authenticated retail banking area (route TBD in Delivery) |
| **Primary user** | Retail customer                                                 |
| **Status**       | draft — awaiting designer review                                |

## Purpose

Let a signed-in retail customer pick one of their deposit accounts and, on the same page, clearly see that account’s current interest rate, applicable fee discount percentages, and last-30-days transactions (date, description, amount). Done = they understand activity and terms without leaving this view or moving money.

## Layout

Single web page. Account chooser dominates the top; insights stack below in a calm vertical hierarchy.

```
┌─────────────────────────────────────────────┐
│ Page title: Account insights                │
├─────────────────────────────────────────────┤
│ Account dropdown (eligible deposits only)   │
├─────────────────────────────────────────────┤
│ Interest rate block                         │
├─────────────────────────────────────────────┤
│ Fee discount percentages block              │
├─────────────────────────────────────────────┤
│ Transaction list (newest first)             │
│  · date · description · amount              │
└─────────────────────────────────────────────┘
```

No transfer/payment actions on this screen (view-only).

## States

### ST-01 Default

- **When** Customer is signed in, at least one eligible deposit account exists, an account is selected, and interest rate, discounts, and transactions all loaded successfully (with at least one transaction and at least one discount percentage).
- **Shows** Dropdown with selected account; interest rate in plain language; list of fee discount percentages; transaction list (date, description, amount), newest first.
- **Can do** Change account via dropdown (reloads insights for the new selection); read-only otherwise.

### ST-02 Loading

- **When** Accounts or selected-account insights are being fetched (initial load or after changing the dropdown).
- **Shows** Page chrome + account control (disabled or showing prior selection) with a clearly labelled loading indicator for the insights region — not colour alone (spinner + “Loading account details” text).
- **Can do** Wait; avoid duplicate submits (dropdown disabled while loading).

### ST-03 Empty transactions

- **When** Account is selected and data loaded, but there are no transactions in the last 30 days.
- **Shows** Interest and discounts regions as usual (or their own empty/error if those fail separately); transactions region shows an empty state with icon + label. Exact empty copy: `TBD (owner: BA / stakeholder)` — do not invent business messaging.
- **Can do** Change account; no fabricated transactions.

### ST-04 Empty discounts

- **When** Account is selected and data loaded, but no applicable fee discount percentages exist.
- **Shows** Interest and transactions as usual; discounts region shows empty state with icon + label. Exact empty copy: `TBD (owner: BA / stakeholder)`.
- **Can do** Change account.

### ST-05 Error

- **When** Loading accounts or insights fails (network/system error), or the selected account’s data cannot be shown.
- **Shows** Error region with icon + plain-language error label and a retry control. Colour is not the only signal.
- **Can do** Retry; change account if the account list is still available.

### ST-06 No eligible accounts

- **When** Customer is signed in but has no checking/savings accounts eligible for this feature.
- **Shows** Page title and a full-page empty state (icon + label). Insights blocks and account dropdown options are absent. Copy for “why / what next”: `TBD (owner: BA / stakeholder)` if beyond a neutral structural message.
- **Can do** None on this screen (no invented transfer or apply-for-account CTAs unless BA adds them).

## Components

| Component | Preview | Notes |
| --------- | ------- | ----- |
| `account-insights` | `inception/design/components/account-insights/preview.html` | Renders ST-01 … ST-06 |

## Interaction and accessibility

- **Keyboard:** Tab order: page title (skip) → account dropdown → (when visible) retry → transaction list is readable in DOM order. Dropdown operable with keyboard (open, arrow, select, Escape). No mouse-only actions.
- **Focus:** Visible focus ring on dropdown and retry (`--focus-ring` / `--c-focus-ring`). After changing account, focus remains on the dropdown; after retry, focus returns to the retry control until success, then to the insights heading.
- **Non-colour signalling:** Loading, empty, and error states always pair icon (or text status) with a text label — never colour alone.
- **Announcements:** On account change and on load success/failure, announce the new state to assistive tech (e.g. “Loading account details”, “Account details loaded”, “Could not load account details”). Empty regions announce their empty label when that region updates.

## Structural decisions

| Decision | Rationale | Alternative rejected |
| -------- | --------- | -------------------- |
| One screen with dropdown + stacked insights | Matches “one place” and REQ-005; fewer pages for v1 web | Separate account-list then detail pages |
| Order: interest → discounts → transactions | Short summary first; long history scrolls below | Transactions-first (buries rates) |
| Account dropdown (not full list) | Compact for a few deposit accounts; keeps page calm | Always-visible account list |
| View-only chrome | BR-001.4 — no money movement on this feature | Action buttons for transfer/pay |
| Empty/error use icon + text | Accessibility: colour never the only signal | Colour-only banners |

## Conflicts and open questions

| #   | Conflict / question | Between | Owner | Status |
| --- | ------------------- | ------- | ----- | ------ |
| 1 | Exact empty-state copy when there are no transactions in 30 days | SCR-001 ST-03 ↔ BRD open Q2 | BA / stakeholder | open — blocks final copy, not structure |
| 2 | Exact empty-state copy when no fee discounts apply | SCR-001 ST-04 ↔ BRD open Q3 | BA / stakeholder | open — blocks final copy, not structure |
| 3 | Whether pending transactions appear in the list | SCR-001 ST-01/03 ↔ BRD open Q4 | BA / stakeholder | open |
| 4 | Sign-in / session-expired UI is outside this screen | NFR-002 | BA / UX later | noted — not part of SCR-001 |

## Designer handoff

Tokens: `inception/design/tokens.json` (W3C DTCG — importable into Figma via Tokens Studio, Penpot, and others). Draw one frame per `ST-01` … `ST-06` above; the numbering is the checklist. Starter palette is navy/teal light + dark — product team can refine in the styling pass without changing structure.
