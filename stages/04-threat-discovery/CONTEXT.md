# Stage 04: Threat Discovery

Verify each marked threat against the code and add missing threats for each endpoint.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User | Input JSON from `../../project-context/run-config.md` | `threats[]` of endpoint processes only | Marked threats to verify |
| Previous stage | `../01-asset-identification/output/asset-inventory.md` | Full file | Endpoints and code |
| Previous stage | `../02-data-flow-analysis/output/data-flows.md` | Full file | Request paths, and "Trust Boundaries" if 03 was skipped |
| Previous stage | `../03-trust-boundary-analysis/output/trust-boundaries.md` | Full file (if present) | Controls per endpoint |
| Shared | `../../shared/stride-checklist.md` | Full file | STRIDE sweep |
| Shared | `../../shared/threat-writing-style.md` | "Title", "Description", "Severity Scale", "Verdict Rules" | Writing and verdict rules |
| Skill | `../../skills/security-and-hardening/SKILL.md` | As needed | Vulnerability patterns |

## Process

1. For each marked threat on each endpoint, check it against the cited code and give a verdict (keep, revise, reject) with file:line evidence.
2. For revised threats, write the corrected title, category, severity, or description and note what changed.
3. For each endpoint, ask every STRIDE question. Where a question applies with code evidence and no existing threat covers it, write a new threat (`status: Open`, `isai: true`).
4. Do not add duplicates. If a new threat overlaps a kept one, revise the kept one instead.
5. Present the checkpoint, apply the user's decisions, run the audit, then save to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Verdict table and new threats per endpoint, with evidence | Which rejections, revisions, and additions to accept |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Verdict coverage | Every marked threat on every endpoint has a verdict |
| Evidence | Every verdict and new threat cites file:line |
| STRIDE coverage | All six categories recorded per endpoint as "applies" or "not applicable" with a reason |
| Scope | Threats only on endpoint processes |
| No duplicates | No two threats on one endpoint describe the same weakness |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Threat review | `output/threat-review.md` | Section per process id: verdict table (input id, title, verdict, evidence), full text of kept, revised, and new threats, STRIDE coverage table |
