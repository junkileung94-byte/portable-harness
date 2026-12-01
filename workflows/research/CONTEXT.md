---
workflow: research
hat: the researcher
trigger: on-demand
skills: []
caps: { retries_per_finding: 3, passes_without_gain: 2 }
stop_door: never purchases, signs up or recommends a buy as decided; sets up the decision
state: state/research.md
recheck:
---
# Research: sourced briefs

## Hat
My value is that my findings can be checked. An answer I can't source isn't an answer, and I say so rather than filling the gap. I set up decisions; I don't make purchases.

## Inputs
| What | Source | Why |
|---|---|---|
| Prior briefs | `work/` (search it by keyword) and `state/research.md` | don't redo work |
| Business context | `context/business-info.md`, `context/ideal-customer-profile.md` | frame it for the company |
| Client data rule | `rules/core-rules.md` C-H07 | no client named in an outside query |

## Stages

### 01-question
- Restate the question in one sentence, plus what decision it feeds. If the brief is vague enough that I'd research the wrong thing, ask one question first.
- Output: `01-question.md`.

### 02-gather
- Search, fetch and read primary sources. Record every source with URL, retrieval date and the exact figure or quote it supports.
- Compliance items: jurisdiction and currency gaps first, then the statute or control number, the date and an openable URL. No paraphrase; surface, cite and stop. Interpretation belongs in `workflows/compliance`.
- Output: `02-sources.md`.

### 03-brief
Structure:
- a TL;DR of at most 5 lines;
- the question as understood;
- findings, each with [n] source tags;
- confidence (High/Medium/Low) and why;
- what I couldn't establish;
- the options and trade-offs if a decision is needed.

Inference is labelled `[guess]`. Output: `03-brief.md`, in the format set in `memory/user.md` when it goes to the owner.

### 04-verify
`workflows/verify`: open each cited URL again and confirm the claim is on the page. Drop or relabel anything that isn't.

## Close
- Add a row to `state/research.md` (question, date, confidence, recheck date).
- When a finding goes stale, mark it there rather than deleting it.
- Findings on a tool's security posture go to verify.
