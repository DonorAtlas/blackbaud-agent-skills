# Constituents

The constituent is the core record — a person (`Individual`) or organization (`Organization`). Everything else attaches to it via `constituent_id`. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Always search before creating

RE NXT does **not** enforce uniqueness on name or email, so creating without checking produces duplicates. Search first.

```
GET /constituent/v1/constituents/search?search_text=john@example.com
```

Query params:

| Param | Notes |
|---|---|
| `search_text` | **Required.** Matches name, email, phone, address, lookup ID. |
| `search_field` | Restrict to a field, e.g. `lookup_id`. |
| `include_inactive` | Include inactive constituents. |
| `strict_search` | `true` excludes phonetic/fuzzy matches. |
| `limit` / `offset` | Pagination (default 500, max 5000). |

Response is the standard envelope; each match has at least `id` (the immutable constituent ID you'll use everywhere), plus summary fields like `name`, `lookup_id`, `address`, `email`:

```json
{ "count": 1, "value": [ { "id": "280", "name": "John Doe", "lookup_id": "8-10000848" } ] }
```

## Get / list

- One: `GET /constituents/{id}`
- Many: `GET /constituents` — useful params: `constituent_id` (repeatable or comma-separated), `list_id`, `constituent_code`, `custom_field_category`, `postal_code`, `include_inactive`, `include_deceased`, `date_added`, `last_modified`, `sort`, `limit`, `offset`.

Read object fields include: `id`, `type`, `first`, `last`, `name`, `lookup_id`, `title`, `suffix`, `gender`, `marital_status`, `birthdate` (**fuzzy date** `{y,m,d}`), `deceased`, `inactive`, `fundraiser_status`, `date_added`/`date_modified` (read-only ISO), and nested `address`/`email`/`phone`/`online_presence` summaries.

## Create — `POST /constituents`

Minimum required:
- **Individual:** `type: "Individual"` + `last` (in practice send `first` too).
- **Organization:** `type: "Organization"` + `name`.

You can include inline contact info on create (a convenient single call):

```json
{
  "type": "Individual",
  "title": "Mr.",
  "first": "John",
  "last": "Doe",
  "lookup_id": "MY-EXTERNAL-123",
  "birthdate": { "y": 1980, "m": 7, "d": 14 },
  "address": {
    "type": "Home",
    "address_lines": "123 Main St",
    "city": "Anytown",
    "state": "MD",
    "postal_code": "21000",
    "country": "United States",
    "preferred": true
  },
  "email": { "type": "Email", "address": "john@example.com", "primary": true },
  "phone": { "type": "Home", "number": "843-555-1234", "primary": true }
}
```

Organization create:

```json
{ "type": "Organization", "name": "Acme Foundation", "lookup_id": "ORG-9001" }
```

Returns `{ "id": "..." }` (HTTP 200). Use that ID to attach everything else.

> **Two valid shapes for inline contact info.** Singular `email`/`phone`/`address` objects (shown above) work and are what most community examples use; the underlying schema also models `emails`/`phones`/`online_presences` **arrays**. Either may be used; if one is rejected by your tenant, try the other. Standalone creation of contact records is in `contact-information.md`.

## Update — `PATCH /constituents/{id}`

Partial update — send only changed fields:

```json
{ "first": "Jonathan", "inactive": true }
```

## Notes / gotchas

- `lookup_id` is a great place to stash an external system's ID so you can find the record again without name matching — central to dedup (see `conventions.md`).
- Code-table-backed string fields (`title`, `suffix`, `gender`, `marital_status`, contact `type`s) are sent as **text** on write and must match an existing code-table value (see `code-tables.md`).
- `birthdate` is a fuzzy date object, not a string.
- To link a person to an employer/school, the org must exist as its own constituent first; then create a relationship (`relationships.md`).
