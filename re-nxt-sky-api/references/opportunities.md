# Opportunities

Opportunities track prospective major gifts through a pipeline (identification → cultivation → solicitation → close). Each links to a constituent (the prospect). Base path: `/opportunity/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/opportunity

## Endpoints

- Create: `POST /opportunities`
- List: `GET /opportunities` (params: `constituent_id` (repeatable), `list_id`, `search_text`, `include_inactive`, `date_added`, `last_modified`, `sort_token`, `limit`, `offset`)
- Get one: `GET /opportunities/{id}`
- Edit: `PATCH /opportunities/{id}` (no DELETE)
- Status history: `GET /opportunities/{id}/statushistories`
- Lookups: `GET /opportunitystatuses`, `GET /opportunitypurposes`

## Create — `POST /opportunities`

Required: **`constituent_id`, `name`, `purpose`**.

```json
{
  "constituent_id": "306",
  "name": "Scholarship Proposal",
  "purpose": "Research Endowment",
  "ask_amount": { "value": 10000 },
  "ask_date": "2026-07-30T00:00:00Z",
  "expected_amount": { "value": 10000 },
  "expected_date": "2027-05-15T00:00:00Z",
  "deadline": "2027-05-15T00:00:00Z",
  "campaign_id": "6",
  "fund_id": "12",
  "inactive": false
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Notes |
|---|---|
| `constituent_id` | **Required.** The prospect. Not editable after create. |
| `name` | **Required.** Max 255 chars; can't be set null. |
| `purpose` | **Required.** From `GET /opportunitypurposes`. |
| `ask_amount` / `expected_amount` / `funded_amount` | Money objects. |
| `ask_date` / `expected_date` / `funded_date` / `deadline` | ISO-8601. |
| `campaign_id`, `fund_id` | Hierarchy links. **There is no `appeal_id` on an opportunity.** |
| `status` | From `GET /opportunitystatuses` (sample: Identification, Research, Strategy, Cultivation, Solicitation, Proposal, Stewardship, Closed, Rejected, On hold, …). Tenant-configurable. |
| `likelihood` / `gift_type` | On **create/edit** you send these as code-table text; on **read** they come back as `opportunity_likelihood_name`/`opportunity_likelihood_id` and `gift_type`/`gift_type_id`. |
| `fundraisers` | Array of `{ constituent_id, credit_amount: {value} }`. |
| `inactive` | Boolean. |

## Read shape

```json
{
  "id": "2", "constituent_id": "306", "name": "Scholarship Proposal",
  "purpose": "Research Endowment", "status": "Strategy",
  "ask_amount": { "value": 10000 }, "expected_amount": { "value": 10000 },
  "funded_amount": { "value": 10000 }, "campaign_id": "6", "fund_id": "12",
  "fundraisers": [ { "constituent_id": "194", "credit_amount": { "value": 10000 } } ],
  "linked_gifts": [ "208" ],
  "opportunity_likelihood_name": "Definitely going to happen", "opportunity_likelihood_id": "177",
  "gift_type": "Pledge", "gift_type_id": "601"
}
```

## Status history

`GET /opportunities/{id}/statushistories` returns the stage timeline: each entry has `status_description`, `start_date`, `days_elapsed`, `comments`, `author_name`, `is_past_due`, `is_closed`.

## Gotchas

- Required on create: exactly `constituent_id`, `name`, `purpose`.
- `constituent_id` is immutable; PATCH can change the rest and requires nothing.
- No `appeal_id` (only `campaign_id` + `fund_id`).
- Money fields are `{ "value": n }`.
- `likelihood`/`gift_type` are write-as-text, read-back-as-name+id pairs.
