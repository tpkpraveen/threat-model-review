# Stage 05: Security Recommendations

Write code-grounded mitigations and produce the final threats JSON.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../04-threat-discovery/output/threat-review.md` | Full file | Approved threats |
| Run settings | `../../project-context/run-config.md` | "Input JSON", "Output file name" | Input to check ids against, output name |
| User | Input JSON | `processes[].id` only | Check every `data.id` exists |
| Shared | `../../shared/json-contracts.md` | "Output Contract" | Output shape and field rules |
| Shared | `../../shared/threat-writing-style.md` | "Mitigation" | Mitigation format |
| Skill | `../../skills/security-and-hardening/SKILL.md` | As needed | Mitigation patterns |

## Process

1. For each kept, revised, and new threat, write or update the mitigation using the mitigation format.
2. Build the output JSON following every rule in "Output Contract". Leave out rejected threats.
3. Validate: the file parses as JSON, the top level has only `version` and `threats`, every `data.id` exists in the input `processes[]` and is an endpoint process, every `category` and `severity` is an allowed value.
4. Write the change log.
5. Run the audit, then save both files to `output/`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| JSON valid | Output parses with PowerShell `ConvertFrom-Json` or Python `json.load` |
| Contract | Every rule in "Output Contract" holds |
| Completeness | Count of output entries equals kept + revised + new in the threat review |
| Mitigations | Every mitigation names a concrete fix with file:line |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Reviewed threats | `output/<output file name from run settings>` | JSON per "Output Contract" (final deliverable) |
| Change log | `output/change-log.md` | Table per process id: title, verdict (kept, revised, rejected, added), reason |
