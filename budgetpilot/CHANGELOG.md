# Changelog

## [0.4.74] — 2026-11-30

### Fixed

- **Syncing no longer gets stuck after a long stretch away from the hub.** A device that had changed more than about a thousand rows since it last reached the Home Assistant add-on, such as a year of imported statements, was turned away on every attempt and could never catch up. The add-on now takes a backlog of that size in one go.
