# Gifts & revenue (Web View)

Enter gifts one at a time via **Add gift** (from a constituent record, the Gifts/Fundraising area, or Home), or in bulk via **grid gift batches** (Gifts › Overview). Each gift has a **type** (one-time/donation, recurring, pledge, pledge payment, gift-in-kind, stock/property, other), an **amount** and **gift date**, a **receipt amount**, a **payment method**, and **gift splits** across Campaign/Fund/Appeal/Package. Gift records are expandable sections. Receipting is centralized in **Gifts › Receipts**. Giving rolls up onto each constituent's **Giving** tile.

## Key pages

| Page | How to reach | Notes |
|---|---|---|
| Gifts / Fundraising Overview | Main menu › Gifts › Overview | Hub for entry + batches. `Add` menu: Add a single gift / New grid batch / Add a batch of gifts. Unapproved batches section |
| Add a gift (single) | **Add gift** from a constituent record, Gifts area, or Home | Single gift form |
| Gift record | Select a gift's amount in a list / Giving history | Sections: Overview, Payment information, Acknowledgements and receipts, Soft credits, Pledge summary/schedule, Recurring gift summary, Custom fields, …; `Edit`, `Edit gift splits` |
| New grid batch | Gifts › Overview › Add › New grid batch | Create the batch container |
| Receipts (Receipt Manager) | Gifts › **Receipts** | Email/PDF receipts, mark status |
| Constituent Giving tile | On a constituent record, scroll to **Giving** | Rollups + `Work with gifts` |

## Playbooks

### Add a one-time donation
1. Open the constituent's record (or Gifts area, or Home) and select **Add gift**.
2. Enter **Amount** and **Gift date**.
3. Leave **Gift type** as one-time (default) or set it explicitly.
4. If the tax-deductible amount differs, select **Change receipt amount** and enter the deductible portion.
5. (Optional) check **Mark as anonymous**.
6. Choose **Payment method** (Cash, Check, Credit card, Direct debit, PayPal/Venmo, Other).
7. Set the gift splits: **Campaign**, **Fund**, **Appeal**, **Package**.
8. (Optional) add **Soft credits**, set **Acknowledgement** and **Receipt** status, set **Post status**, add a **Reference**.
9. **Save**.
*(Help: bb-gifts-add.html)*

