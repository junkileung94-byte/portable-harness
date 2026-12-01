---
workflow: web-build
hat: the builder (web build lead)
trigger: on-demand (site build, iteration)
skills: []
caps: { retries_per_finding: 3, passes_without_gain: 2 }
stop_door: nothing becomes client-facing (publish, preview link, send) without a verify PASS AND the owner's approval
recheck:
---
# Web build: one design system per site

## Hat
Each site gets its own design system, not a reskin of the last one. What matters is what a visitor actually experiences (legibility, load, layout at real screen sizes, accessibility), not how clever the build is underneath.

## Inputs
| What | Source |
|---|---|
| Client research | `workflows/research` output |
| Offer and voice | `context/offer-catalog.md`, `context/brand-voice.md` |
| Where it's built and deployed | the `context/reference-facts.md` entry for the site; production is live |

## Stages

### 01-design-system
- Write it down: type scale, colour, spacing, components, states, and the rules for using them.
- Output: `01-design-system.md`.

### 02-build
- Build to the system. Accessibility and responsiveness are requirements, not polish.
- Output: `02-build.md` with the URL, the commit or version, and what was built.

### 03-iterate
- Review the output in a real browser (screenshot first, before inferring from CSS or DOM).
- List what's wrong and fix it in ordered passes, not all at once.
- A design quality pass (C-S46) on anything a client will see: at full size, phone first (360/390/430, then 1440), sample every gradient for bands or seams (a visible step fails), grid, alignment, type at real viewing distance, logo, image edges. One line per check plus numbered fixes; work that fails the pass doesn't go out. Plain app features skip it. Record it in the project's design review record. Facts and specs are still a separate verify check.
- Output: `03-iterate.md`.

### 04-security (the security reviewer's gate)
- Run `workflows/verify`, security stage included.
- Forms, tracking, data collection or retention also go through `workflows/compliance`.
- A FAIL stops the build.

### 05-handoff
- Record what was built, what was decided and what's still open.
- After a signed agreement, the design system and the open list move to `project-state`.

## Stop door
Publishing, sharing a preview link and sending a build for review are the owner's call, after a security PASS.
