# Threat Model Review

Reviews a threat model JSON export against the source code: verifies marked threats on each endpoint process, removes the ones that do not hold, adds missing ones, and writes a new threats JSON.

## Folder Map

```
threat-model-review/
├── CLAUDE.md          (you are here)
├── AGENTS.md          (pointer for Codex)
├── CONTEXT.md         (start here for task routing)
├── .github/copilot-instructions.md  (pointer for Copilot)
├── setup/             (onboarding questionnaire)
├── project-context/   (run settings: input JSON, source root, output name)
├── shared/            (JSON contracts, STRIDE checklist, writing style)
├── skills/            (security-and-hardening, code-review-and-quality)
└── stages/
    ├── 01-asset-identification/     (map endpoint processes to code)
    ├── 02-data-flow-analysis/       (trace request paths in code)
    ├── 03-trust-boundary-analysis/  (optional: auth, tenant, boundary controls)
    ├── 04-threat-discovery/         (verdict per marked threat, add missing)
    └── 05-security-recommendations/ (mitigations and final JSON)
```

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run `setup/questionnaire.md` |
| `status` | Show pipeline completion for all stages |

### How `status` works

For each stage, if `output/` has files other than `.gitkeep`, the stage is COMPLETE, otherwise PENDING. Show 03 as SKIPPED when it is empty and `../02-data-flow-analysis/output/data-flows.md` has a "Trust Boundaries" section.

```
[01-assets] --> [02-flows] --> [03-boundaries] --> [04-threats] --> [05-recommendations]
   STATUS          STATUS          STATUS              STATUS             STATUS
```

## Routing

| Task | Go To |
|------|-------|
| Map endpoints to code | `stages/01-asset-identification/CONTEXT.md` |
| Trace data flows | `stages/02-data-flow-analysis/CONTEXT.md` |
| Analyze trust boundaries | `stages/03-trust-boundary-analysis/CONTEXT.md` |
| Review and add threats | `stages/04-threat-discovery/CONTEXT.md` |
| Write mitigations and final JSON | `stages/05-security-recommendations/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| 01 | Input JSON, `project-context/run-config.md`, `shared/json-contracts.md` "Input Contract" | Stage 02 to 05 folders |
| 02 | 01 output, cited source files. If skipping 03: `shared/stride-checklist.md` "Endpoint Kinds", "Boundary Controls" | Input JSON threats, 04 and 05 folders |
| 03 | 01 and 02 outputs, `shared/stride-checklist.md` "Endpoint Kinds", "Boundary Controls", auth code | Input JSON threats, 04 and 05 folders |
| 04 | 01 to 03 outputs, input JSON threats, `shared/stride-checklist.md`, `shared/threat-writing-style.md` | 05 folder |
| 05 | 04 output, `shared/json-contracts.md` "Output Contract", `shared/threat-writing-style.md` "Mitigation" | 01 to 03 outputs, layout fields of input JSON |

## Stage Handoffs

Each stage writes to its own `output/` folder. The next stage reads from there. If you edit an output file, the next stage picks up your edits.
