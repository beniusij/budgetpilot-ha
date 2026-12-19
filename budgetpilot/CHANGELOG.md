# Changelog

## [0.4.105] — 2026-12-19

### Internal

- **The Overview's check for whether to lead with your keep-back now tells the code that a pay category exists once it says yes**, so the page no longer tests for it a second time. The Overview reads the same.
- **A script measures how large the first code the app loads is once compressed, and fails when it passes a budget.** It counts the main bundle and anything the page loads with it, and ignores pages loaded on demand, so one heavy library pulled into the first load turns it red. It runs with the other checks before every commit and on every pull request, against a budget of 280,000 bytes.
