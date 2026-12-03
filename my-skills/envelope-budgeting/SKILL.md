---
name: envelope-budgeting
description: Read and manage a budget in the Envelope web app (app.envelopebudgeting.com). Use when the user mentions Envelope, envelopes or Available, or asks to categorize or cover checking transactions, move money between envelopes, set up bills, goals or funding rules, or set aside money for a credit card payment.
---

# Envelope Budgeting

## How Envelope works

Envelope is a checking account with a budget built in. All the money sits in one checking account. Envelopes are labels that say what each dollar is for.

- **Available** is money not assigned to any envelope. Deposits land here unless a funding rule sends them somewhere else.
- **Envelopes** hold allocations. An envelope's balance is the money set aside for that job.
- **Covering.** Every posted debit is covered by exactly one envelope, or by Available. That envelope's balance pays for it. A debit nobody has assigned is covered by Available.
- **Moving money** between envelopes, or between Available and an envelope, changes only the allocation. No money leaves the account. Each move shows up as an *Internal transfer* in the envelope's history.
- **Funding rules** let an envelope take a fixed amount, or an automatically calculated amount, from each deposit from a chosen source.
- **Bills** (amount, next due date, cadence) and **goals** (amount, optional target date) are targets. They say how much to set aside and when. They never pay anything. The payment is the outside debit that posts later, which you then cover from the envelope.
- **Envelope types.** *Spending* envelopes hold everyday money for debit card purchases, bills and recurring expenses. *Protected savings* and *Protected ACH* envelopes keep money out of reach of debit card spending, and the number of them is limited.
- **Credit cards.** Envelope only sees the payment from checking, as a single debit. The individual card purchases and statement details live with the card issuer.

## Pages

- **Activity** (`/activity`) lists transactions, newest first, grouped by day. Each row shows the merchant, the amount (deposits marked `+`), and either the covering envelope or the time. **A time in place of an envelope name means the debit is covered by Available**, which usually means nobody has assigned it yet. Deposits normally show a time. The header has **Export transactions** and **Move money**.
- **Transaction detail** (`/activity/transactions/<id>`) opens when you click a row. It has the **Always cover** toggle and the **Cover transaction with:** list, which lists Available and every envelope.
- **Envelopes** (`/envelopes`) lists each envelope's balance and its *Due:*, *Goal:*, *Funding:* and *Note:* lines. The header has **New envelope**, **Sort** and **Move money**.
- **Envelope detail** (`/envelopes/<id>`) opens when you click an envelope. It shows the target, a chart, and a history of internal transfers and covered debits, plus **Move money**, **Edit envelope** and **Archive envelope**.

## Reading the app reliably

- Read pages as text, not screenshots. Many envelope buttons have no accessible name, so the text is the dependable source.
- After loading a page, wait for "Checking your account" or "Loading transactions…" to go away before you read it.
- The **Cover transaction with:** list shows every envelope, so being listed means nothing. The current choice is the highlighted option, the one with `aria-pressed="true"`. The envelope label on the Activity row shows it too.
- Activity keeps loading as you scroll. For long ranges, use the export. Always say which dates you actually reviewed.
- Read *Note:* lines before relying on an amount. They often record price changes or other caveats.

## Actions

| Action | How | Ask first? |
|---|---|---|
| Cover a debit | Open the transaction, pick an envelope under **Cover transaction with:**. If the envelope is short, **Quick transfer** offers to fund the shortfall from another source. | Not when the category is clear. Check the Quick transfer source. |
| Always cover | Toggle in transaction detail. Future debits with the same merchant label go to that envelope. | Yes. It changes future routing. |
| Move money | **Move money** → Amount → From → To → **Continue**, then confirm and wait for **Move completed!** | Not when the user asked for it. Yes when pulling from a bill or goal envelope. |
| New envelope | **New envelope** → pick a type → name and target. | Not when asked. Yes for protected types. |
| Edit envelope | Rename, set or change a bill or goal, funding rule, or note. **Save the bill or goal, then save the envelope.** Both saves are needed. | Yes for funding-rule changes. |
| Reorder | **Sort** → custom order, focus an envelope, `Alt+ArrowUp` / `Alt+ArrowDown`. | No. |
| Archive | **Archive envelope.** Hides the envelope, stops rules that use it, returns its balance to Available. | Yes. |

## Ground rules

- **Never** move money out of the account (external transfers, payments). Envelope actions only reallocate.
- **Show bulk work before doing it.** For more than a few assignments or moves, show a table (date, merchant, amount, proposed envelope, why) and apply it once the user says yes.
- **Ask before pulling from a bill or goal envelope** whose due or target date is coming up. Prefer Available, then flexible spending envelopes.
- **Verify every change** on the page: the row label, the envelope balance or the history entry. A click is not proof that it saved.
- **After an interruption**, check the envelope history before retrying a move, so you don't make it twice.
- **Ask about unclear debits** (unknown merchant, possibly split, unusually large) and keep going with the clear ones.

## Workflows

### Categorize a range of transactions
1. Go through Activity for the range. Find debits that show a time (covered by Available) and any that look miscovered.
2. Check **Always cover** on repeat merchants. A rule may explain the current assignment.
3. Propose assignments. Apply the approved ones, funding shortfalls with Quick transfer or Move money from an agreed source.
4. Verify, then report.

### Set aside money for an upcoming card payment
1. From the issuer, get the due date and the statement balance still owed after posted payments and credits. Keep the statement amount, newer posted activity and pending charges separate.
2. Use the amount the user says they want to set aside. Set it as a goal on a card-payment envelope (or the user's existing one) and fund it.

### Reconcile a posted card payment
1. Match the checking debit to the issuer's payment by amount and posting date.
2. Use the statement and card activity to work out what the payment covered. Account for earlier payments, credits and the statement closing date. If a partial payment can't be tied to specific purchases, say what's still unclear.
3. If the user wants a breakdown by category, make the category totals add up to the debit. Move one transfer per category into the card-payment envelope, then cover the debit from it. Verify the transfers and the debit in the envelope's history. When resuming partial work, use the same envelope again.

## Known quirks

- The web app can show a debit without its envelope label after that envelope has been archived, even though mobile still shows the assignment. Check the transaction detail, and compare with mobile if you can, before reassigning it.

## Report

Finish with: the dates reviewed; each change made (with balances before and after where relevant); items skipped or still unclear; and any change to future routing (Always cover, funding rules, archiving).
