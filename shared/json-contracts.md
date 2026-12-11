# JSON Contracts

## Input Contract

Top-level keys: `version`, `exportDate`, `diagramTitle`, `diagramId`, `processes`, `flows`, `summary`.

Each item in `processes[]`:

| Field | Meaning |
|-------|---------|
| `id` | `proc-N`, `actor-N`, or `store-N` |
| `type` | `tm.Process`, `tm.Actor`, or `tm.Store` |
| `name`, `description` | Free text. Names can contain `\n` |
| `url`, `method`, `parameters` | Set only on endpoint processes |
| `domainName`, `position`, `size` | Diagram layout. Ignore |
| `threats[]` | Marked threats (fields below) |

Each item in `threats[]`: `id` (8 hex), `title`, `description`, `severity`, `status`, `type` (STRIDE category), `mitigation`, `modelType`, `isai`.

**Endpoint process:** `type` is `tm.Process` and both `url` and `method` are non-empty. Only endpoint processes are reviewed and receive threats. All other items are context only.

`flows` may be empty. Do not fill it in.

## Output Contract

```json
{
  "version": "1.0",
  "threats": [
    {
      "data": {
        "id": "proc-9",
        "title": "Stored XSS via created PageUrl condition",
        "severity": "medium",
        "category": "Tampering",
        "description": "Threat and STRIDE details.",
        "mitigation": "Code-grounded mitigation."
      }
    }
  ]
}
```

Rules:

1. One entry per kept, revised, or new threat. Rejected threats are left out.
2. `data.id` is the endpoint process id (`processes[].id`). Several threats on one endpoint share the same `data.id`. There is no separate threat id.
3. `category` comes from the input `type`. Allowed values: `Spoofing`, `Tampering`, `Repudiation`, `Information Disclosure`, `Denial of Service`, `Elevation of Privilege`.
4. `severity` is lowercase: `low`, `medium`, `high`, `critical`.
5. Strip the `[MULTI]` prefix from titles. It has no meaning.
6. Input `id` (threat), `status`, `modelType`, and `isai` are not written. New threats are recorded in the review as `status: Open`, `isai: true`.
7. `version` is `"1.0"`. No other top-level keys.
8. Order entries by process id as in the input, then kept and revised threats before new ones.
