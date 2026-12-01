---
workflow: memory-audit
hat: memory hygiene (apply the reversible, report after)
trigger: monthly; when a fact turns out stale; when AGENTS.md grows past ~3k tokens
skills: []
caps: { proposals_per_run: 15 }
stop_door: reversible changes with a tested undo land first, one commit each, and are reported after; rule text in rules/ and AGENTS.md, deletions, moves off this machine and spend wait for the owner
state: state/memory-audit.md
recheck:
---
# Memory audit: keep memory true and small

## Stages
1. **01-measure.**
   - Size of `AGENTS.md` (words/4 ≈ tokens).
   - Line counts of `memory/*.md`, `context/*.md` and `rules/*.md`.
   - Overdue `recheck:` dates: `grep -rn '^recheck:' ~/harness --include=*.md`.
   - Skills never loaded (if the session logs show usage).
2. **02-sample.** Pick 5 facts from `memory/facts.md` and 3 from `context/reference-facts.md`. If fewer exist, take all there are and say how many; with none, record "no facts yet" and go on. Verify each at its source. Record the stale rate.
3. **03-propose.** For each problem: merge, fix, move to its right home, or retire, with a reason. Also flag duplicates, contradictions between files, and anything progress-like stored in memory.
4. **04-apply.** Apply every reversible proposal now, one commit per change, each with its undo named in the commit or the proposal row. Give the owner one list after: what landed, and the few that wait for them (rule text, deletions, moves, spend).
5. **05-verify.** Re-run 01. Check that `AGENTS.md` still routes every workflow.
