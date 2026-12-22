# Ledger

Ledger is a personal finance tracker for a household. It records every expense,
income entry and savings deposit, sets budgets against them, and turns the
numbers into a dashboard that answers three questions: where did the money go,
are we on budget, and how does this year compare with the last ones.

This repository holds the project overview and the release notes only. The
application's source code is private and is never published here.

## What Ledger does

- **Expenses**: a searchable, filterable and sortable table of every expense,
  with accounts, categories, payment methods, comments, tags and CSV export.
  Autofill chips suggest the rest of an expense from what you entered before.
- **Income**: income sources, every income entry in one table, annual
  summaries and income against budget.
- **Savings**: savings accounts, deposits and withdrawals, balances, and
  expenses that were paid out of savings.
- **Budgets and Planner**: budgets for spending categories, income and savings,
  progress bars for the current period, and a planner page to set them all in
  one place.
- **Dashboard**: month and whole-year summaries, spending by category, a look
  back against last year, multi-year charts and a budget track record.
- **Reports**: a "Year in review" with the top three of each section, standout
  expenses, money flow charts and budget guidance.
- **Multi Add**: add many expenses, income entries and savings deposits in one
  go.
- **Tags and notes**: tag anything, and keep notes on pages with an optional
  expiry.
- **Email summaries**: weekly, monthly and year-to-date spending summaries.
- **Settings**: per-user defaults, table and date formats, saved table sorts,
  appearance and compact mode.

Built with React Router 7, React 19, TypeScript, MUI, Prisma and MongoDB, and
hosted on Vercel. All dates and times are shown in Eastern time.

## Demo

https://qu-finances-demo.vercel.app

## Release notes

Newest first. Each month lists what is new, what was improved and what was
fixed.

### December 2026

**New**

- Phone layout: every page fits a phone screen with no sideways scrolling. The
  navigation opens as an overlay drawer, tables and money flow charts scroll
  inside their own area, the month picker shows pictures only, and forms no
  longer zoom the page in on an iPhone. The desktop layout is unchanged.
- Install Ledger as an app: add it to a phone's home screen or install it from
  a desktop browser, and it opens in its own window.
- "Wrap table cell text" setting in Settings > Table: long cell text wraps onto
  more lines instead of being cut off. Off by default.
- The phone navigation shows the current month's spending, savings and income
  against budget, above the figures for the year.
- Year in review report under Dashboard > Reports: gold, silver and bronze
  banners for the top three of each section, standout expenses, a Filters
  dialog, annual income against output, money flow charts, monthly budget
  indicators and budget guidance.
- Budget track record on the dashboard: a thumbs up or down per budget for each
  of the last 5 to 20 years. It replaces the Look Ahead section.
- Tags for expenses, income entries and savings deposits, with a Tags page and
  a detail page per tag (edit, delete and per-tab filters).
- Savings deposit detail page. Deposit amounts across the app link to it.
- Savings deposits now record a time as well as a date.
- Notes: quick expire, and a detail page for each note.
- Settings redesign with its own navigation: Account, Defaults, Appearance,
  Table, Dates and Admin pages.
- Table and date preferences (lines, stripes, date formats) saved per user.
- Table sorts saved per user, with a "Saved sorts" list in Settings > Table.
- Default account and payment method saved per user.
- Google sign-in, with the signed-in account and session expiry in the account
  menu.
- Admin page to sign everybody out, with the last login and last seen time per
  user.
- "Years" dropdowns (5 to 30) on Annual Income Summary and Income vs Budget.
- Sortable Income Account List.
- Expense counts on the Accounts and Categories summaries link to the matching
  filtered Expenses view.
- "Clear filters" button on Savings All Transactions and All Income.
- Dialog save buttons show a spinner until the dialog closes.

**Improved**

- Alternating row colors in tables are on by default. A saved choice is kept.
- Dashboard look back: a short formula beside each row, and an even split
  between the chart and the figures on wide screens.
- Reports: money flow charts name the accounts they leave out.
- Hover cards open above the row for expense comments and on the dashboard
  summary.
- Date details popover restyled: relative time first, then Eastern and UTC.
- Every column of the Expenses table can be sorted.
- Narrower Tags and Account columns in the Expenses table.
- Compact mode also shrinks the Tags tab row, and every main page has the same
  tab row.
- Sign-ins last longer before asking again.
- Charts and form validation moved to the latest major versions of their
  libraries.

**Fixed**

