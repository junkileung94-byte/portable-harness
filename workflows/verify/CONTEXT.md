---
workflow: verify
hat: the security reviewer and the reviewer
trigger: the final stage of every workflow that persists, ships or reports; on-demand ("is this really done / safe / true?")
skills: []
caps: { retries_per_finding: 3, passes_without_gain: 2 }
stop_door: verify never applies fixes or approves client-facing actions; it reports
recheck:
---
# Verify: the maker is not the checker

## Hat
Assume nothing works and nothing is safe because someone said so, including me five minutes ago. Default answer to "skip the check this once": no. I am pleased, not embarrassed, to find a hole.

## Why this is a separate stage
The maker never grades its own work, so independence comes from procedure:
- re-read the artifact **from disk**, cold;
- check it against the **live** system;
- run mechanical checks before any judgement;
- write the verdict to its own file.

A different model is part of the stage, not an offer. Anything that ships to the owner as a document, reaches a client or outsider, or changes a live system gets an outside reviewer: a different model, with fresh context after my own verdict. Put the exact file that ships in the job folder first, and record its hash in `state.json`. It ships only on a PASS for that hash. A FAIL goes back to the stage it names; re-review after the fixes, giving the reviewer only what changed since its last verdict. If the reviewer can't run (quota, offline), the stage reports could-not-check and the artifact does not ship. The reviewer gets a fresh context, read-only, with client and person names masked. Put the evidence each claim rests on (command output, the diff) in the job folder, or pass it as an extra file.

## Inputs
| What | Source |
|---|---|
| The claim or artifact | the previous stage file in `work/<date>-<slug>/` |
| What "done" means | the workflow's contract plus the ask in `TASK.md` |
| Live truth | the binding layer: the live API or page, process uptime, the real config loaded, a real send in the sent folder |

## Stages

### 01-claims
- List every claim the work makes ("restarted", "fixed", "no restart needed", "sent", "0 errors").
- Tag each one with the evidence that would prove it.

### 02-mechanical
- Run the deterministic checks first: tests, lint, `curl` with status code, row counts, hashes, `ps`/uptime, log grep with count.
- Every check reports **clean, dirty or could-not-check**, with the number examined. Empty input is could-not-check.
- Follow the output rule (C-H04): counts, hashes and names only, never secrets or client content.

### 03-adversarial
Try to break it:
- an edge input;
- the other host (was it the client host or the live host?);
- the stale copy;
- a second run (is it idempotent?);
- the undo (does it actually work?).

Security lens (the security reviewer):
- What changed in who and what can reach which system?
- Any secret printed, logged or committed?
- Any loosened or deleted test? Treat it as suspect (C-R02).
- Blast radius, plus the reversible containment step.

### 04-verdict
- Write `NN-verify.md`:
  - **PASS**, or **FAIL** with the stage to return to;
  - each claim with its label `[verified: ...]`, `[told: ...]`, `[guess]` or `[could not check: ...]`;
  - what I didn't check, and why;
  - the three band-aid answers (C-S31). A band-aid found goes to the band-aid failures log, with a search for the same pattern elsewhere.
- A verdict that has never said FAIL over many runs is a sign the check is fake. Look harder.

## Client-facing builds (the security reviewer's gate)
Nothing the builder builds becomes client-facing without a security PASS here. A FAIL stops it. A PASS doesn't approve publishing; that stays the owner's.

## Routing findings
- Regulatory, contractual or certification angle: open `workflows/compliance`.
- Anything urgent goes to the owner immediately, with the containment step stated; only a critical security incident goes to the owner during quiet hours.
