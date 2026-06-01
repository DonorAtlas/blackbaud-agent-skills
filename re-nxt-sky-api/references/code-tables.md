# Code tables (lookup/reference data)

Code tables are the reference lists behind categorized fields across RE NXT: titles, suffixes, relationship types, rating categories, constituent code types, action types, note types, and many more. They define what values are valid for a field.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent (per-resource lookup endpoints) and the Code Table API.

## Why this matters for writes

When you write a categorized value (a rating `category`, a custom-field `category`, a constituent code `description`, a contact `type`, a `title`), it must **already exist** in the relevant code table or the write fails with `400`. So integrations often: read the code table, ensure the value exists (or create it / have an admin create it), then write the record.

## Three ways to work with code tables

**1. Dedicated convenience endpoints** — many common tables have a purpose-built endpoint that returns the values directly. Examples seen across the Constituent API: `GET /constituent/v1/titles`, and the per-resource lookups referenced throughout the other references — `/relationshiptypes`, `/ratings/categories`, `/ratings/sources`, `/notetypes`, `/constituentcodetypes`, `/actiontypes`, `/actionstatustypes`, `/actionlocations`, `/educations/schools`, `/educations/degrees`, `/educations/types`, `/phonetypes`, `/addresstypes`, and so on.

**2. The generic Code Table API** — for tables without a dedicated endpoint (e.g. ethnicity), fetch entries by table id/name:

```
GET /codetable/v1/codetableentries/{table_id}
```

This returns entries as objects (each with an `id` and a text value), not bare strings. (A separate `nxt-data-integration/v1/re/codetables` service exists for creating new code tables; entry creation for certain user-defined/system tables is also supported via the Code Table API.)

**3. Resolving text ↔ numeric ID** — see the gotcha below.

## ⚠️ The text-vs-ID inconsistency

This is the headline gotcha. The *same* code-table value is referenced differently depending on what you're doing:

- **Creating/updating a record (POST/PATCH):** use the **text** value, e.g. `"title": "Dr"`.
- **Filtering in the Query API:** use the **numeric ID** of the code-table entry, not the text.
- **Looking up a table generically:** you need the table's id/name first.

So to filter a query by title you need the title's *ID*, not `"Dr"`. The practical pattern: fetch the code table once (`GET /codetable/v1/codetableentries/{table_id}`), build a text↔id map, use **text** on writes and the **id** in query filters.

## Entry shape

Generic code-table entries come back roughly as:

```json
{ "count": 3, "value": [
  { "id": 1, "description": "Caucasian" },
  { "id": 2, "description": "Hispanic" }
] }
```

(Field names for the text vary — `description` on classic RE tables, sometimes `value` in SKY responses. Confirm against the specific endpoint, since this is one of the less-consistent areas. Dedicated convenience endpoints like `/titles` may instead return a plain array of strings.)

## Gotchas

- Categorized write values must pre-exist in their table, or you get `400`.
- Text on write, numeric ID in Query filters — don't mix them up.
- Prefer a dedicated convenience endpoint when one exists; fall back to `/codetable/v1/codetableentries/{table_id}` otherwise.
