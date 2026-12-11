# STRIDE Checklist

STRIDE is a threat category model: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. IDOR means insecure direct object reference (using another owner's id to reach their data).

## Endpoint Kinds

Classify each endpoint process on two axes.

| Axis | Values | How to decide |
|------|--------|---------------|
| Exposure | public, admin | Public: reachable without an admin session (for example widget or visitor APIs). Admin: requires an authenticated admin or role |
| Action | read, write | Write: POST, PUT, PATCH, DELETE or any state change. Read: GET with no state change |

## STRIDE Questions

Ask every question for every endpoint. Record "applies" with code evidence, or "not applicable" with a reason.

### Spoofing
- Can the caller act without valid authentication? Is the token or session checked on this route?
- Can a caller pass another tenant, user, or widget identifier and be treated as that identity?

### Tampering
- Is every input parameter validated server-side for type, format, length, and allowed values?
- Is input stored and later rendered (stored XSS) or used in queries, paths, or commands (injection)?
- Can a write change fields the caller should not control (mass assignment)?

### Repudiation
- Are state changes written to an audit log with actor, time, and before and after values?
- Can the audit entry be skipped when the request fails partway?

### Information Disclosure
- Does the response return more fields than the caller needs (internal ids, rules, secrets)?
- Do error messages expose stack traces, SQL, or internal paths?
- Can a public caller enumerate identifiers or read another tenant's data?

### Denial of Service
- Are payload size, nesting depth, item counts, and rate limited?
- Does any path do unbounded recursion, loops, or expensive work per request?
- Can a cache miss or invalid entry be forced repeatedly?

### Elevation of Privilege
- Is the required role or permission checked on the server for this exact action?
- Can an object id from another tenant or owner be used (IDOR)?
- Does a failure in a security check fail open?

## Boundary Controls

Record each control per endpoint with file:line, or "missing": authentication, authorization (role or permission), tenant isolation, input validation, output encoding, rate or size limits, cache handling, audit logging. Note any control that fails open (an error leads to allow or show).

## Endpoint Kind Focus

| Kind | Look hardest at |
|------|-----------------|
| public read | Information Disclosure, Spoofing, Denial of Service, fail-open logic |
| public write | Tampering, Denial of Service, Spoofing |
| admin read | Elevation of Privilege (IDOR, tenant), Information Disclosure |
| admin write | Tampering, Elevation of Privilege, Repudiation |
