# Constituent codes

Constituent codes are tags/segments applied to a constituent — "Board Member", "Major Donor", "Alumni", "Volunteer", "Lapsed Donor". Simpler than custom fields: just a code value with optional date range. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## ⚠️ Inconsistent paths

- List/get use a `constituents/` prefix: `GET /constituents/{id}/constituentcodes`, `GET /constituents/constituentcodes`, `GET /constituents/constituentcodes/{constituent_code_id}`
- Create/edit/delete do **not**: `POST /constituentcodes`, `PATCH /constituentcodes/{id}`, `DELETE /constituentcodes/{id}`
- Lookup of valid values: `GET /constituentcodetypes`

## Create — `POST /constituentcodes`

```json
{
  "constituent_id": "280",
  "description": "Volunteer",
  "start": { "y": 2004, "m": 12, "d": 12 },
  "end": { "y": 2005, "m": 11, "d": 13 }
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `constituent_id` | ✅ | |
| `description` | ✅ | The code value — must be an entry in the **Constituent Codes** table (`GET /constituentcodetypes`). |
| `start` / `end` | | **Fuzzy date** objects. |
| `sequence` | | Ordering integer; sequence `1` is treated as primary. |

## Read shape

Adds read-only `inactive`, `date_added`, `date_modified`:

```json
{
  "id": "144", "constituent_id": "280", "description": "Board Member",
  "start": { "y": 2005, "m": 1, "d": 1 }, "inactive": false
}
```

## Gotchas

- The value field is `description`, and it must match a Constituent Codes table entry (text on write). See `code-tables.md`.
- Mind the path inconsistency: list with `/constituents/constituentcodes`, write with `/constituentcodes`.
- Dates are fuzzy date objects.
