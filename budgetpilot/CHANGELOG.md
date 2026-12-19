# Changelog

## [0.4.108] — 2026-12-19

### Internal

- **A check now fails when a doc names a function, component or setting that is no longer in the code.** It reads the page and architecture docs, the product notes and the agent instructions, and runs with the other checks before every commit and on every pull request. Twelve stale names in the page and architecture docs are fixed so it starts green.