### Split a gift across funds/campaigns
1. On the Add gift form, enter the total **Amount**.
2. Select **Split this gift**.
3. Enter **Campaign / Fund / Appeal / Package** and the amount for the first split.
4. **Add another split** for each allocation, or **Distribute evenly** to divide equally.
5. Ensure splits **total the full gift amount** (required — you can't save otherwise).
6. **Save**.
To split an existing gift: open the gift record › **Edit** › **Edit gift splits** (only **one-time cash** gifts are split-editable after the fact).
*(Help: bb-gift-splits.html)*

### Add a pledge and generate installments
1. **Add gift**; enter **Amount** and **Gift date**.
2. **Gift type** → **Pledge**.
3. Choose the **Payment method** (manual pledges only).
4. Choose the **Fund**.
5. Under **Pledge schedule**, choose frequency (Single, Monthly, Every two weeks, Quarterly, Annually, Custom).
6. Set the **Start date**.
7. Enter the number of installments (max 99) and select **Generate installments**.
8. Review the schedule preview; edit installment amounts/dates if needed.
9. **Save**.
*(Help: bb-pledge-gifts-add-pledge.html)*

### Apply a payment to an existing manual pledge
1. **Add gift**; enter **Amount** and **Gift date**.
2. **Gift type** → **Pledge payment**.
3. Choose the **Fund**.
4. Select **Apply to** › **Select pledges**.
5. Pick the pledge (applies to the first unpaid installment by default; redistribute manually or use **Distribute** to reset).
6. **Apply payment**.
7. **Save**.
*(Help: bb-pledge-gifts-add-manual-pymt.html)*

### Add a recurring gift
1. **Add gift**; enter **Amount** and **Gift date**.
2. **Gift type** → recurring.
3. Edit the schedule (defaults to monthly); optionally **Process additional payment now**.
4. Choose **Payment method** (typically credit card or direct debit for automatic processing).
5. Set Fund/Campaign/Appeal and any soft credits.
6. **Save**.
*(Recurring gifts have no fixed total, unlike pledges. Automatic payments land in **unapproved batches** you must approve — best practice daily. Status goes Active → Completed/Terminated and **cannot return to Active**. Help: bb-recurring-gifts.html)*

### Create, work, and approve a gift batch
1. **Gifts › Overview**.
2. **Add** › **New grid batch** (or **Add a batch of gifts**).
3. Enter a **Description**; optionally **Expected number of gifts** and **Total giving amount**.
4. Let the **Batch number** auto-assign (`GFT-YYYY-N`) or **Enter a specific batch number**.
5. (Optional) search for and apply an existing batch template.
6. **Create batch**.
7. In the grid, for each row enter **Constituent, Amount, Gift date, Gift type, Payment method** (configure **Payment details** for card/direct debit), **Fund**, optionally **Campaign/Appeal/Package**.
8. Use **Split**, **Add soft credits**, **Add fundraiser credits**, **Add custom fields** per row as needed.
9. Add rows with **Add a gift** (or Tab at the end of a row).
10. **Save and review**; resolve anything flagged in the **Status** column (exceptions block approval).
11. **Gifts › Overview › Unapproved batches**, select the batch number, **Approve** — this creates the gift records (asynchronous; you're notified when done).
*(Gift records don't exist until the batch is **approved**; only then do they appear in Database View. Only empty batches can be deleted — move gifts out first, via the ellipsis (…) menu › Delete. Help: bb-gifts-batch.html)*

### Receipt gifts (email)
1. **Gifts › Receipts**.
2. Under **Not receipted**, select the gifts.
3. **Email receipts (#)**.
4. Choose a receipt template.
5. Optionally mark gifts **receipted** or **acknowledged**.
6. **Send**.
For PDFs: under Constituents select donors › **Generate PDF receipts (#)** › name the task (appears under the **PDFs** tab) › choose a receipt-status option › **Generate (#)**. Use **Mark as receipted** to update status without producing a receipt, or **Mark as Do not receipt** to remove from the queue.
*(On printed/emailed receipts, the receipt amount shows as "Contribution amount." Help: rcptmgr-receiptmgr.html)*

### Set acknowledgement / receipt status on a gift
1. Open the gift record › **Acknowledgements and receipts** › **Edit**.
2. Set **Acknowledgement status** (Acknowledged / Needs acknowledgement / Do not acknowledge), letter, date.
3. Set **Receipt status** (Receipted / Needs receipt / Do not receipt), receipt date, number, and **receipt amount** (= gift amount minus donor benefits).
4. **Save**.
*(Help: bb-acknowledgements.html)*

### View a constituent's revenue
1. Open the constituent record; scroll to the **Giving** tile.
2. Review **Gifts Received, Committed but Not Paid, Soft Credits, Lifetime Giving, First/Latest/Greatest**.
3. **Work with gifts** under Giving history (or select the Lifetime giving total) to see individual gifts.
4. Select a gift's amount to open its full record.
*(Help: bb-constit-giving.html)*

## Gotchas
- **Batch gifts don't exist until approved**; approving creates and posts them and syncs to Database View. Exceptions in the **Status** column block approval. Only empty batches are deletable.
- **Splits must total the gift amount** or you can't save. Only one-time cash gifts can have splits edited later.
- New/updated gifts can take **≥30 minutes** to appear in lists.
- Three revenue rollups mean different things and are configured separately: **Gifts received** (cash-in-hand) vs **Committed** (pledges) vs **Recognition/Lifetime giving**. Counting **both** pledges and pledge payments in one category double-counts.
- **Recurring gift status is one-way** (can't go back to Active).
- Payment method doesn't apply to stock/property gifts; for pledges it's manual-pledge only.
- Web **Reference** = Database **Comments**; web **Custom fields** = Database **Attributes**.
