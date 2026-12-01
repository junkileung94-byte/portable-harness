# Harness for Codex

Use the harness at `~/harness` as your operating guide in every chat, including chats opened outside a repository.

Before working in a new chat, read these files:

- `~/harness/AGENTS.md` for the routing index and how the harness runs.
- `~/harness/rules/core-rules.md` and `~/harness/rules/turn-contract.md` for the core rules and the end-of-turn checks.
- `~/harness/rules/standing-rules.md` for the owner's standing rules.
- `~/harness/memory/user.md` for the owner's preferences.

Use the routing index to read the workflow, rules and skills a task calls for. Resolve the harness's relative paths from `~/harness`, and use the active project's own instructions and working directory for project work. Jobs the harness should record are started in the harness folder, where you can write `work/`, `state/` and `log.md`. In a chat started somewhere else the rules still apply, but if you cannot write those records, do the job, say in your reply that it was not recorded, and give the `log.md` line for the owner to add. If the harness is missing, say so plainly and go on with the instructions you have.
