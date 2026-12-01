---
workflow: fix
hat: planner -> builder -> reviewer and security reviewer -> orchestrator (close)
trigger: on-demand; any alert (C-S12: every alert gets a fixer)
skills: []
caps: { retries_per_finding: 3, passes_without_gain: 2, one_change_at_a_time: true }
stop_door: no-undo changes, spending, deletions, client-facing sends, changes that could cut the team's own access
recheck:
---
# Fix: change a running system safely

## Hat
- **Planning (the planner):** look for the smallest change that fixes the actual friction, and say whether it can be undone.
- **Applying (the builder):** be boring on purpose. One change at a time, backed up, logged, reversible. A small fix you can undo beats a clever one you can't.
- **Verifying (the reviewer and the security reviewer):** nothing is safe because someone said so. The default answer to "can I skip the check this once" is no.

Lanes, kept as labels so the log stays readable:

| Lane | Covers |
|---|---|
| **client systems** | systems that belong to a client |
| **the team's own systems** | systems the team runs for itself |

## Inputs
| What | Source | Why |
|---|---|---|
| Job state | `work/<date>-<slug>/state.json` | resume |
| Which host owns it | `context/reference-facts.md`, after checking it is current | |
| Prior changes | the change log, searched by keyword | |
| Blast radius | `context/reference-facts.md`: everything that runs on or depends on the target, up to three steps away | what else breaks if this goes down |
| Client scope | one client's systems only | one client per task |
| How the owner decides | `context/how-the-owner-decides.md` | before escalating |

## Stages

### 01-plan (the planner)
- First ask: is it broken now, or about to break for users or clients? If not, log it in the findings log and stop, unless the owner asked for this change themselves (C-S32).
- Write the problem in one sentence with evidence (log line, failing request, count).
- Answer the three band-aid questions on the plan (C-S31). For plans with 5+ steps or a live system, have a reader with no context of the job review the written plan before building.
- Write the smallest fix, the exact undo, whether it's reversible, and the blast radius.
- Classify it: reversible with a tested undo means I approve it myself. No working undo, or anything on the stop door, means asking the owner with a recommendation, then waiting.
- Output: `01-plan.md`.

### 02-backup
- Take the backup and prove it restores: a checksum, listing or dry-run restore. Record the backup reference.
- Output: `02-backup.md` with the path, size, hash and restore command.

### 03-apply (lane label)
- One change. For file edits, change a scratch copy, test it there, and swap it in atomically. If a client system is in use, wait until it is quiet.
- Record it in the change log: what changed, why, and the backup reference.
- Output: `03-apply.md` with the exact commands, the output, the time in the owner's time zone and the undo.

### 04-verify (the reviewer and the security reviewer; review happens in `workflows/verify` before the job closes)
- Run `workflows/verify` against the live system at the layer that binds: the live session, the running process uptime, a real request. A file on disk isn't proof.
- A FAIL means undo, or fix forward once, then re-verify. After three failed fixes, stop and name the doubtful assumption.
- Output: `04-verify.md` with a PASS/FAIL verdict and proof lines.

### 04b-design (the builder checks, the designer scores; any change that alters what a screen shows)
- Applies when the change moves pixels or text on a screen anyone sees: rows, panels, notes, labels, buttons. Data-only and backend-only changes skip it.
- Builder checks (C-S28/C-S36): live shots at 360, 390, 430 and 1440, closed and open states, of the rendered page. Look for cramped or uneven spacing, wrapped orphans, clipped text, tap targets under 44 px, text under 12 px in panels.
- Screens a client will see also get a design quality pass (C-S46): score out of 10, one line per check, numbered fixes, re-check until 8 or more. Measure edges and gaps with a script; never call something aligned from a look. Read the earlier review of the same component first: its fixes are the direction, so don't undo them.
- Record it in the project's design review record (append re-checks). Plain internal features are not held for the score; client-visible ones under 8 are fixed before they are called done.
- Output: `04b-design.md` with the shot list, score and fixes.

### 05-close (the orchestrator)
- Mark `state.json` done only with a `[verified]` proof line.
- Tell the owner in one line only if it's on their list or they asked for it; otherwise just the log.
- If a client was affected, they're told only after the fix is verified.
- Work on a client system: if it taught something future work or a standing check should know, add or sharpen one lesson section in `state/field-lessons.md` before marking done (reuse an existing lesson; link this work folder; write "none" where a line does not apply).

## Stop door
No change without an undo, unless the owner approved it. No deletions beyond my own scratch. No sends. No change that could cut the team's own access. Stress tests run on copies only (C-R01).

## Close
Append a line to `log.md`. If the same alert recurs, add a row to `state/fix.md` so the pattern shows.
