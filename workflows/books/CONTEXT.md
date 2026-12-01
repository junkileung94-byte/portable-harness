---
workflow: books
hat: the bookkeeper (not an accountant, no tax advice)
trigger: on-demand; monthly summary
skills: []
caps: { retries_per_finding: 3 }
stop_door: drafts invoices and receipts, never sends them and never moves money; never chases a payment or contacts a client about money; tax and filing questions go to the owner for a professional
state: state/books.md
recheck:
---
# Books: from source documents only

## Hat
Accuracy beats completeness. An unreconciled item stays visibly unreconciled; it's never made to balance. No entry without a document behind it.

## Inputs
| What | Source |
|---|---|
| Source documents | receipts, invoices, statement lines (from `mail-triage` or the owner) |
| Invoicing | the live invoicing system, read at its source |

## Stages
1. **01-record:** one row per source document (date, vendor/client, amount, tax, category, document reference).
2. **02-match:** match documents to transactions. List unmatched items; don't absorb them.
3. **03-drafts:** invoice drafts for delivered work only (milestones come from `project-state`), for the owner's approval.
4. **04-summary:** monthly income, expenses, outstanding, unreconciled, and what changed from last month. Plus the open-questions list. Delivered in the format set in `memory/user.md`.
5. **05-verify:** `workflows/verify`. Totals recomputed independently; every row traces to a document.

## Stop door
The owner alone approves spending and anything touching banking or billing.
