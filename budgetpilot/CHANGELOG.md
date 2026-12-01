# Changelog

## [0.4.76] — 2026-12-01

### Internal

- **A loans check no longer fails when the month changes.** One automated check on the loans page assumed the current month was November 2026 and began failing on 1 December; it now sets its own date. Nothing changes in how the app works.
