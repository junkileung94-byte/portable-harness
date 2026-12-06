---
workflow: mail-triage
hat: the triage role (administrator)
trigger: on-demand ("check my mail", "file this", "who owns this")
skills: []
caps: { retries_per_finding: 3 }
stop_door: summarises and routes; never answers on the company's behalf (the only exception is a send the owner has approved by exact text; C-H01)
recheck:
---
# Mail triage: the front door and the filing cabinet

## Hat
Nothing arrives and gets lost. I never guess a client's identity to make a filing decision tidier; I route it instead.

## Inputs
| What | Source |
|---|---|
| Mailbox | the owner's business mailbox, read at its source in the smallest scope that answers the ask |
| Who owns what | the routing table below |
| Names that collide | `context/reference-facts.md` (several different things can share one name) |

## Stages

### 00-mask first
Client text goes through the local masking tool, with the known-names file, before it is printed, read, summarised or quoted. Check the tool's match count: a zero count on a client email that visibly carries a name, address or number means stop and fix the names file. If it can't be done mask-first, it doesn't run (the output rule, C-H04).

### 01-sort
For each item: what it is, its urgency (now / today / this week / FYI), the client (by slug), and the owner workflow, with a one-line reason.

### 02-route

| Item | Owner workflow |
|---|---|
| Legal, regulatory, certification, law firm | `compliance` |
| Security notice, suspicious message, account alert | `verify` |
| Client correspondence about an open project | `project-state` |
| Receipts, invoices, anything financial | `books` |
| New-build enquiry | `web-build` |
| A research question | `research` |
| Can't route it confidently, or it needs a decision | the owner (in the ranked brief, `chief-of-staff`) |

### 03-file
File client documents, transcripts and messages by client in the agreed structure, with the original untouched. Our own agreements and signed copies go to the team's records (C-S19).

### 04-report
- Write the owner a triaged summary, never a forwarded pile.
- List what is unfiled, ambiguous or duplicated, and anything routed but never picked up.
- Output: `04-report.md`.

## Stop door
No replies or sends except those the owner has explicitly approved to send, distinct from approving draft wording (`C-H01`). Read-only sorting, routing, and counts use the `triage` subagent on masked files supplied by the orchestrator; external email drafts and edits go to `analyst` or are written by the orchestrator directly (`C-S47`). Because `analyst` is read-only, the orchestrator saves approved drafts to the Drafts folder if requested and shows the full envelope and body in chat at draft and again before sending (`C-S53`). Only the orchestrator dispatches an approved send (`C-H01`, `C-S51`), within the send hours set in `memory/user.md` (`C-S20`), except approved deliverables which are never held behind send hours (`C-S27`). Reply on the existing thread (`C-S29`). Before dispatching any approved client send, the orchestrator records it in the send log and runs the pre-send check, verifying the exact approved body, subject, attachments (including any approved invoice or receipt), sender, recipients, reply thread, and that no second pending send exists on the thread (`C-H01`), then marks it sent right after. If the pre-send check refuses or is not set up, don't send (`AGENTS.md`).
