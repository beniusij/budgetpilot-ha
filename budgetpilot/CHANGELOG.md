# Changelog

## [0.4.78] — 2026-12-02

### Added

- **Bills shows what each of your accounts needs for the month.** A new strip under the summary tiles has a tile for each of your accounts, and one for bills with no account set: the cash due that month, with the smoothed monthly cost beneath it. Yearly and quarterly bills count only in the month they fall due, so it tells you how much to have in each account on payday. It follows the month arrows and the Personal/Shared pick: Personal counts your own bills, Shared counts the shared ones, including any paid from your own account, in full.

### Fixed

- **A personal card repayment no longer appears under Shared.** On Transactions, a repayment filed as Personal — the one that settles your own card purchases — was listed in the Shared view and counted in its Transfers total. It now shows only under Personal, beside the purchases it settles, and a Shared repayment shows only under Shared. Repayments with no Personal or Shared setting still show in both.
