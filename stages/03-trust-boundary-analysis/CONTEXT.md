# Stage 03: Trust Boundary Analysis (optional)

Record where trust changes on each endpoint and which controls guard it. Skip this stage when Stage 02 output already has a "Trust Boundaries" section.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-asset-identification/output/asset-inventory.md` | Full file | Endpoints and code locations |
| Previous stage | `../02-data-flow-analysis/output/data-flows.md` | Full file | Request paths |
| Shared | `../../shared/stride-checklist.md` | "Endpoint Kinds", "Boundary Controls" | Classify endpoints, controls to check |
| Code | Source root from `../../project-context/run-config.md` | Auth attributes, middleware, tenant resolution, validators | Verify controls |
| Skill | `../../skills/security-and-hardening/SKILL.md` | As needed | Boundary and control patterns |

## Process

1. Classify each endpoint by exposure (public or admin) and action (read or write).
2. For each endpoint, record every control listed in "Boundary Controls" with file:line, or "missing".
3. Note any control that fails open, as "Boundary Controls" describes.
4. Run the audit, then save to `output/`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Classification | Every endpoint has exposure and action |
| Controls | Every control row cites file:line or says "missing" |
| Fail-open | Error paths in security checks are reviewed and noted |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Trust boundaries | `output/trust-boundaries.md` | Section per process id: kind, controls table, fail-open notes |
