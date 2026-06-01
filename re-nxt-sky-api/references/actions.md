# Actions

Actions track interactions and tasks tied to a constituent — phone calls, meetings, mailings, emails, to-dos. Development officers use them to log cultivation activity. They live under the **Constituent API** (`/constituent/v1`), not a separate service.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Endpoints

- List for one constituent: `GET /constituents/{id}/actions` (sorted by action date, descending)
- List all: `GET /actions` · Get one: `GET /actions/{action_id}`
- Create: `POST /actions` · Edit: `PATCH /actions/{action_id}` · Delete: `DELETE /actions/{action_id}`
- Lookups: `GET /actiontypes`, `GET /actionstatustypes`, `GET /actionlocations`
- Sub-resources: action attachments, notes, custom fields (`/actions/attachments`, `/actions/notes`, `/actions/customfields`)

## ⚠️ `category` is a fixed enum; `type` is the open field

This trips people up. Action **`category`** is a fixed set of channels: `Phone Call`, `Meeting`, `Mailing`, `Email`, `Task/Other`. Action **`type`** is the open, code-table-driven descriptor (e.g. "Dinner Meeting", "Brochure/Invitation") from `GET /actiontypes`.

## Create — `POST /actions`

```json
{
  "constituent_id": "280",
  "category": "Meeting",
  "type": "Dinner Meeting",
  "date": "2015-08-26T00:00:00Z",
  "summary": "Sushi dinner celebration",
  "description": "Had dinner with Dr. Hernandez at Rafferty's",
  "status": "Closed",
  "completed": true,
  "completed_date": "2015-08-26T00:00:00Z",
  "direction": "Outbound",
  "outcome": "Successful",
  "priority": "Normal",
  "start_time": "18:30",
  "end_time": "21:30",
  "location": "Rafferty's",
  "fundraisers": ["252"],
  "opportunity_id": "23"
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `constituent_id` | ✅ | |
| `category` | ✅ | Fixed enum: `Phone Call`, `Meeting`, `Mailing`, `Email`, `Task/Other`. |
| `date` | ✅ | **ISO-8601 string** (not fuzzy date). |
| `type` | | Open descriptor from the **Action Types** table (`GET /actiontypes`). |
| `status` | | If the org uses custom statuses, an Action Status value; otherwise computed from `completed` + `date`. |
| `completed` / `completed_date` | | Booleans/ISO date. |
| `direction` | | `Inbound` / `Outbound`. |
| `outcome` | | `Successful` / `Unsuccessful`. |
| `priority` | | `Normal` / `High` / `Low`. |
| `start_time` / `end_time` | | 24-hour `HH:mm`. |
| `location` | | From `GET /actionlocations`. |
| `fundraisers` | | Array of constituent IDs (the assigned fundraisers). |
| `opportunity_id` | | Links the action to an opportunity. |
| `summary` / `description` | | Title / long detail. |

## Read shape

Reads expose both a human `status` ("Past due", "Completed") and machine `computed_status` (`PastDue`, `Completed`) plus `status_code` (`Pending`, `Closed`):

```json
{
  "id": "410", "constituent_id": "280", "category": "Mailing",
  "type": "Brochure/Invitation", "date": "2009-02-19T00:00:00Z",
  "completed": false, "computed_status": "PastDue",
  "status": "Past due", "status_code": "Pending", "fundraisers": ["252"]
}
```

## Gotchas

- `date` is ISO-8601 here, unlike notes.
- Don't confuse the fixed `category` enum with the open `type`.
- Whether `status` is freely writable depends on the tenant's custom-action-status configuration.
