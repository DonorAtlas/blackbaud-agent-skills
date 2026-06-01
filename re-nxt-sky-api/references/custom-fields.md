# Custom fields

Custom fields (a.k.a. attributes) attach arbitrary categorized key-value data to a constituent when built-in fields don't fit. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## ⚠️ The parent field is `parent_id`, NOT `constituent_id`

This is the #1 mistake with custom fields. The create body uses `parent_id` to point at the constituent — every other sub-resource uses `constituent_id`, but custom fields do not.

## Endpoints

- List for one constituent: `GET /constituents/{id}/customfields`
- List all: `GET /constituents/customfields`
- Create one: `POST /constituents/customfields`
- Create several at once: `POST /constituents/{id}/customfieldcollection`
- Edit: `PATCH /constituents/customfields/{custom_field_id}` · Delete: `DELETE /constituents/customfields/{custom_field_id}`
- Lookups: `GET /constituents/customfields/categories`, `.../categories/details`, `.../categories/values`

## Create — `POST /constituents/customfields`

```json
{
  "parent_id": "280",
  "category": "Anniversary",
  "value": "1986-01-22T00:00:00Z",
  "date": "2007-03-26T00:00:00Z",
  "comment": "Celebrated yearly"
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `category` | ✅ | Entry in the **Custom Field Categories** code table. |
| `parent_id` | | The constituent's ID (**not** `constituent_id`). |
| `value` | | Format is dictated by the category's `type` (Text, Number, Currency, Date, Boolean, CodeTableEntry). Number types require values > 0. |
| `date` | | **ISO-8601 string.** |
| `comment` | | Max 50 chars. |

## Read shape

Adds read-only `type`, `date_added`, `date_modified`:

```json
{
  "id": "73", "parent_id": "280", "category": "Committees",
  "value": "Strategic Planning", "type": "CodeTableEntry",
  "date": "2006-11-01T00:00:00Z", "comment": "Needs 3 months notice"
}
```

## Gotchas

- `parent_id`, not `constituent_id`.
- The `category` must exist in the Custom Field Categories table; the category's configured `type` dictates the shape of `value` (e.g. a `CodeTableEntry`-typed category expects a code-table value as text). See `code-tables.md`.
- `date` is ISO-8601 here.
