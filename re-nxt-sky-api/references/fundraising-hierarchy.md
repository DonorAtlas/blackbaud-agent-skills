# Fundraising hierarchy (campaigns, funds, appeals, packages)

RE NXT organizes fundraising as **Campaign > Fund > Appeal**, with **Packages** under appeals. Base path: `/fundraising/v1`.

- **Campaign** — top-level initiative ("Annual Fund 2026", "Capital Campaign").
- **Fund** — where money is designated ("General Operating", "Scholarship Fund").
- **Appeal** — the solicitation that generated the gift ("Spring Direct Mail", "Year-End Email").
- **Package** — a specific piece within an appeal (a particular mailing).

A gift's **splits** reference these by ID (see `gifts.md`).

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/fundraising

## ⚠️ This hierarchy is READ-ONLY via the SKY API

There is **no** `POST`/`PATCH`/`DELETE` for campaigns, funds, appeals, or packages. You can only read them; you create/edit them in the RE NXT UI. (The only writable things here are attachments, custom fields on these records, documents, and fundraiser assignments/goals — not the records themselves.)

So the integration job is usually: **read the hierarchy to map names → IDs**, then use those IDs in gift splits.

## Endpoints

- Campaigns: `GET /campaigns`, `GET /campaigns/{id}`, `GET /campaigns/categories`
- Funds: `GET /funds`, `GET /funds/{id}`, `GET /funds/categories`
- Appeals: `GET /appeals`, `GET /appeals/{id}`, `GET /appeals/categories`
- Packages: `GET /packages`, `GET /packages/{id}`

List params: `date_added`, `last_modified`, `sort_token`, `include_inactive`, the matching ID filter (`campaign_id`/`fund_id`/`appeal_id`/`package_id`, repeatable), `limit`, `offset`.

## Shapes

**Campaign / Appeal** — `id`, `category`, `description` (display name), `start_date`, `end_date`, `goal` (money object), `inactive` (computed from dates), `lookup_id`, `date_added`, `date_modified`.

**Fund** — same as Campaign **plus** `type` (Fund Types table).

```json
{
  "count": 8,
  "next_link": "https://api.sky.blackbaud.com/fundraising/v1/campaigns?offset=3&limit=3",
  "value": [
    { "id": "1", "category": "Annual", "description": "Annual Campaign",
      "goal": { "value": 2000000 }, "inactive": false, "lookup_id": "ANNUAL_01",
      "start_date": "2000-01-01T00:00:00Z", "end_date": "2020-12-31T00:00:00Z" }
  ]
}
```

**Package** — note its date fields are `start`/`end` (NOT `start_date`/`end_date`), and it carries `appeal_id`:

```json
{
  "id": "1", "appeal_id": "17", "description": "Newsletter Envelope",
  "category": "...", "default_gift_amount": { "value": 0 }, "goal": { "value": 0 },
  "start": "2000-01-01T00:00:00Z", "end": "2000-12-31T00:00:00Z",
  "notes": "...", "recipient_count": 3, "inactive": false, "lookup_id": "Newsletter"
}
```

## Gotchas

- Read-only — don't try to create funds/campaigns/appeals via the API.
- Goals are money objects `{ "value": n }`.
- Packages use `start`/`end`; the other three use `start_date`/`end_date`.
- IDs are tenant-specific — re-resolve them per environment; never hard-code across tenants.
- These IDs feed gift `gift_splits[].fund_id` / `campaign_id` / `appeal_id` / `package_id` (`gifts.md`).
