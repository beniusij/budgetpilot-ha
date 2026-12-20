# Changelog

## [0.4.120] — 2026-12-20

### Fixed

- **A Revolut statement exported abroad no longer imports its transactions a second time.** Revolut dates each transaction in the time zone the export was made in, so an export made in Japan put late-evening UK payments on the next day and they came in again as new. Revolut transactions are now recognised by the running balance Revolut prints beside them, which no time zone changes, and a re-export updates the date instead of adding a copy. Transactions imported before this are matched once to the same payment dated a day either side: the review shows each in amber as *moves date*, with a *Not the same charge* box to import it as new instead. A date move into or out of a closed month is refused until the month is reopened, and so is a re-imported transaction from any bank whose date the bank changed across a closed month.
