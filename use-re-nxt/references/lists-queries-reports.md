# Lists, Query, Reports, Exports & Dashboards (Web View)

Five ways to pull, analyze, and extract sets of records:

- **Lists** — the modern Web View tool: build/filter/sort/save/share/export a set of one record type, with custom columns. CSV export. Dynamic (live) or saved.
- **Query** (Analysis › Query) — the deeper, database-rooted criteria tool. Static or dynamic. CSV **and** XLSX export. Feeds Lists, merges, the Query API, and Standard reports.
- **Standard reports** (Analysis › Standard reports) — pre-built formatted reports (PDF/CSV): LYBUNT, SYBUNT, Gift Detail and Summary, Donor Category, Top Donors, Pledge Status, Action Detail, etc.
- **Dashboards** (Analysis › Fundraising dashboards) — interactive analysis tiles you can drill into and spawn lists from.

**For an agent that just needs to pull a filtered set of records, the fastest path is usually: build a List → filter → choose columns → Export to CSV.**

## Lists

### Build and filter a new list
1. Open the record-type area (e.g. **Constituents**) — or reach lists via Work Center / Analysis.
2. **Add** → **Build a new list** (default filters appear).
3. **Choose filters** (or **Filters**) → add the criteria fields.
4. Select a filter to set its values, then **Apply filter**.
5. (Optional) **Show operator** → **All of** (match every criterion) or **Any of** (match any).
6. **Apply changes** to apply all filters.
7. **Columns** → choose fields (or **Select all**) → **Apply changes**.
8. (Optional) drag column headers to reorder; click a header to sort.
9. **Save** (see below).

Filters available depend on record type. **Constituent lists exclude deceased and inactive by default** — add the **Deceased** and **Inactive** filters to include them.
*(Help: bb-lists.html, bb-list-filters.html, bb-list-columns.html)*

### Save a list (and choose where/how)
1. **Save**.
2. **Changes to this list** (keep as a live, dynamic Web View list); or **Save as a new list** (copy); or push to Database View as **In database view as a static query** (snapshot, lands in the "RE NXT Lists" folder in Query) or **as a query list**.
3. Enter a unique name + description (≤250 chars).
4. Set sharing: **No one else can access** / **Others can view** / **Others can manage**.
5. **Save**.

### Export a filtered set to CSV (fastest data pull)
1. Open/build the list; apply filters via **Choose filters** → **Apply changes**.
2. **Columns** → pick fields → **Apply changes**.
3. **Export**.
4. Wait for the asynchronous export job; a **notification** appears in the top nav.
5. Select the **bell** icon → the notification → download the CSV.

CSV only; up to **500,000 records**. Filename = list name + date. **Download link expires after 4 hours** (or if the Blackbaud ID signs out). Requires **export rights** (admin grants via Settings › Control panel).
*(Help: bb-export-lists.html)*

### Manually add/exclude specific constituents
- In a Constituent list, **Add/Exclude** → **Add to this list** (search, select, **Add**) or **Exclude from this list** (search, select, **Exclude**). Manual changes persist independent of filters and only change when you edit them.
*(Help: bb-add-exclude-constituents-in-list.html)*

## Query (Analysis › Query)

### Create, run, and export a query
1. **Analysis › Query**.
2. **New query**.
3. Choose **Query type** (Constituent, Gift, Action, Event, …).
4. Choose **Query format**: **Static** (snapshot) or **Dynamic** (refreshes each run). **OK**.
5. In the editor: set criteria fields/operators, choose output fields (drag-and-drop), set sort order.
6. **Save** / **Save and close** — name/description, format/category, permissions, **Save**.
7. Run: **Run** from the query's menu; get results via the notification/bell.
8. Export: **Export** from the query menu → file name → **CSV** or **XLSX** (asynchronous).

Query exports **XLSX** as well as CSV (Lists are CSV-only). Concurrency limit: up to **2 queries per user, 10 per environment** at once (shared with Query API and Standard reports).
*(Help: bb-query.html, re-db-to-web-query.html)*

## Standard reports

### Run a standard report
1. **Analysis › Standard reports**.
2. Browse by category or search by partial name (optionally toggle **Only show my reports**).
3. The report's menu → **Run**.
4. Set options (include/exclude records, filter by categories, format).
5. Choose output: **PDF, CSV, or Anonymous** (PDF offers **Print report criteria**).
6. Find it under **Recently run** (last 14 days); **Get report** / **Download report**, or **Share**.

Reports over ~50,000 rows auto-convert to CSV even if PDF was requested. Use the menu's **Schedule** for recurring runs and **Copy report link** for a bookmarkable URL.
*(Catalog includes LYBUNT, SYBUNT, Gift Detail and Summary, Donor Category, Top Donors, Annual Statement, Pledge Status, Action Detail, etc. Help: bb-reports.html, bb-report-categories.html)*

## Dashboards

### Analyze, then pull the underlying records
1. **Analysis › Fundraising dashboards**.
2. Pick a tab: Overview, Campaigns, Funds, Appeals, Acquisition, Retention, Recapture, Opportunities, Actions, Benchmarking.
3. Select a total/metric to view the underlying records.
4. **Create list** to open those records as a filterable, exportable list.
*(Dashboard metrics refresh ~3+ hours after data changes; initial refresh up to 24 hours. Help: bb-analyze.html)*

## Gotchas
- **Lists ≠ Query.** Lists = modern web UI, CSV-only, simpler filters. Query = deeper criteria tool, CSV + XLSX. They interoperate (save a list as a static query / query list; start a list from a static query).
- Database-View query lists **can't be created/edited in Web View** but **can be selected** for lists/merges. Giving-score queries, VBA fields, Median/Mode summary fields, and NetCommunity fields aren't supported in Web View.
- Web-view results may differ from Database-View because Web View excludes records the user can't see.
- Constituent lists exclude deceased/inactive by default — add those filters to include them.
- **Exports/query runs/reports are asynchronous** — results arrive via the **notification bell**, not on-screen.
- Export needs **export rights** (admin, via Settings › Control panel); CSV-only; ≤500,000 records; **download link expires after 4 hours**.
- Concurrency caps: 2 queries/user, 10/environment (shared with Query API + reports); ≤~10 scheduled reports per time slot.
- List-column drag-to-reorder is implied but not explicitly confirmed in help; query-editor field ordering is confirmed drag-and-drop.
