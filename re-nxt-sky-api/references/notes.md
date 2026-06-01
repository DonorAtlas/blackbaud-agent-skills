# Notes

Free-text notes attached to a constituent — useful for syncing comments/observations from external systems. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Endpoints

- List for one constituent: `GET /constituents/{id}/notes` (excludes RE NXT *Summary* notes)
- List all: `GET /notes` · Get one: `GET /notes/{note_id}`
- Create: `POST /notes` · Edit: `PATCH /notes/{note_id}` · Delete: `DELETE /notes/{note_id}`
- Lookup of note types: `GET /notetypes`

## Create — `POST /notes`

```json
{
  "constituent_id": "280",
  "type": "Personal",
  "date": { "y": 2015, "m": 8, "d": 25 },
  "summary": "Trivia",
  "text": "Dr. Hernandez is an avid Trekkie who quotes Captain Kirk in lectures."
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `constituent_id` | ✅ | |
| `date` | ✅ | **Fuzzy date** object (not ISO string). |
| `type` | ✅ | Entry in the **Notes** code table (`GET /notetypes`). |
| `summary` | | Title, max 255 chars. |
| `text` | | The note body. |
| `author` | | Defaults from the calling user's account if omitted. |

## Gotchas

- `date` is a fuzzy date object here.
- `type` must be a valid Notes code-table value (text on write). See `code-tables.md`.
- The per-constituent list endpoint omits Summary notes — they're not exposed there.
