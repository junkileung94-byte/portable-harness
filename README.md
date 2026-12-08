# Portable harness

A working method for one AI agent, as plain files: rules it follows every turn, workflows it runs as staged contracts, and a memory contract so work survives a new session. It holds no company, client or project facts. You add yours.

## Set up (about 10 minutes)
1. Put this folder at `~/harness` as a git repository of your own. If you cloned it, run `git -C ~/harness remote remove origin`, so the facts you add are never pushed back to the public copy. If you downloaded it, run `git init` in it. Add a private remote later if you want a backup.
2. Make the agent load five files on every turn: `AGENTS.md`, `rules/core-rules.md`, `rules/turn-contract.md`, `rules/standing-rules.md`, `memory/user.md`.
   - OpenCode (v2): create `~/.config/opencode/agents` (`mkdir -p ~/.config/opencode/agents`). If `~/.config/opencode/AGENTS.md` already exists and is not already a link to `~/harness/AGENTS.md`, move it to an unused backup path first, then run `ln -s ~/harness/AGENTS.md ~/.config/opencode/AGENTS.md`. Check `~/.config/opencode/agents/` for any existing files or broken symlinks matching `triage.md`, `explore.md`, `writer.md`, `builder.md`, `analyst.md`, or `verifier.md` (back up any custom files and remove broken symlinks so all six link cleanly, especially `explore.md`, which overrides OpenCode's built-in explore agent), then run `ln -s ~/harness/agents/*.md ~/.config/opencode/agents/`. Merge these keys into `~/.config/opencode/opencode.json` (or create the file with them):
     ```json
     {
       "instructions": [
         "~/harness/rules/core-rules.md",
         "~/harness/rules/turn-contract.md",
         "~/harness/rules/standing-rules.md",
         "~/harness/memory/user.md"
       ],
       "skills": ["~/harness/skills"]
     }
     ```
     To override models per tier, add an optional `"agents"` object under the top level mapping `"triage"`, `"explore"`, `"writer"`, `"builder"`, `"analyst"`, or `"verifier"` to a `{"model": "provider/model"}` entry using model IDs already configured in your OpenCode setup.
   - Claude Code: start it in this folder. `CLAUDE.md` imports the five files.
   - Codex: run `mkdir -p ~/.codex && cat ~/harness/CODEX.md >> ~/.codex/AGENTS.md` once. Codex then reads the five files at the start of every chat, in any folder. Start it in this folder when the job is harness work, so it can write `work/` and `log.md`. Run the command once only; to undo it, delete the block headed `# Harness for Codex` from `~/.codex/AGENTS.md`.
   - Cursor (Desktop or Cloud Agent): keep a private copy at `~/harness` with no public remote. Read `CURSOR.md`. In a Cloud Agent checkout of the public repo, still use `~/harness` as home for `work/`, `state/`, `inbox/` and `log.md`, and never push filled `memory/` or `context/` files to the public remote. Point always-on instructions at the same five files (this repo's `CLAUDE.md` already imports them when you start in the harness folder).
   - Any other agent: paste or point its system instructions at the same five files.
3. Fill in `memory/user.md` (who the owner is and how they like to work) and `context/reference-facts.md` (hosts, accounts, where things live). Leave what you do not know empty; the agent adds to them as it learns.
4. Give it a real job. It will open a folder under `work/` and add a line to `log.md` when it finishes.

## What you must supply
The rules assume five tools this pack does not ship. List each in `context/reference-facts.md` as present or missing. Until one exists the step that needs it does not run and the agent reports that it could not check. Set up the masking tool before any client text is read.

| Tool | Used by |
|---|---|
| A local masking tool and a names file (no model call) | client data rule C-H07, mail triage |
| A site QA script (phone width, links) | web build, extended rules |
| A backup and undo script | fix |
| A pre-send check and send log | mail triage |
| A second model for outside review | verify, subagents |

Rules that name a log (delivery failures, band-aids, findings) expect a table in `state/`; create it on first use.

## What is in here
| Path | What |
|---|---|
| `AGENTS.md` | always loaded: the routing index and the short rules |
| `CLAUDE.md`, `CODEX.md`, `CURSOR.md` | entry points for Claude Code, Codex and Cursor |
| `agents/` | six typed OpenCode subagents (`triage`, `explore`, `writer`, `builder`, `analyst`, `verifier`) |
| `rules/` | core rules, turn contract, subagents, operating discipline, memory contract, standing rules, extended rules, writing to the owner |
| `workflows/<name>/CONTEXT.md` | each role as a staged contract (Hat, Inputs, Stages, Stop door) |
| `skills/` | empty: add your own skills here, one folder each with a `SKILL.md`, and name them in a workflow's `skills:` line |
| `memory/`, `context/` | empty forms for your owner and business |
| `work/`, `state/`, `inbox/`, `log.md` | where jobs, recurring tables, unsure items and history go |

## How to change it
The owner's new rules go in `rules/standing-rules.md`, newest last. Change one thing at a time, write down how to undo it, and remove something when you add something, so the every-turn text does not grow.

## Licence
MIT. See `LICENSE`.