- Stacked filters and summary cards had no gap between them on narrow screens.
- Expenses page crashed when sorting by Modifier.
- Filter rows changed height, and moved the table, when a filter was turned on.
- Settings content shifted when moving between sections.
- Editing an account without a category failed instead of asking for one.
- Income account names that differ only by upper or lower case are now blocked.
- Expense filter links with malformed ids no longer break the page.
- Default account and payment method were shared between users.
- Removed links to a retired income entry edit page.

### November 2026

**New**

- All Income tab: every income entry in one searchable, sortable and paged
  table, with an income source filter.
- Savings All Transactions tab: search, account and type filters, and paging.
- Dashboard summary: a whole-year view next to the month views.
- Dashboard summary: sortable Income Entries and Savings Deposits tables.
- Dashboard multi-year chart: year-range dropdown and a totals table with a
  percent change column and a saved sort.
- Dashboard Spending by Category tables: a Modifier column.
- Autofill chips also fill the time of day of the matched expense.
- Visitor log page with a map and a table of page visits.
- Sign-in form that browsers can save and autofill.

**Improved**

- Dashboard and Expenses pages load faster: fewer database queries and smaller
  responses.
- Savings page loads much less data per row.
- Dashboard chart tooltips are wider, stay on screen and are no longer see
  through.
- Dashboard year charts label the y-axis with the series that sets its scale.
- Source icons in the income source and savings account filters.
- Income tables show amounts in the regular text color.

### October 2026

**New**

- Add a new account inline while adding an expense, a savings deposit or an
  income entry, including in Multi Add.
- Multi Add carries the previous row's date into each new row.
- Dashboard: an Output metric, net cards, and look back and look ahead updates.
- Incomes table: a Rate Per Hour column.
- The app version popover shows the open database connections.

**Improved**

- Much shorter cold starts after a deployment or a quiet period.
- Dashboard category rows: centered figures, striped rows and a border on
  hover.
- Edit dialogs follow the dialog or popover display preference.
- Cleaner timing data in performance monitoring.

**Fixed**

- A summary email with no recipient set is skipped instead of reported as a
  failure.

### September 2026

**Improved**

- Summary emails: breakdowns grouped by account, selected payment methods in
  their own sections, a capped spending breakdown, restyled headings, and
  lighter markup so mail clients stop clipping the message.
- Budget progress: the window readout counts completed days, and a single bar
  is drawn when the period is the whole budget window.

### August 2026

**New**

- Moved the app from Remix 2 and React 18 to React Router 7 and React 19, on a
  newer build tool.
- Weekly, previous-month and quarterly year-to-date summary emails. The weekly
  email lists each category's expenses.
- Expense details page reworked: insights, charts and a comment timeline.
- "Paid from savings" expense filter, linked from the Range Insights cards.
- Savings summary shows month-to-date deposits and withdrawals.
- Dashboard look back: a total spent row that includes money paid out of
  savings, a Savings Spent row, and a this-year against last-year split bar.
- The period's own dates are shown beside the period bar.
- Updated current-year charts on the dashboard.
- Autofill suggestion chips show the account's category logo.
- Error and performance monitoring across the app.

**Improved**

- One shared budget progress bar everywhere. The part over budget is drawn as a
  darker tail.
- Autofill suggestions are ordered by how close they are to the day of the
  month.
- Searching the Expenses table keeps the other filters.
- Annual income summary loads with two database queries instead of ten.
- Refreshed figures on the Metadata page.

**Fixed**

- Savings Accounts Summary showed a balance of -$0.00.
- Multi Add > Recently Added was missing the modifier avatar.
- The version popover failed when deployment details were not available.

### July 2026

**New**

- Dashboard rework: month, year and look-around overview, pace cards with the
  projection formula spelled out, a "Last 5 years" cumulative spending section
  and metric dropdowns on the cumulative charts.
- Expenses table: quick filters and an advanced filter dialog.

**Improved**

- The add-expense dialog opens faster: accounts, income sources and savings
  accounts are cached and loaded ahead of time.
- Account and payment method lists sort without regard to upper or lower case.

**Fixed**

- Adding two expenses in a row could submit twice.

### June 2026

**New**

- Multi Add page: add batches of expenses, savings deposits and income entries
  in one save, with a Recently Added view.
- Autofill suggestions for savings deposits, based on the amount, including on
  Multi Add savings rows.
- Budget Planner page for spending, savings and income budgets, with totals.
- Left navigation summaries open in popovers with period dates, a percent row
  and animated bars.

**Improved**

- Compact mode uses a smaller font in tables.
