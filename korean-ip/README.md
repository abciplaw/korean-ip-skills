# Korean IP Practice Plugin

This directory contains the installable Claude Code plugin (`korean-ip`). Only **Reviewed** skills are kept under `korean-ip/skills/`; unreviewed experimental drafts live separately in [`../drafts/`](../drafts/).

## Design principles

1. **No silent supplementation.** Missing evidence remains missing.
2. **Scope control.** Change only what the user asked to change.
3. **Source visibility.** Material legal/factual propositions should be traceable.
4. **Jurisdiction awareness.** Korean-law workflows must not silently import US/EU rules.
5. **Freshness awareness.** Deadlines, fees, examination standards, and official classifications must be verified when current accuracy matters.
6. **Human judgment stays human.** Consequential filing, assertion, abandonment, waiver, or rights-loss decisions require professional review.
7. **Matter isolation.** A skill must not borrow facts from another client or matter unless explicitly authorized.

## Installed skills (`Reviewed`)

- `change-control` — reviewed
- `source-verification` — reviewed

## Isolated drafts (`../drafts/skills/`, not installed)

- `skill-auditor`, `invention-intake`, `claim-strategy`, `claim-drafting`, `specification-drafting`, `oa-analysis`, `fto-claim-chart` — draft workflows and their source registers (`../drafts/references/`, `../drafts/PATENT-DRAFTING-WORKFLOW.md`) remain outside the installable plugin until independently reviewed or redesigned.
