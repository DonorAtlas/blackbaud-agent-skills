# Constituents (Web View)

Constituents are the people and organizations the org tracks (donors, prospects, volunteers, board members). The **Constituents** area (main menu) is where you search, build lists, and open records. A constituent record is one scrollable page of collapsible **tiles**, each with inline **Add / Edit / menu** controls; most edits open a modal dialog that ends with **Save**.

## Key pages

| Page | How to reach | Notes |
|---|---|---|
| Constituents area | Main menu › Constituents | Search, `Choose filters`, Lists, Add/Edit Actions, Opportunities, Fundraiser Assignments, Constituent Map |
| Constituent record | Search or open from a list, select the name | Tiles: Contact information, Constituent codes, Relationships, Actions, Notes, Giving, Custom fields, Solicit codes, Consent, Attachments, Tags, Timeline; buttons `Mark as`, `Apply workflow`, `Work with gifts` |
| Add individual / organization | **New › Constituent › Individual** (or **Organization**) | |
| Duplicate management / Data health | Main menu › Constituents › **Duplicate management** (or **Data health** › Possible duplicates) | Find/merge duplicates |

## Playbooks

### Search for a constituent
1. Main menu › **Constituents**.
2. Type the name (or part) in the search box.
3. Select the result to open the record.
4. Can't find them? Open a constituent list and use **Choose filters** (filter icon) to narrow by characteristics.

### Add a new individual
1. **New › Constituent › Individual**.
2. Complete name and birth date.
3. Enter contact info: address, phone number, email.
4. (Optional) Under **Online presence**, **Add account** for a website/social handle.
5. (Optional) Under **Constituent codes**, **Add a constituent code**.
6. Choose a name format in **Addressee** and **Salutation** (pick **Custom** for a personalized format).
7. If **Possible duplicates found** appears, review — select the existing record if it's the same person; otherwise continue.
8. **Save**.

For an organization: **New › Constituent › Organization**, enter the org **Name**, then the rest mirrors the above.
*(Help: bb-constituents-add.html)*

### Add or edit an address
1. On the record, under **Contact information** select **Edit, Addresses**.
2. **Add new address** (or the Edit icon to change one).
3. Choose the **Address type** (e.g. Home / Business).
4. In **Address**, search and select it, or **Enter address without search** to type it manually.
5. Enter a valid date range if applicable.
6. Mark **Primary** and/or **Do not mail** as needed (exactly one address must be Primary). For a seasonal address, check **This address is seasonal** and add dates.
7. **Done**, then **Save**.
8. For a shared address, choose to update this record only or all records using it.
*(Help: bb-addresses.html)*

### Add or edit a phone / email
- Phone: Contact information › **Edit, Phone numbers** › **Add phone number** › set **Type** (Mobile/Home) and number › mark **Primary / Do not call / Inactive** › **Done** › **Save**. (First phone added becomes primary automatically; one must always be primary.)
- Email: Contact information › **Edit, Email addresses** › **Add email address** › set **Email type** (Home/Office) and address › mark **Primary / Do not email / Inactive** › **Done** › **Save**. (One must always be primary.)
*(Help: bb-phone-numbers.html, bb-email-addresses.html)*

### Add a relationship
1. On the record, scroll to **Relationships** › **Add**.
2. Choose **Individual relationship** or **Organization relationship**.
3. Search and select the related person/org; for a new one, use the search field then **New** to create it.
4. Complete the fields:
   - Individual↔individual: optionally check **This individual is the spouse**, set the relationship type/dates, choose **Head of household**.
   - Organization (employment): optionally check **Primary employment for the individual**, set **Contact type** and **Position**.
5. Add a **Notes** entry if useful.
6. If **Possible duplicates found** appears, review.
7. **Save**.

To change later: the relationship's menu › **Edit relationship**. To remove, prefer adding an **end date** over **Delete relationship** so history is preserved.
*(Help: bb-relationships.html, bb-constituents-add-relationship.html)*

