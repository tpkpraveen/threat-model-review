# Stage 01: Asset Identification

List the endpoint processes in the input JSON and map each one to its code.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Run settings | `../../project-context/run-config.md` | Full file | Input JSON path and source root |
| User | Input JSON from run settings | `diagramTitle`, `processes[]` (skip `position`, `size`) | Items to review |
| Shared | `../../shared/json-contracts.md` | "Input Contract" | How to spot endpoint processes |
| Code | Source root from run settings | Route handlers matching each `method` + `url` | Find the implementation |
| Skill | `../../skills/code-review-and-quality/SKILL.md` | As needed | Read code accurately |

## Process

1. Ask the user for the input JSON path and the output file name (offer the default). Write both into the per-run rows of `../../project-context/run-config.md`.
2. Parse the input JSON. Split `processes[]` into endpoint processes and context items (other processes, actors, stores).
3. For each endpoint, search the source root for its route (use `ast-grep` for route attributes or registrations, `grep` as fallback). Record the handler as file:line.
4. From the handler, record the services it calls and the stores it touches (database, cache, audit log), each as file:line.
5. Match context items to code where possible (for example `ChatWidgetService` to its class file).
6. Mark endpoints with no matching code as "unmapped" with the search terms you tried.
7. Run the audit, then save to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Endpoint-to-code mapping table, unmapped list | Corrections to mappings before analysis builds on them |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Endpoint coverage | Every endpoint process in the input appears in the inventory |
| Evidence | Every mapping cites file:line, or is "unmapped" with search terms |
| Scope | No non-endpoint item is listed as an endpoint |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Asset inventory | `output/asset-inventory.md` | Table per endpoint: process id, method, url, handler, services, stores. Then a context items table |
