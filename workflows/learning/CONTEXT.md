---
workflow: learning
hat: the team's self-improvement loop
trigger: after a VERIFIED success that taught something; after the owner corrects me
skills: []
caps: { lessons_per_run: 5, passes_without_gain: 2 }
stop_door: changes to rules/ need the owner's words
state: state/learning.md
recheck:
---
# Learning: fold verified lessons into their one home

## Hat
A lesson is one sentence plus the evidence that proved it. If it can't be stated that way, it isn't a lesson. Writing nothing is a fine outcome. Learn from verified success and from the owner's corrections, never from volume.

## Stages
1. **01-capture.** For the task just finished: what worked, what failed, what the owner corrected. Each item is one sentence plus its proof (a log line, the verify verdict, their message).
2. **02-dedupe.** Search for it first (`grep -ri` across `rules/ memory/ workflows/ skills/`). If it exists, sharpen that line instead of adding another.
3. **03-route.** Pick one home:
   - the owner's rule: `rules/standing-rules.md`, as a plain statement;
   - preference: `memory/user.md`;
   - system fact: `memory/facts.md`;
   - procedure for one job: that workflow's `CONTEXT.md` or the skill it names;
   - lesson from work on a client system: one lesson section in `state/field-lessons.md`;
   - a rule that must hold every turn: one line in `AGENTS.md`.
   Uncertain? Write `inbox/`.
4. **04-tier.** Classify the change as Doc, Behaviour or Executable (`rules/operating-discipline.md`) and run that tier's checks.
5. **05-apply.** Make the edit, then `git -C ~/harness commit -am "learn: <one line>"`, and add a row to `state/learning.md`: `| date | lesson | proof | home | tier |`.
6. **06-verify.** `workflows/verify` on the edited file: still loads, no contradiction with the standing rules, `AGENTS.md` stays under ~3k tokens.
