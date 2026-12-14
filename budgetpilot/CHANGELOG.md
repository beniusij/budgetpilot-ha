# Changelog

## [0.4.97] — 2026-12-14

### Changed

- **The setup wizard calls the first member the primary user** rather than the household admin.
- **Needs, wants and savings now measures every month against the same income on every page.** The Overview, the month-end review and Analytics all take each bucket as a share of the take-home pay you set in Settings, or of the income that actually arrived when none is set. Before, the month-end review used the income that arrived even when take-home pay was set, so one month could show two different percentages. Analytics now also draws targets for a month with no take-home pay set.

### Fixed

- **The setup wizard no longer says each member signs in with a PIN.** There is no PIN or password, so the line is gone.

### Internal

- **A local report shows whether agents use the map**: of the coding sessions that changed code the map covers, how many read the map first, before the map existed and since.
- **The map of what else moves when something changes now covers the whole app**: the ledger, shared costs, months, savings and debt, and sync, plus how signing in, statement import, sync and a release run from start to end. The sign-in screen and first-run setup each have a feature reference, linked from the product notes that describe them, and the terms of service and the Resources guides each have a product note.
- **The income a month received is now worked out in one place** for the Overview, the month-end review and Analytics, and the transactions summary shares the rule for whose money a row is.
- **The map of what else moves when something changes now covers the Overview's figures**: free to spend, spendable cash, the budget still to spend, income received, and needs, wants and savings. It also follows two whole movements from start to end, switching the finance model and closing a month.
- **The coding assistant's starting page now only points the way**, to a short set of rule files it always reads and to the guides for each kind of task. The rules themselves are unchanged.
- **The product notes are now the home for what each page does**, with the page guides in the code describing how it is built, and the last pointers to rules that had moved now lead to where they live.
- **Every finished plan and design now says at the top that it is closed**, so nobody working on the code follows an old plan as if it were still to do. Two design notes that still described work as unfinished now say it is built.
