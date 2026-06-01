# Contact information (addresses, emails, phones, online presences)

A constituent can have many of each, categorized by `type` (a code-table value supplied as text). One per collection can be flagged as the primary. Base path: `/constituent/v1`.

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/constituent

## The read-vs-write asymmetry

- **Read** via the constituent-scoped collection: `GET /constituents/{id}/addresses` (and `/emailaddresses`, `/phones`, `/onlinepresences`). These are GET-only.
- **Write** via the top-level resource with `constituent_id` in the body: `POST /addresses`, `POST /emailaddresses`, `POST /phones`, `POST /onlinepresences`.
- **Update** a specific record: `PATCH /addresses/{id}`, etc.

All accept `include_inactive` on the list GET. All POSTs return `{ "id": "..." }`.

## ⚠️ Addresses use `preferred`, not `primary`

This is the single most common contact-info mistake. **Addresses** mark the main one with `preferred` and restrict contact with `do_not_mail`. **Emails, phones, and online presences** use `primary`.

## Addresses

`POST /addresses`:

```json
{
  "constituent_id": "280",
  "type": "Home",
  "address_lines": "123 Main St",
  "city": "Anytown",
  "state": "MD",
  "postal_code": "21000",
  "country": "United States",
  "preferred": true,
  "do_not_mail": false
}
```

Other fields: `county`, `suburb` (mutually exclusive with `city`), `region`, `information_source`, `start`/`end` (dates), `cart`, `lot`, `dpc`. `type` is **required**.

## Email addresses

`POST /emailaddresses`:

```json
{
  "constituent_id": "280",
  "type": "Email",
  "address": "john@example.com",
  "primary": true,
  "do_not_email": false,
  "inactive": false
}
```

`type` and `address` are **required**.

## Phones

`POST /phones`:

```json
{
  "constituent_id": "280",
  "type": "Home",
  "number": "843-555-1234",
  "primary": true,
  "do_not_call": false
}
```

`type` and `number` are **required**.

## Online presences

Social profiles, websites, handles. `POST /onlinepresences`:

```json
{
  "constituent_id": "280",
  "type": "Website",
  "address": "https://example.com",
  "primary": true
}
```

`type` and `address` (the URL/handle) are **required**.

## Notes / gotchas

- Setting a new record's `primary`/`preferred` to `true` demotes the previous one of that kind.
- The per-channel "do not contact" flags differ in name: `do_not_mail` (address), `do_not_email` (email), `do_not_call` (phone). Online presence has none.
- Each `type` ("Home", "Business", "Email", "Website", …) is a code-table value — enumerate valid values via the matching lookup endpoint (e.g. `GET /constituent/v1/addresstypes`, `/phonetypes`) and see `code-tables.md`.
- You can also set contact info inline when creating the constituent — see `constituents.md`.