### Add a note
1. From a constituent list, **Add note** on the constituent's menu; OR on the record, **Add note** under **Notes**.
2. **Type** — the kind of note (biographical, campaign interest, …).
3. **Date**.
4. **Summary** — short note (< 255 chars) or a synopsis.
5. **Note** — the full text.
6. **Save**. (Edit/Delete from the note's menu. The Notes tile shows only the 20 most recent — use the total link for all.)
*(Help: bb-notes.html)*

### Add an action (interaction/task)
1. **Add action** from the constituent's menu, an action list, or the record.
2. Choose the **action type**: meeting, phone call/text, email/DM/online, letter/mailing, or task.
3. **Type** — categorization detail (admin-configured).
4. Set priority **High/Low**, plus **date and time**.
5. Fill **Summary** / **Notes**; add location/phone/email depending on type.
6. (Optional) **Download appointment as file**.
7. Set the **status**; for calls/emails/mail set direction **Outbound/Inbound**.
8. Under **Assign to**, pick the assignee.
9. (Optional) link an **Opportunity**, add **Attachments**, fill **Custom fields**, use **Copy to** to copy the action to another constituent.
10. **Save**. (Manage many via an action list: **Choose filters** + **Refresh**, or the Actions total on the record. Actions tile shows only the 20 most recent.)
*(Help: bb-actions.html, bb-actions-manage-multiple.html)*

### Add a constituent code (tag/segment)
1. On the record, under **Constituent codes** select **Add a constituent code**.
2. Choose the value (admin-defined in **Settings › Tables › Constituent Codes**).
3. Save the record. Codes beyond the first three are behind the **"and # more"** link.
*(Help: bb-constituent-codes.html)*

### Add or edit a custom field
1. On the record, under **Custom fields** select **Add**.
2. **Category** — the custom field to add.
3. **Value** — the information to save.
4. Choose when to apply it to the record.
5. **Comment** — optional notes.
6. **Save**. (Edit/Delete from its menu.)
*(Web "Custom fields" = Database "Attributes." Help: bb-custom-fields.html)*

### Find and merge duplicates
1. Main menu › **Constituents › Duplicate management** (or **Data health** › the number under **Possible duplicates**).
2. Review the flagged pairs.
3. Select a pair to compare and confirm they're the same constituent.
4. Merge to combine into one.
5. During data entry, also heed the **Possible duplicates found** prompt — pick the existing record rather than creating a new one.
*(Auto-matching needs name + email/phone/address to match — orgs match on name only. Some merge functionality runs in Database View. Help: bb-duplicate-records.html)*

### Create and filter a constituent list
1. In the **Constituents** area, **Add** › **Build a new list**.
2. **Choose filters**, pick criteria, **Apply changes**.
3. For logic, **Filters** › **Show operator** › **All of** (every criterion) or **Any of** (any).
4. **Columns** → choose the fields to show → **Apply changes**.
5. **Save** → **Save as a new list** (dynamic, auto-updating Web View list) or **In database view as a static query** (frozen snapshot).
6. Enter a unique name + description (≤250 chars), set access, **Save**.
*(More on lists in `lists-queries-reports.md`. Help: bb-lists.html)*

## Gotchas
- Within **Contact information**, addresses/phones/emails each open from their own **Edit, …** link — not one combined edit screen.
- Many dialogs need **Done** (commit the item) **then Save** (commit the record) — two clicks.
- Exactly one Primary address, phone, and email at all times.
- Dropdown values (constituent codes, relationship/note/action types) are admin-set in **Settings › Tables**; if missing, add there first.
- Notes and Actions tiles show only the 20 most recent — use the total/full-list link to see all.
- Add/Edit/Delete visibility depends on user rights.
- Saving a list: **Save as a new list** (dynamic) vs **In database view as a static query** (snapshot) are very different outcomes.
