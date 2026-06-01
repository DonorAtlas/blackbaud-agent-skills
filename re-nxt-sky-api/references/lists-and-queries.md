# Lists and queries (bulk reads)

Two ways to pull filtered sets of records out of RE NXT beyond the per-resource list endpoints: **saved Lists** (simple, fast) and the **Query API** (powerful, async). Prefer Lists/collection endpoints for bulk extracts; reach for Query when your criteria can't be expressed otherwise.

## List API — `/list/v1`

A List is a saved set of records defined in the RE NXT UI. You reference it by ID to filter a collection endpoint.

**Enumerate available lists:**

```
GET /list/v1/lists?list_type=Constituent
```

Each list has `id` (a GUID string), `name`, `description`, `record_count`, `date_modified`, `last_modified_by_user_name`, `is_public`.

**Use a list to filter a bulk read** — pass its `id` as `list_id` to the resource's list endpoint:

```
GET /constituent/v1/constituents?list_id={list_id}
GET /gift/v1/gifts?list_id={list_id}
```

> **When `list_id` is set, all other filters on that call are ignored.** The list fully defines the set; combine only with pagination (`limit`/`offset`, `next_link`).

This is the simplest, most performant way to extract "the records on this saved list."

## Query API — `/query/v1`

The Query API runs RE Query criteria and returns results **asynchronously** via a job. Use it when you need filtering/output not reachable through Lists or collection params. It's a three-step pattern.

**1. Execute** (a saved query by id, or an ad-hoc query definition):

```
POST /query/queries/executebyid?product=RE&module=None
{ "id": 12345, "ux_mode": "Synchronous" }
```

`ux_mode: "Synchronous"` waits; otherwise it runs async. The response returns a job `id`. (An ad-hoc variant lets you POST a full query definition — filter, output fields, sort — without saving it first.)

**2. Poll the job** until complete:

```
GET /query/jobs/{id}?product=RE&module=None&include_read_url=OnceCompleted
```

- `include_read_url=OnceCompleted` adds the result download URL once the job finishes.
- Response carries `id`, `status` (running / completed / failed), and on completion a `sas_uri`.
- **Polling limits:** no more than once every **30 seconds** for background jobs (every **5 seconds** for interactive). Respect these.

**3. Download results** from the `sas_uri`:

- It's a plain pre-signed URL — **send no auth headers / subscription key** to it.
- It **expires ~15 minutes** after issuance. Treat it as a secret; download immediately, then discard.
- Results come back as a single blob behind the SAS URL rather than page-numbered.

## Gotchas

- `list_id` overrides all other filters on a collection call.
- Query is async — don't expect inline results from the execute call; poll, then download.
- Don't attach your Bearer token / subscription key to the `sas_uri` download.
- Remember the code-table text-vs-ID rule when building query filters: filter values use the **numeric** code-table entry ID, not text (`code-tables.md`).

## Live docs

- List API: https://developer.blackbaud.com/skyapi/products/renxt/list
- Query API: https://developer.blackbaud.com/skyapi/products/renxt/query

These are areas where exact request shapes evolve (Query especially) — confirm against the live docs.
