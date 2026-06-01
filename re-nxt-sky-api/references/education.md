# Education

Education records track where a constituent studied — school, degree, class year, majors. Heavily used by universities and educational nonprofits. Base path: `/constituent/v1`. Note the endpoint is plural: **`/educations`**.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Endpoints

- List for one constituent: `GET /constituents/{id}/educations`
- List all: `GET /educations` · Get one: `GET /constituents/educations/{education_id}`
- Create: `POST /educations` · Edit: `PATCH /educations/{education_id}` · Delete: `DELETE /educations/{education_id}`
- Lookups: `GET /educations/schools`, `/educations/types`, `/educations/degrees`, `/educations/degreeclasses`, `/educations/statuses`, `/educations/subjects`, `/educations/departments`, `/educations/faculties`

## Create — `POST /educations`

```json
{
  "constituent_id": "7856",
  "school": "RIT",
  "type": "5-Year",
  "degree": "Bachelor of Science",
  "class_of": "2016",
  "majors": ["Software Engineering"],
  "minors": ["Japanese"],
  "date_entered": { "y": 2011, "m": 8 },
  "date_graduated": { "y": 2016, "m": 6 },
  "status": "Graduated",
  "gpa": 3.8,
  "primary": false,
  "campus": "Rochester"
}
```

Returns `{ "id": "..." }`.

### Fields

| Field | Req | Notes |
|---|---|---|
| `constituent_id` | ✅ | |
| `school` | ✅ | Entry in the **Schools** table (`GET /educations/schools`). |
| `type` | | Education Types table. |
| `degree` | | Degrees table. |
| `class_of` | | Graduation year **as a string** (note: it's `class_of`, **not** `class_year`). |
| `date_entered` / `date_graduated` / `date_left` | | **Fuzzy date** objects. |
| `majors` / `minors` | | Arrays of strings (Subjects table). |
| `status` | | Statuses table. |
| `primary` | | Whether this is the primary school association. |
| `gpa` | | Number. |
| `campus`, `known_name`, `social_organization`, `notes`, `department`, `faculty`, `subject_of_study` | | Mostly code-table-backed. |
| `registration_number` | | **UK only.** |

## Gotchas

- The field is `class_of` (string), not `class_year`.
- Education dates are **fuzzy date** objects, unlike ratings/custom-fields.
- Some fields are UK-only and populate based on the database's regional configuration.
- `school`, `degree`, `type`, `status`, majors/minors are code-table-backed — enumerate via the `/educations/*` lookup endpoints. See `code-tables.md`.
