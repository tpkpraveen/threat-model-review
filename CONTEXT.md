# Threat Model Review

Task routing for reviewing threat model exports against source code.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Asset identification | `stages/01-asset-identification/CONTEXT.md` | List endpoint processes and map each to its handler, services, and stores |
| Data flow analysis | `stages/02-data-flow-analysis/CONTEXT.md` | Trace each endpoint's request path through code |
| Trust boundary analysis (optional) | `stages/03-trust-boundary-analysis/CONTEXT.md` | Record auth, tenant, validation, cache, and audit controls |
| Threat discovery | `stages/04-threat-discovery/CONTEXT.md` | Keep, revise, or reject marked threats; add missing ones |
| Security recommendations | `stages/05-security-recommendations/CONTEXT.md` | Write mitigations and the final threats JSON |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Run settings | `project-context/CONTEXT.md` | Input JSON path, source root, output file name |
| JSON contracts | `shared/json-contracts.md` | Input and output JSON shapes, field mapping |
| STRIDE checklist | `shared/stride-checklist.md` | Endpoint kinds and STRIDE questions |
| Writing style | `shared/threat-writing-style.md` | Threat description, mitigation, severity scale |
| security-and-hardening | `skills/security-and-hardening/SKILL.md` | Vulnerability patterns and mitigations |
| code-review-and-quality | `skills/code-review-and-quality/SKILL.md` | Reading and judging code evidence |
