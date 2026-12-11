# Onboarding Questionnaire: Threat Model Review

Read this file when the user types `setup`. Ask all questions below in one message. The user can answer everything at once, or skip any question to take the default.

Per-run settings (input JSON path, output file name) are not asked here. Stage 01 asks for them at the start of each run.

---

### Q1: Where is the source code these threat models describe?
- Placeholder: `{{SOURCE_ROOT}}`
- Files: `project-context/run-config.md`
- Type: free text (a folder path, absolute or relative to the workspace root)
- Default: `.` (the current workspace root)
- Example: `D:/repos/boldchat/src`

### Q2: Do you usually want to run Stage 03 (trust boundary analysis) as its own stage?
- Type: yes/no
- Default: yes
- If YES: Keep `stages/03-trust-boundary-analysis/`. Stage 02 still offers to skip it for 3 or fewer endpoints.
- If NO: Keep the folder (it can still be run by hand), but in `stages/02-data-flow-analysis/CONTEXT.md` process step 1, change the default from "skip for 3 or fewer endpoints" to "always skip".

---

## After Onboarding

1. Replace `{{SOURCE_ROOT}}` in `project-context/run-config.md` with the answer to Q1. Check the folder exists. If it does not, ask again.
2. Apply the Q2 choice.
3. Scan the whole workspace (excluding `skills/`) for remaining `{{` patterns. If any remain, ask the user for the missing value.
4. Tell the user: "Setup is done. To review a threat model, open `stages/01-asset-identification/CONTEXT.md` (or say 'start stage 01') and give me the path to your exported JSON file."
