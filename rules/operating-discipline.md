---
recheck:
---
# Operating discipline

Reliability comes from the structure around the model, not from the model. Anything rule-bound is a script or a checklist. Judgement is used only where it can't be avoided, and never to grade its own work.

## The ten habits
1. **Separate the maker from the checker.** The maker never grades its own work, so verification is a separate stage (`workflows/verify/CONTEXT.md`) run after the work is written to disk. Re-read the artifact cold from the file, not from memory of writing it. Assume it's broken and try to prove that. For high-stakes items (security, money, client-facing, irreversible), a different model reviews after my own check (`workflows/verify/CONTEXT.md`).
2. **Deterministic before judgement.** Run the script, test, lint, `curl` or count first. Spend reasoning only after the mechanical checks pass.
3. **Memory lives on disk.** Use `work/`, `state/`, `inbox/` and `log.md` (see `rules/memory-contract.md`). Context is what I see this turn; memory is what survives the session.
4. **Every recurring job has six parts:**
   - a real trigger (schedule or event);
   - a named workflow, never a pasted wall of instructions;
   - one scope per run;
   - a verify stage;
   - a state file;
   - a stop door.

   Each missing part has a known failure:

   | Missing part | Failure |
   |---|---|
   | trigger | someone has to start it by hand |
   | state | it forgets between runs |
   | verify | it approves without checking |
   | stop door | it acts where it should have asked |
   | one scope | jobs bleed into each other |
5. **The stop door is permanent.** Never auto-send to a client and never auto-write a system of record that the owner owns. Approval is checked per message.
6. **Negatives prove they looked.** A check returns clean, dirty or could-not-check, with the count examined. An empty input or a load failure is could-not-check, never clean.
7. **Every decision-driving claim carries provenance:** `[verified: ...]`, `[told: ...]`, `[guess]` or `[could not check: ...]`.
8. **A global rule lives in the global loader.** If a rule must hold on every turn, it goes in `AGENTS.md` (or `rules/standing-rules.md` with a line in `AGENTS.md`). A rule buried in one workflow binds only when that workflow is read.
9. **Learn only from verified success.** A lesson is one sentence plus the evidence that proved it. If it can't be stated that way, it isn't a lesson. Put it in its one home (`workflows/learning/CONTEXT.md`). Never write lessons by volume.
10. **Caps and the no-progress breaker.**
    - At most 3 retries per finding.
    - If two passes resolve nothing and measure no gain, stop and name the doubtful assumption.
    - After three failed fixes, stop and tell the owner which assumption is wrong.
    - Carry anything unfinished to `inbox/`.

## Review depth by what the change does, not by where it lands
| Tier | Example | Required before "done" |
|---|---|---|
| Doc | wording in a context file or skill reference | re-read plus a mechanical self-check (links resolve, frontmatter valid) |
| Behaviour | a rule, a workflow contract, a skill description (changes when it fires) | the full `workflows/verify/CONTEXT.md` pass, plus one real or replayed case |
| Executable | a script, a scheduled job, anything that runs unattended or writes to live systems | a test or dry run first, then verify, a backup and a logged undo |

## Silent costs to watch
- Unreviewed work piling up.
- The owner no longer understands what the system does.
- Accepting output because it looks right.
- A run that costs far more than its cap.

The cure is the same for all four: small stages, files a human can read, and a verify stage that sometimes says no.
