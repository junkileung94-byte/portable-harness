# Subagents: how the orchestrator uses them

## When
- Always, when a job has two or more parts that do not depend on each other, or a lot to read (long logs, a code base, many pages). A job of a few tool calls is done directly.
- Launch independent subagents in the same step so they run side by side. Do not sleep or poll: carry on with work that does not overlap, or end the turn saying what is running.

## Which agent
| Agent | Tier / steps | Use it for | It cannot |
|---|---|---|---|
| `triage` (`agents/triage.md`) | Fast / 15 | Routing lookups, log and file counts, read-only inbox sorting and routing, usage tallies | Run shell commands, edit files, draft emails, launch subagents |
| `explore` (`agents/explore.md`) | Mid / 40 | Searching and reading code, logs, files, and public web sources | Edit files, run shell commands, use ssh or remote shells (public web lookups rely on rule and runtime network controls), launch subagents |
| `writer` (`agents/writer.md`) | Mid / 30 | Structured fix plans, bookkeeping records, status updates, marketing or internal copy (read/write only) | Run shell commands, use web or external tools, write external emails, or launch subagents (briefed folder scope is contract-enforced and diff-reviewed) |
| `builder` (`agents/builder.md`) | Frontier / 60 | Writing and testing code and scripts on this workstation, in its own worktree or folder | Use web tools, run `ssh`/`scp`/`sftp`/`rsync`/`git push`, ask questions, or launch subagents (local shell relies on contract and runtime sandbox) |
| `analyst` (`agents/analyst.md`) | Frontier / 40 | Sourced research, external email drafting and editing (`C-S47`), compliance and credential reads, system change plans, strategy ranking | Edit files, run shell commands, print secrets, use ssh or remote shells (public web lookups rely on rule and runtime network controls), launch subagents |
| `verifier` (`agents/verifier.md`) | Frontier / 30 | Independent post-build checks, security audits, and local test runs | Use file-write or web tools, run `ssh`/`scp`/`sftp`/`rsync`/`git push`, or launch subagents (local shell relies on contract and runtime sandbox) |

## Model tiering and cache discipline
- **Model tiering:** Pin fast or small (`triage`), mid (`explore`, `writer`), and frontier (`builder`, `analyst`, `verifier`) models in your tool config (for OpenCode v2, set `"agents": { "<name>": { "model": "provider/model" } }` in `opencode.json`). If unset, each subagent inherits the session's model.
- **One-shot subagents:** Give a subagent one self-contained brief, take its answer, and let it finish. Do not pause and resume a subagent across a cache-expiry gap (ephemeral prompt caches expire after a few minutes of idle time, turning a resume into a full cold cache write).
- **Keep tiny lookups direct:** A 1-step file read or grep runs directly in the main session instead of spawning a cold subagent.
- **Reuse the orchestrator session:** When a runner supports session resume, keep one session per ongoing project or thread and send only the new turn, rather than starting cold and re-injecting full history every turn.

## The brief (a subagent starts with no memory of this session)
Every brief gives: the goal and why; the exact files and folders to read first; the one folder or worktree it may write in; what it must not touch; how it proves its work (the test command and the expected line); and the report wanted back (what changed, test output lines, what it could not check, at most 40 lines). Paths are absolute. One brief, one job.

## Hard limits
1. **Only the orchestrator touches a live or client system.** A subagent uses no `ssh`, file transfer, or remote shell, and never installs, restarts, sends, spends, deletes, or pushes. Public read-only web lookups (`webfetch`, `websearch`) are allowed only on `explore` and `analyst` with zero unmasked client data (`C-H07`). Material from a client host or mailbox reaches a subagent only as files the orchestrator pulled and masked first (counts, hashes, names; C-H04, C-H07).
2. **Static frontmatter boundary:** OpenCode agent frontmatter enforces tool-level permissions statically: `write` and `edit` tools are denied on read-only agents (`triage`, `explore`, `analyst`, `verifier`), `webfetch`/`websearch` are excluded from `builder` and `writer`, `*.env` and `*.env.*` keep explicit `ask` guards on `read` (OpenCode's `grep` matches search patterns rather than filenames, so secret files rely on ignore rules and keeping secrets out of project trees per `C-H05`), and `external_directory` is scoped to `~/harness/**`. This pack ships plain configuration files rather than an OS sandbox: `builder` and `verifier` keep local `shell` for builds and test runs (with named remote transfer/push commands denied) and `writer` keeps `write`/`edit`, so execution-layer isolation, per-brief folder scope, and non-modification during verification rely on the runtime sandbox, the brief contract, and the orchestrator's diff review before keeping changes. Similarly, `webfetch` cannot distinguish public sites from private HTTP(S) endpoints by pattern alone; enforce network egress boundaries at the runtime layer when needed.
3. **One writer per place.** Each builder gets its own git worktree and branch, or its own folder. Two subagents never write the same file. The orchestrator merges.
4. **Nothing live changes while a subagent is still testing** against the same host or the same files.
5. **A test script that came from a subagent is read before it is re-used after any live change:** grep it for anything it copies from a live path, a live port or a live key.
6. **A report is a claim.** The orchestrator re-runs the tests itself and reads the diff before a merge; anything that changes a live system or ships to the owner still passes `workflows/verify/CONTEXT.md` and a review by a different model. Labels: what a subagent reported is `[told: subagent <name>, time]` until the orchestrator has re-run it.
7. **The builder is not its own checker.** Where a piece matters (security, money, a live path), a second subagent with a fresh context tries to break it; it gets the code and the contract, not the builder's reasoning.
8. Sending external messages stays with the orchestrator only after the owner explicitly approves sending that exact envelope and text (`C-H01`, `C-S51`), while spending, deletions, and final approval of external wording stay with the owner (`C-A02`). Subagents draft external email wording only when the brief assigns an unsent draft (`analyst` under `C-S47`), marked for the owner's approval before any Drafts write or send. Any subagent that meets another stop-door item stops and reports it.

## Records
The job's `state.json` lists each subagent run: name, brief file, session id, result, and the orchestrator's own check of it. Briefs live in the job folder under `build/briefs/`, reports under `build/reports/`.
