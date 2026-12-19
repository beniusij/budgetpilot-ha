# Changelog

## [0.4.102] — 2026-12-19

### Internal

- **The Nationwide and eToro importers and the price feed are tested at their edges**: unusual statement layouts, missing cells, and each price provider failing in turn.
- **The type checker now flags code that assumes a list or lookup always holds the item asked for**, across the whole app and its tests. Where the app relies on an item being there, it now stops with a clear error rather than carrying on with a missing value.
- **CI now checks each pull request in a stack against the one below it**, rather than against everything not yet merged, so mutation testing, the changed-line coverage check and the Rust check each look only at that pull request's own changes.
