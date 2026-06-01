# Relationships

Relationships connect two constituents: spouse, parent/child, employee/employer, board member, etc. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## Endpoints

- List for one constituent: `GET /constituents/{id}/relationships` (defaults to **500** if you omit `limit` — paginate with `limit`/`offset`)
- List all: `GET /relationships`
- Get one: `GET /constituents/relationships/{relationship_id}`
- Create: `POST /relationships`
- Edit: `PATCH /relationships/{relationship_id}` · Delete: `DELETE /relationships/{relationship_id}`

## Reciprocity is automatic

When you create a relationship to another constituent, RE NXT **automatically creates the mirror relationship** on the other record. You provide both sides' types: `type` is this constituent's relation, `reciprocal_type` is the other's. For a man whose sibling is his sister: `type: "Brother"` (hers back to him) vs `reciprocal_type`/`type` depend on direction — model it as "from constituent A: `type` = A's role, `reciprocal_type` = B's role."

The created record exposes `reciprocal_relationship_id` so you can find/manage the mirror. To **suppress** auto-creation, set `do_not_reciprocate: true`.

## Create — `POST /relationships`

```json
{
  "constituent_id": "280",
  "relation_id": "461",
  "type": "Club",
  "reciprocal_type": "Member",
  "position": "Basketball Coach",
  "is_spouse": false,
  "is_organization_contact": false,
  "is_primary_business": false,
  "start": { "y": 1990, "m": 6, "d": 9 },
  "comment": "Coaches basketball every year."
}
```

Dates are **fuzzy date** objects. Returns `{ "id": "..." }`.

### Key fields

| Field | Notes |
|---|---|
| `constituent_id` | **Required.** The "from" constituent. |
| `relation_id` | The other constituent's ID. |
| `relation` | Use *instead of* `relation_id` to create the relationship against a **non-constituent** inline (a person/org not in the DB). |
| `type` / `reciprocal_type` | Both are values from the **Relationships** code table (`GET /relationshiptypes`). |
| `is_spouse`, `is_spouse_head_of_household`, `is_constituent_head_of_household` | Individual↔individual spousal flags. |
| `is_primary_business` | Whether the related org is this person's primary business. |
| `is_organization_contact`, `organization_contact_type`, `position` | For org↔individual: whether the person is a contact for the org, the contact type (Contact Types table), and their position. |
| `do_not_reciprocate` | `true` suppresses the auto-created mirror. |
| `start` / `end` | Fuzzy dates. |

## Read shape

`RelationshipRead` adds read-only `id`, `name`, `first_name`, `last_name`, `reciprocal_relationship_id`, `date_added`, `date_modified`:

```json
{
  "id": "127", "constituent_id": "280", "relation_id": "410",
  "type": "Wife", "reciprocal_type": "Husband",
  "is_spouse": true, "name": "Wendy Hernandez",
  "reciprocal_relationship_id": "43", "start": { "y": 1990, "m": 6, "d": 9 }
}
```

## Gotchas

- To link a person to their employer, **both must be constituents** — create the org constituent first (`constituents.md`), then the relationship.
- `type`/`reciprocal_type` must be valid Relationships code-table entries; sample values include `Employer`, `Employee`, `Husband`, `Wife`, `Board Member`, `Club`, `Member`, `Friend`, `Volunteer` (full list via `GET /relationshiptypes`, tenant-configurable).
