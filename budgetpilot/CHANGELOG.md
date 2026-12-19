# Changelog

## [0.4.103] — 2026-12-19

### Changed

- **Rows the import review will skip are easier to read.** A row already in your ledger, linked to one that is, or dated before the household started is now shown in muted text instead of faded out, so its date and the reason it is skipped stay legible.

### Fixed

- **A screen reader can jump straight to the setup and sign-in screens' content**, and announces the Transactions table's last column as Actions instead of an empty heading.

### Internal

- **The browser tests now scan the main screens for accessibility problems**: sign-up, sign-in, Overview, Transactions and Upload are checked in both the dark and light themes for colour contrast, form labels, heading order, a main landmark and named table headings, so a regression stops the next release instead of waiting for someone to spot it.
