# Changelog

## [0.4.104] — 2026-12-19

### Internal

- **An update from the first release that stored data in the app's own database is now tested end to end.** A file written by that release is filled with a household's rows in every table, brought up to date by every migration since, and checked row by row, so a migration that loses or alters someone's data fails the full check before it ships.
