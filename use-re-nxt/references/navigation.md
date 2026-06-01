# Navigation & layout — the orientation map

Read this first. Every other playbook assumes you can find the main menu, the global search, and a record page.

RE NXT has two synced interfaces — the modern **Web View** (this skill) and the legacy **Database View**. You sign in with a **Blackbaud ID** and land on either the **Home page** or the **Portfolio › Work Center**, depending on your role/permissions (fundraisers with Work Center access land there automatically).

## The persistent landmarks (on every page)

- **Left main-navigation menu** — expand via the menu/hamburger icon. Top-level areas: **Portfolio** (incl. Work Center), **Constituents**, **Gifts**, **Communications**, **Events**, **Analysis**, **Online giving**, **Settings**, **Security**.
- **Global search box** at the top of every page (the "omnibar") — type a name/keyword and select a result to open any record. (Note: the help center doesn't document a literal "omnibar" label; treat it as the top-of-page search field. For precise filtering use the Constituents list instead.)
- **Notification (bell) icon** in the top nav — where asynchronous jobs (exports, query/report runs, batch approvals) deliver results and download links.
- **Account menu** (upper right) — Settings and Logout.
- **Question mark (?) icon** in the top menu bar — in-context Help / Help Center.

## Record-page anatomy

A record (constituent, gift, opportunity) is **one long, scrollable page of collapsible tiles/sections — not tabs.** At the top sits a **Profile information** header (name, spouse, assigned fundraisers, codes) and any **Alert**, plus action buttons like **Mark as** and **Apply workflow**. Below, you scroll through and expand sections. Inline **Add / Edit / menu (kebab)** controls live inside each section; most open a modal dialog.

## Page map

| Page | How to reach | Purpose |
|---|---|---|
| **Sign in** | Go to the org's RE NXT URL (e.g. app.blackbaud.com) and authenticate with Blackbaud ID | Routes you to Home or Work Center by role |
| **Home page** | Default landing for non–Work-Center users; else from main menu | Customizable dashboard of tiles (Recent gifts, My actions, trackers, Prospect Insights, benchmarks). `Customize page` button; per-tile gear icon; `Quick links`, `Add-in links`, `My team` tabs |
| **Main nav menu** | Left side, every page | Move between the major areas |
| **Global search** | Top of every page | Jump to any record |
| **Constituents** | Main menu › Constituents | Browse/filter/search/add/open constituent records; `Add`, `Choose filters`, `Find in this list`, `Submit Search`, `Map` |
| **Constituent record** | Open from search or a list | All data about one constituent, in tiles (Contact information, Relationships, Giving, Actions, Notes, Opportunities, Ratings, Custom fields, …) |
| **Gifts** | Main menu › Gifts | Gift entry, gift batches, receipting, acknowledgements, giving statements |
| **Portfolio › Work Center** | Main menu › Portfolio › Work Center (auto-landing for fundraisers) | A fundraiser's assigned constituents, actions, gifts, goals, opportunities. Tabs: Overview, Needs attention, Portfolio, Gifts, Actions, Goals, Opportunities, Unassigned. `Change fundraiser` selector for managers |
| **Analysis** | Main menu › Analysis | `Query`, `Standard reports`, `Fundraising dashboards` |
| **Settings** | Main menu › Settings (or account menu › Settings) | Tools, Control panel, **Tables** (code-table values), Portal settings, Security — mostly admin |

## Orientation playbooks

### Sign in and get your bearings
1. Open the RE NXT URL and sign in with the Blackbaud ID.
2. Note where you land: Work-Center-enabled fundraisers start in **Portfolio › Work Center**; everyone else on the **Home page**.
3. Find the left main-navigation menu (expand with the hamburger icon) and the global search box at top.
4. Use the **?** icon for in-context help.

### Find and open a record via global search
1. Click the global search box at the top.
2. Type the name/keyword.
3. Select the matching result to open the record.
(For precise filtering — e.g. by characteristics rather than name — use **Constituents** › list › **Choose filters** instead. See `constituents.md`.)

### Navigate a record page
1. Open the record (search or list).
2. Read the **Profile information** header and any **Alert** at top.
3. **Scroll down** and expand the collapsible tiles (Contact information, Relationships, Giving, Actions, …) — there are no tabs.
4. Use **Mark as** to change status or **Apply workflow** to start a workflow.

### Reach a fundraiser's Work Center
1. Main menu › **Portfolio** › **Work Center**.
2. Use the **Overview** tab, then switch tabs: Needs attention, Portfolio, Gifts, Actions, Goals, Opportunities, Unassigned.
3. Managers: use **Change fundraiser** (or **All fundraisers**) to view another portfolio.

### Open reports/dashboards
1. Main menu › **Analysis**.
2. **Fundraising dashboards** → pick a view (Overview, Campaigns, Funds, Appeals, Acquisition, Retention, Recapture, Opportunities, Actions, Benchmarking); **Standard reports** → run/export a report; or **Query** for criteria-based pulls. See `lists-queries-reports.md`.
3. On a dashboard, **Create list** drills into the underlying records.

## Gotchas
- Landing page depends on permissions; don't assume Home.
- Records scroll (tiles), they don't tab.
- "Navigation Enhancements" renamed things: "Fundraising/Work" → "Portfolio/Work Center"; gift features consolidated under **Gifts**; Online giving moved into the main menu. Old help screenshots may differ from the live UI.
- Home-page tiles refresh on a delay (prospect analytics quarterly, attention lists nightly, others up to ~60 min); refresh the browser to see Database-View edits sync in.
- Don't use developer.blackbaud.com / community.blackbaud.com / kb.blackbaud.com for help content (JS/Cloudflare-gated); the static `webfiles-sc1.blackbaud.com/.../rex/content/` pages are the readable source.

Help index: https://webfiles-sc1.blackbaud.com/files/support/helpfiles/rex/content/default.html
