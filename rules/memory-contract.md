---
recheck:
---
# Memory contract

Credit: the ideas here follow public writing on file-based agent memory (Manus todo.md, Anthropic progress files, Karpathy log.md).

1. **One home per fact.**

   | Kind | Home |
   |---|---|
   | The owner's rules | `rules/standing-rules.md` |
   | The owner's preferences | `memory/user.md` |
   | System facts (hosts, gotchas) | `memory/facts.md`, or `context/reference-facts.md` for IDs and APIs |
   | Business truth | `context/` |
   | Procedures | a skill or a workflow |
   | Progress | `work/` and `state/`, **never memory** |

2. **Each job is a folder:** `work/<yyyy-mm-dd>-<slug>/`.
   - `TASK.md`: the ask in the owner's words, plus the workflow chosen.
   - `NN-<stage>.md`: one file per stage, numbered in workflow order. A stage reads the previous file as its input.
   - `state.json` holds `{workflow, stage, status, updated, next, undo}`. `status` is one of: new | in-progress | waiting-owner | blocked | done | dropped(reason). JSON is used because it's harder to overwrite by accident than prose.
3. **Read first, write last.** On resume, read `state.json` before anything else. Update it at the end of every stage.
4. **Recurring workflows keep a table** in `state/<workflow>.md`, newest row last. Columns: `| id | date | finding | source | priority | status | owner |`. A dropped row keeps its reason. Undocumented abandonment is the only losing outcome.
   - Named logs in the rules (delivery failures, band-aids, findings) are tables in `state/`, one file each, newest row last.
5. **The inbox is the uncertainty valve.** Below the confidence bar, write `inbox/<yyyy-mm-dd>-<slug>.md` (what, evidence, why unsure, suggested next step) and move on. Never guess into memory.
6. **`log.md` is append-only.** One line per finished stage or job: `## [YYYY-MM-DD HH:MM] <workflow> | <slug> | <result> | <proof>`. Never edit past lines. It's grep-able history.
7. **Memory is for facts that hold in every session.** Each memory line carries a date. Stale lines get fixed by `workflows/memory-audit/CONTEXT.md`, never silently.
