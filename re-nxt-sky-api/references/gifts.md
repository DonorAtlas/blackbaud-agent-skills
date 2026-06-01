# Gifts

Gifts record money received. Every gift ties to the Campaign > Fund > Appeal hierarchy through **splits**. Base path: `/gift/v1` (some edits live in `/gift/v2` — see below).

Live docs: https://developer.blackbaud.com/skyapi/products/renxt/gift

## Create — `POST /gift/v1/gifts`

Returns **HTTP 201** with `{ "id": "..." }`. Canonical one-time cash donation:

```json
{
  "constituent_id": "280",
  "type": "Donation",
  "date": "2026-03-05T00:00:00",
  "amount": { "value": 100.00 },
  "gift_splits": [
    {
      "amount": { "value": 100.00 },
      "fund_id": "41",
      "campaign_id": "1",
      "appeal_id": "15"
    }
  ],
  "payments": [ { "payment_method": "Cash" } ],
  "post_status": "NotPosted",
  "post_date": "2026-03-05T00:00:00"
}
```

### Required fields

`constituent_id`, `type`, `date`, `amount.value`, and at least one `gift_splits[]` entry with `fund_id` + `amount.value`, and `payments[].payment_method`.

### Key fields

| Field | Notes |
|---|---|
| `type` | `Donation`, `Pledge`, `RecurringGift`, `RecurringGiftPayment`, `MatchingGiftPledge`, `GiftInKind`, `Stock`, `Other`, … |
| `subtype` | Optional gift subtype. |
| `amount.value` | The gift total (money object). |
| `gift_splits[]` | `fund_id` (**required**), `campaign_id`, `appeal_id`, `package_id`, and each split's `amount.value`. **Splits must sum to the gift total.** |
| `payments[]` | `payment_method` (`Cash`, `PersonalCheck`, `CreditCard`, `DirectDebit`, `Other`). For checks: `check_number`, `check_date` (fuzzy). For `Other`: `reference`, `reference_date` (fuzzy). For cards/debit: `account_token`, `bbps_configuration_id`, `bbps_transaction_id`, `checkout_transaction_id`. |
| `post_status` | `NotPosted`, `Posted`, `DoNotPost`. |
| `post_date` | Coupled to `post_status` — see below. |
| `is_anonymous`, `reference`, `lookup_id`, `constituency`, `batch_number`/`batch_prefix` | Optional. |
| `soft_credits[]` | `{ amount: {value}, constituent_id }` — credit another constituent. |
| `receipts[]`, `acknowledgements[]` | Optional receipt/ack blocks. |

### `post_status` ↔ `post_date` rules

- `DoNotPost` → `post_date` should be **null**.
- `NotPosted` → `post_date` is **required** but editable.
- `Posted` → `post_date` is **required** and **locked** afterward.

## Get / list

- One: `GET /gift/v1/gifts/{gift_id}` → full `GiftRead`.
- By lookup id: `GET /gift/v1/gifts/lookup_id/{lookup_id}` → `{ "id": "..." }`.
- Constituent giving summaries: `GetConstituentFirstGift` / `GreatestGift` / `LatestGift` (param `constituent_id`).
- List: `GET /gift/v1/gifts` — params: `constituent_id`, `campaign_id`, `fund_id`, `appeal_id`, `gift_type` (all comma-separated), `start_gift_date`/`end_gift_date`, `start_gift_amount`/`end_gift_amount`, `post_status`, `receipt_status`, `acknowledgement_status`, `sort` (`-` prefix = desc), `date_added`, `last_modified`, `list_id`, `limit`, `offset`. **If `list_id` is set, all other filters are ignored.**

## Editing gifts — note the v1/v2 split

Gift **v1** only supports targeted sub-resource edits: `EditGiftAcknowledgement`, `EditGiftReceipt`, `EditGiftCustomField`, `EditGiftNote`, `EditGiftAttachment`, `EditGiftTribute`, and `SellStockGift`. There is **no whole-gift PATCH in v1**. General field-level edits (amount, splits, payment info) and recurring-gift management moved to **Gift v2** (`/gift/v2/...`). For new development that needs to edit gifts, target v2.

## Gift sub-objects (read model)

- `gift_splits[]`: `id`, `amount.value`, `fund_id`, `campaign_id`, `appeal_id`, `package_id`.
- `payments[]`: `payment_method` plus the method-specific fields above (`account_token` for cards/debit, `check_number` for checks).
- `soft_credits[]`: `id`, `amount.value`, `constituent_id`, `gift_id`.
- `fundraisers[]`: `{ constituent_id, amount.value }` — credit to a fundraiser.
- `receipts[]`: `amount.value`, `date`, `number`, `status`.
- `balance.value`: remaining balance (e.g. on pledges).

## Gotchas

- **Resolve fund/campaign/appeal IDs first** — splits reference them by system **ID** (string), never by name. Get IDs from the Fundraising API (`fundraising-hierarchy.md`) and cache them per environment; they differ between tenants.
- **The constituent must exist first** — search/create via the Constituent API, then use that `id`.
- **Split amounts must sum to the gift total**, or the create is rejected.
- Money is always `{ "value": n }`.
- Credit cards: don't send raw card numbers — record a tokenized `account_token` from Blackbaud Payment Service / Blackbaud Checkout (or charge via an external processor like Stripe and record the gift).

## Live API reference

Gift API: https://developer.blackbaud.com/skyapi/products/renxt/gift — confirm exact fields/enums there, since Blackbaud extends them over time.
