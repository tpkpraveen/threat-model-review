# Threat Writing Style

## Title

`<Weakness> via <endpoint action or parameter>`. Example: "Uncontrolled Recursion via nested condition update". No `[MULTI]` or other prefixes.

## Description

Write two parts in plain text, separated by a blank line:

```
Threat:
<METHOD url> <what it does>. <What weakness exists, citing code as file:line>. <Who can exploit it and what happens>.

Replication Steps:
1. <Account and test tenant to use>
2. <Request to capture>
3. <Safe variant to send>
...
N-1. The vulnerable condition is <observable result>.
N. The secure result is <expected safe behavior>.
```

Rules:
- Cite the code that makes the threat real. A threat without code evidence is not added.
- Replication steps are safe: test tenant only, one request at a time, stop on 5xx or service degradation.
- Always end with the vulnerable condition and the secure result.

## Mitigation

One paragraph. Name the specific fix in this codebase (the method, validator, or middleware to change, with file:line). Then list supporting controls. No generic advice without a concrete action.

## Severity Scale

| Severity | When |
|----------|------|
| critical | Unauthenticated access to other tenants' data, remote code execution, or full auth bypass |
| high | Authenticated cross-tenant or privilege escalation, stored XSS against admins with session theft, data loss |
| medium | Needs an authorized user, limited impact, or fail-open in a narrow context |
| low | Defense-in-depth gap with no direct exploit path |

## Verdict Rules

| Verdict | When |
|---------|------|
| keep | Code confirms the threat as written |
| revise | Threat is real but the title, category, severity, or description is wrong. Record what changed |
| reject | Code shows a control that fully prevents it, or the threat does not apply to this endpoint. Record the evidence |
