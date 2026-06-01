# API conventions (dates, money, pagination, rate limits, errors)

These apply to nearly every endpoint. The single most common source of bugs is assuming one convention holds everywhere — dates in particular vary by resource.

## Base URLs

`https://api.sky.blackbaud.com` + a per-API, per-version prefix:

| API | Prefix |
|---|---|
| Constituent (constituents, contact info, relationships, ratings, custom fields, education, codes, notes, actions) | `/constituent/v1` |
| Gift | `/gift/v1` (some edits live in `/gift/v2`) |
| Fundraising (campaigns, funds, appeals, packages) | `/fundraising/v1` |
| Opportunity | `/opportunity/v1` |
| List | `/list/v1` |
| Query | `/query/v1` |
| Code tables (generic) | `/codetable/v1` |

## Money

Amounts are always an object with a `value`, never a bare number:

```json
"amount": { "value": 250.00 }
```

This holds for gift amounts, gift-split amounts, campaign/fund/appeal goals, opportunity ask/expected/funded amounts, soft credits — everywhere.

## Dates — read carefully, this is inconsistent

There are **two** date representations and which one a field uses depends on the resource:

**1. Fuzzy date object** — used for human/biographical dates where parts may be unknown. Any of day/month may be omitted:

```json
"date": { "y": 2026, "m": 3, "d": 5 }   // full
"birthdate": { "y": 1961 }               // year only is valid
"start": { "y": 1992, "m": 7 }           // year+month
```

Used by: constituent `birthdate`, **notes**, **relationships**, **constituent codes**, **education** dates, and gift `payment` check/reference dates.

**2. ISO-8601 string** — used for system timestamps and some record dates:

```json
"date": "2015-08-26T00:00:00Z"
```

Used by: system `date_added` / `date_modified` (read-only, everywhere), **ratings**, **custom fields**, **actions**, **gifts** (`date`, `post_date`), **opportunities**, fundraising hierarchy dates.

When in doubt, check the resource's reference file — each one states which format its date fields use.

## Writes return only the new ID

A successful POST returns the new record's ID, not the full object:

```json
{ "id": "1281" }
```

Most creates return **HTTP 200** (constituent sub-resources); the Gift create returns **201**. If you need the full record after creating, do a follow-up GET. PATCH is a partial update — send only the fields you want to change.

## Pagination

List endpoints return an envelope:

```json
{
  "count": 50,
  "next_link": "https://api.sky.blackbaud.com/constituent/v1/constituents?limit=50&offset=50",
  "value": [ /* records */ ]
}
```

- `limit` = page size, `offset` = records to skip (**zero-based**). Default page size is commonly **500**, max **5000**, but it's per-endpoint — check the endpoint docs.
- `count` is the number of items in *this* page's `value` array, **not** a grand total — don't rely on it to know the total record count.
- `next_link` is a full URL for the next page when more results exist; following it is the most reliable way to page.
- **For sync jobs, follow `next_link` rather than manually incrementing `offset`.** `next_link` carries a `sort_token` that gives a stable, gap-free cursor even as data changes mid-pagination (especially when filtering by `last_modified`). Manual offsetting can skip or duplicate records during an active sync.

## Rate limits and quotas — two distinct throttles

**Short-term rate → `429 Too Many Requests`.** Roughly **5 calls/second** (SKY API Standard Edition). Response:

```
Retry-After: 1

{ "statusCode": 429, "message": "Rate limit is exceeded. Try again in 1 second." }
```

**Daily quota → `403 Forbidden`** with a quota message (~25,000 calls/day on Standard Edition). Response:

```
Retry-After: 406

{ "statusCode": 403, "message": "Out of call volume quota. Quota will be replenished in 00:06:46." }
```

Note `403` is *also* returned for permission failures — disambiguate via the `message`. **Always honor the `Retry-After` header** (it's in seconds). For `429`, retry shortly; for a quota `403`, wait for the window to renew. Use exponential backoff with jitter on top.

## Error codes

| Code | Meaning |
|---|---|
| 200 | Success (incl. most creates/updates) |
| 201 | Created (gift create) |
| 400 | Bad request — malformed body, or a code-table value that doesn't exist |
| 401 | Token expired/missing/invalid, or bad subscription key |
| 403 | No permission for the data/operation, **or** daily quota exhausted (check `message`) |
| 404 | Resource doesn't exist / bad URL |
| 415 | Missing/incorrect `Content-Type` (need `application/json` on writes) |
| 429 | Rate limit (per-second) exceeded |
| 500 | Blackbaud-side error — retry with backoff |
| 503 | Outage / planned downtime |

Error bodies generally look like `{ "statusCode": <int>, "message": "<text>" }`; some validation errors add more detail.

## Idempotency / avoiding duplicates

There is **no idempotency-key mechanism**. A retried POST can create a duplicate record. Design writes to be re-runnable:

- Search before creating constituents (by email, name, or `lookup_id`).
- Carry an external/business key (e.g. `lookup_id`) so you can detect an already-created record.
- On an uncertain result (timeout, `429`, `503` mid-write), query before re-POSTing rather than blindly retrying.
