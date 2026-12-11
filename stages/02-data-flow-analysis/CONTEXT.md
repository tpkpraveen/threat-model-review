# Stage 02: Data Flow Analysis

Trace each endpoint's request path through the code.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-asset-identification/output/asset-inventory.md` | Full file | Endpoints and code locations |
| Run settings | `../../project-context/run-config.md` | "Source root" | Where the code is |
| Code | Source root | Files cited in the inventory and their callees | Trace request paths |
| Shared | `../../shared/stride-checklist.md` | "Endpoint Kinds", "Boundary Controls" (only if skipping 03) | Classify endpoints, controls to check |

## Process

1. Ask the user whether to skip Stage 03. Default: skip for 3 or fewer endpoints.
2. For each mapped endpoint, follow each input parameter from the handler through model binding, validation, services, stores, cache, and the response.
3. Record each step as file:line with what happens to the data (validated, transformed, stored, returned).
4. Record what each endpoint returns and to whom.
5. If skipping 03, add a "Trust Boundaries" section: classify each endpoint by "Endpoint Kinds" and record every item in "Boundary Controls".
6. Run the audit, then save to `output/`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Flow coverage | Every mapped endpoint has a traced flow |
| Evidence | Every flow step cites file:line |
| Parameters | Every parameter in the input `parameters` field is traced or marked "not found in code" |
| Skip handling | If 03 is skipped, the "Trust Boundaries" section exists |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Data flows | `output/data-flows.md` | Section per process id: inputs, steps with citations, stores, response. Optional "Trust Boundaries" section |
