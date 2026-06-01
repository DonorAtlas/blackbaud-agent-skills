# Prospects & opportunities (major-gift fundraising, Web View)

Major-gift / moves-management work for a **fundraiser** (solicitor). The hub is the **Work Center** (Portfolio › Work Center), where a fundraiser sees their assigned constituents (**Portfolio**), **Actions**, **Opportunities**, **Gifts**, and **Unassigned** constituents. An **Opportunity** (called a **Proposal** in Database View) tracks one constituent's cultivation toward a major gift, carrying a **Status** (stage), funding amounts (**Ask / Expected / Funded**), Gift type, Likelihood, Campaign/Fund, Deadline, and assigned fundraisers. **Prospect research** lives on the constituent record's **Prospects tab** (requires the Prospect Research Management or Prospect Insights module).

## Key pages

| Page | How to reach | Notes |
|---|---|---|
| Work Center Overview | Portfolio › Work Center (auto-landing for fundraisers) | Assigned counts, **Needs Attention** (up to 25, with **Add action** / **Dismiss**), Actions (Past due/Upcoming/Completed), Gifts, Goals, Opportunities (Asked/Funded/Expected). `Change fundraiser` selector + **All fundraisers** for managers; per-list **Export** (CSV) |
| Work Center lists | Switch among Portfolio / Gifts / Actions / Opportunities / Unassigned | Per-row kebab menu exposes Assign fundraiser, Add opportunity, Change opportunity status, Edit opportunity |
| Opportunity record | From the Opportunities list, a constituent's Opportunities tile, or a gift record | Sections: Summary, Status (timeline + Show status history), Funding (Ask/Expected/Funded + linked gifts), Details (gift use, likelihood), Actions, Assigned to, Attachments, Custom fields. Buttons: `Change status`, `Edit opportunity`, `Mark inactive/active` |
| Prospects tab | Constituent record › **Prospects** tab | Ratings, philanthropic interests, financials, classification, assigned actions/opportunities (needs module) |

## Playbooks

### Add a new opportunity
1. Open the constituent's record (or Work Center › Opportunities › **Add opportunity**, then search/pick the constituent).
2. On the record, scroll to **Opportunities** › **Add opportunity**.
3. **Purpose** — the reason for the ask.
4. **Name** — an identifier.
5. **Status** — the current solicitation stage.
6. **Deadline** if applicable.
7. Under **Funding**, enter **Ask**, **Expected**, and (later) **Funded** amounts and dates.
8. Under **Assign to**, accept yourself (auto-assigned if you manage the constituent) or pick another suggested fundraiser.
9. Choose **Campaign** and **Fund**.
10. Choose **Gift type** and **Likelihood**.
11. **Save**.
*(Help: bb-opportunity-add-edit.html)*

### Edit funding amounts (Ask / Expected / Funded)
1. Open the opportunity record.
2. **Funding** section › **Edit**.
3. Adjust **Ask**, **Expected**, **Funded**.
4. **Save**.
*(The **Funded** amount does NOT auto-update when you link pledge/recurring payments — update it manually. Definitions: Ask = amount requested; Expected = realistic forecast; Funded = actually given. Help: bb-funding-amounts.html)*

### Advance an opportunity to the next stage
1. Open the opportunity record (or use the opportunity menu in a list, or the constituent record's Opportunities menu).
2. **Change status** (top, or in the Status section); from a list, **Change opportunity status**.
3. Select the **Status** reflecting where it stands.
4. Choose the **date** it entered this status.
5. (Optional) add a **Comment**.
6. **Save**. (Use **Show status history** / **View status history** to review or Edit/Delete prior statuses.)
*(Help: bb-opportunity-statuses.html)*

### Assign a fundraiser (build a portfolio)
1. Open the constituent record › **Assigned fundraisers** (or the constituent list row menu › **Assign fundraiser**).
2. **Assign**.
3. **Fundraiser** — search and select.
4. **Fundraiser type** — relationship context (e.g. Campaign, Event).
5. Set the **start date**; leave end date blank for ongoing.
6. **Reason for assignment**.
7. Under **Fundraising details**, enter **Intended fundraising amount** and choose **Campaign, Fund, Appeal**.
8. **Save**.
*(A person must first be a constituent and be **Mark as › Fundraiser** (with a username) before they can be assigned a portfolio. To remove an assignment, **End relationship** in Web View — deleting it outright is a Database-View admin action. Help: bb-solicitors-assign.html, bb-solicitors.html)*

### Bulk-assign unassigned constituents
1. **Portfolio › Work Center › Unassigned**.
2. (Optional) **Choose filters** / column options to surface the right prospects (e.g. by wealth rating).
3. Check the boxes next to the constituents.
4. **Assign fundraiser**.
5. Complete Fundraiser, Fundraiser type, dates, reason, fundraising details.
6. **Save**.
*(Help: bb-unassigned-constituents.html)*

### Log a cultivation action linked to an opportunity
1. From the constituent record (**Actions**) or the opportunity record (**Actions**), **Add action**.
2. Choose the action type (meeting, phone call, email, letter, task).
3. **Type** (e.g. Inquiry, Thank You).
4. **Priority** (High/Low) and **Date/Time**.
5. **Summary** and **Notes**.
6. **Status**; for calls/emails/mail, **Direction** (Outbound/Inbound).
7. Under **Assign to**, pick the fundraiser (defaults to you).
8. Under **Opportunity**, link the relevant active opportunity.
9. **Save**.
*(Help: bb-actions.html)*

### Review prospect research
1. Open the constituent record.
2. Select the **Prospects** tab.
3. Review **Ratings** (wealth rating shows as up to **five stars** in Web View; an A–G letter in Database View) and suggested ask.
4. Review philanthropic interests, financial/wealth data, moves-management classification.
5. Review the constituent's Opportunities and Assigned fundraisers shown there.
*(Depth of data depends on the Prospect Research Management / Prospect Insights module; without it, ratings show on a plain Ratings tab. Help: bb-prospects.html, bb-constituent-ratings.html)*

### Mark an opportunity inactive (archive without deleting)
1. Open the Opportunities list (Work Center) or the opportunity record.
2. **Mark inactive**.
3. To see it again: **Choose filters** › **Inactive** › **Apply changes**, then at the top of the list **Inactive** › **Include inactive** › **Apply filter**.
4. **Mark active** to resume.
*(Deleting an opportunity/proposal is routed through the constituent's Prospects tab and is historically a Database-View action. Help: bb-opportunity-manage.html)*

## Gotchas
- **Opportunity (Web) = Proposal (Database View)** — help pages use both (Proposal Status, Proposal Funding Amounts).
- **Funded** doesn't auto-update from linked pledge/recurring payments — set it manually.
- When linking opportunities to a gift, total applied opportunities **may not exceed the gift amount**.
- In Work Center you only see opportunities/constituents assigned to **you** — managers use **Change fundraiser / All fundraisers**.
- The **Prospects tab** and full research data need the Prospect Research Management / Prospect Insights module.
- Entering custom wealth ratings and the A–G letter rating are **Database-View** features; Web View shows the 5-star summary.
- Deleting a fundraiser assignment (vs. **End relationship**) is Database-View admin only.
- Unavailable Edit/Change options usually mean a permissions restriction.
