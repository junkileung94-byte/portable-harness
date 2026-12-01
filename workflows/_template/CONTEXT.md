---
workflow: <name>
hat: <plain job name(s) whose job this is>
trigger: on-demand | schedule (<scheduled job label>) | event (<what>)
skills: [<skill ids to load>]
caps: { retries_per_finding: 3, passes_without_gain: 2 }
stop_door: <what never happens without the owner>
state: state/<name>.md   # only if it recurs
recheck:
---
# <Workflow name>

## Hat
Two or three lines: how this role thinks, its default answer, what it refuses to do.

## Inputs (read these, in this order, before stage 01)
| What | File or source | Section | Why |
|---|---|---|---|
| Job folder | `work/<date>-<slug>/state.json` | all | resume, don't redo |
| ... | ... | ... | ... |

## Stages
Each stage writes `work/<date>-<slug>/NN-<stage>.md`, then updates `state.json`.

### 01-<stage>
- Do: ...
- Output: ...
- Done when: ...

### 02-<stage>
...

### NN-verify
Run `workflows/verify` on the outputs above. A FAIL goes back to the stage that failed, up to the caps.

## Stop door
What this workflow never does without the owner's explicit OK.

## Close
Append to `log.md`. If the job recurs, add a row to `state/<name>.md`. If something worked in an instructive way, run `workflows/learning`.

## Before adding a workflow
Search first: if an existing workflow or skill owns the job, extend it. Two workflows for one job is a failure. Every skill and tool listed needs a one-line reason. It's done only when a real run passes its own verify stage. A job that can outlast a session names its resume path.

## The six parts (fill in or say "n/a: on-demand")
Trigger · workflow named · one scope per run · verify stage · state file · stop door.
