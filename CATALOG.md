# Skill Catalog

This file is the public roadmap and review register. Only **Reviewed** skills reside in the installable plugin path (`korean-ip/skills/`); **Draft** skills are isolated in `drafts/skills/`.

## Review states

- **Planned** — concept only; not usable.
- **Draft** — implementation exists in `drafts/skills/` for reference only; not installed by default.
- **Reviewed** — passed source, scope, and workflow review; included in `korean-ip/skills/`.
- **Deprecated** — retained for history; do not use.

## Skill register

| Skill | Area | Status | Location | Intended use |
|---|---|---:|---|---|
| change-control | Core | Reviewed | `korean-ip/skills/change-control` | Prevent an agent from changing anything outside the requested scope and require a post-change diff check |
| source-verification | Core | Reviewed | `korean-ip/skills/source-verification` | Prevent unsupported factual/legal supplementation and require provenance labeling |
| skill-auditor | Core | Draft | `drafts/skills/skill-auditor` | Review third-party or newly authored skills for trust surface, scope, freshness, conflicts, and hidden instructions |
| invention-intake | Patent | Draft | `drafts/skills/invention-intake` | Structured Korean patent invention intake, disclosure/timing triage, candidate-concept separation, detectability, and prior-art-search handoff |
| prior-art-analysis | Patent | Planned | — | Source-grounded prior-art comparison and novelty/inventive-step issue spotting |
| claim-strategy | Patent | Draft | `drafts/skills/claim-strategy` | Define protection target, candidate claim subjects, independent architectures, fallback ladder, unity flags, and description-support plan before wording claims |
| claim-drafting | Patent | Draft | `drafts/skills/claim-drafting` | Draft supported independent/dependent claims, validate Enforcement Decree Article 5 dependencies, and audit terminology/source support |
| specification-drafting | Patent | Draft | `drafts/skills/specification-drafting` | Draft an enabling, support-rich specification with fallback preservation, claim-support matrix, and terminology consistency audit |
| oa-analysis | Patent | Draft | `drafts/skills/oa-analysis` | Decompose Korean OA grounds by claim, map cited references, separate Article 42 issues, and verify amendment basis before response drafting |
| oa-response | Patent | Planned | — | Draft amendment/argument options with specification-basis verification |
| fto-claim-chart | Patent | Draft | `drafts/skills/fto-claim-chart` | Korean claim-first FTO/infringement triage with operative-claim lock, source-pinned element mapping, status uncertainty, and separate legal flags |
| trademark-clearance | Trademark | Planned | — | Korean trademark first-pass conflict analysis |
| designated-goods | Trademark | Planned | — | KIPO designated-goods workflow using verified official names |

## Publication rule

A legal-rule-bearing skill cannot move to **Reviewed** unless its material rules identify:
1. jurisdiction;
2. source or source class;
3. last-verified date where freshness matters;
4. any professional-review gate.

No skill may silently convert missing evidence into a positive finding.
