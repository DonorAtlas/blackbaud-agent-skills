# Ratings

Ratings are assessments on a constituent — wealth screening, giving capacity, affinity/likelihood scores. Used to prioritize prospects. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Endpoints

- List for one constituent: `GET /constituents/{id}/ratings`
- Create: `POST /ratings` · Edit: `PATCH /ratings/{rating_id}` · Delete: `DELETE /ratings/{rating_id}`
- Lookups: `GET /ratings/categories`, `GET /ratings/categories/values`, `GET /ratings/sources`

> There is **no** "all constituents" list and **no** get-by-id for ratings in v1 — read them per-constituent only.

## Create — `POST /ratings`

```json
{
  "constituent_id": "280",
  "category": "Annual Giving Capacity",
  "value": 10,
  "source": "Blackbaud Analytics",
  "date": "2006-08-26T00:00:00Z",
  "comment": "Recently adjusted."
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `constituent_id` | ✅ | |
| `category` | ✅ | Must exist in the **Rating Categories** code table (`GET /ratings/categories`). |
| `date` | ✅ | **ISO-8601 string** (not fuzzy date). |
| `value` | | The rating value; its format is dictated by the category's type — can be a number (`10`) or a text/code value (`"$100,001 - $200,000"`). |
| `source` | | **Required if the category has a source.** Values from `GET /ratings/sources`. |
| `comment` | | Max 255 chars. |

## Read shape

Adds read-only `type` (the value's data type) and `inactive`:

```json
{
  "id": "579", "constituent_id": "280",
  "category": "Annual Giving Capacity - WP", "source": "Blackbaud Analytics - WP",
  "value": "$100,001 - $200,000", "type": "Text",
  "date": "2006-08-26T00:00:00Z", "inactive": false
}
```

## Gotchas

- The `category` must already exist as a Rating Categories code-table entry — write it as text, and a bad value yields `400`. See `code-tables.md`.
- `date` is ISO-8601 here, unlike notes/relationships/codes which use fuzzy dates.
- Match the `value` format to the category's configured type (numeric vs. range/text).
