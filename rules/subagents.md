# Subagents: how the orchestrator uses them

## When
- Always, when a job has two or more parts that do not depend on each other, or a lot to read (long logs, a code base, many pages). A job of a few tool calls is done directly.
- Launch independent subagents in the same step so they run side by side. Do not sleep or poll: carry on with work that does not overlap, or end the turn saying what is running.

## Which agent
| Agent | Use it for | It cannot |
|---|---|---|
| `explore` (built into most agent tools; define your own if yours has none) | Finding and reading: code, logs, records, web sources. Returns findings. | Edit files |
| `builder` (`agents/builder.md`) | Writing code, tests and scripts on the workstation, in its own git worktree or its own folder | ssh or copy to another host, launch subagents |
| `general` (built into most agent tools; define your own if yours has none) | Other multi-step work: drafting a record from logs, research with sources | Launch subagents |

The model is the session's own unless the owner names another for the job.

## The brief (a subagent starts with no memory of this session)
Every brief gives: the goal and why; the exact files and folders to read first; the one folder or worktree it may write in; what it must not touch; how it proves its work (the test command and the expected line); and the report wanted back (what changed, test output lines, what it could not check, at most 40 lines). Paths are absolute. One brief, one job.

## Hard limits
1. **Only the orchestrator touches a live or client system.** A subagent uses no ssh and no remote tool, nor a script that does; it never installs, restarts, sends, spends, deletes or pushes. Material from a client host reaches a subagent only as files the orchestrator pulled and masked first (counts, hashes, names; C-H04, C-H07).
2. **One writer per place.** Each builder gets its own git worktree and branch, or its own folder. Two subagents never write the same file. The orchestrator merges.
3. **Nothing live changes while a subagent is still testing** against the same host or the same files.
4. **A test script that came from a subagent is read before it is re-used after any live change:** grep it for anything it copies from a live path, a live port or a live key.
5. **A report is a claim.** The orchestrator re-runs the tests itself and reads the diff before a merge; anything that changes a live system or ships to the owner still passes `workflows/verify/CONTEXT.md` and a review by a different model. Labels: what a subagent reported is `[told: subagent <name>, time]` until the orchestrator has re-run it.
6. **The builder is not its own checker.** Where a piece matters (security, money, a live path), a second subagent with a fresh context tries to break it; it gets the code and the contract, not the builder's reasoning.
7. Stop-door items, client-facing wording and anything that needs the owner stay with the owner; a subagent that meets one stops and reports it.

## Records
The job's `state.json` lists each subagent run: name, brief file, session id, result, and the orchestrator's own check of it. Briefs live in the job folder under `build/briefs/`, reports under `build/reports/`.
