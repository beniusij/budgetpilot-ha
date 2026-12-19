# Changelog

## [0.4.110] — 2026-12-19

### Internal

- **Updates to the parts Taupa is built on now come from one bot, not two.** Dependabot is switched off; Renovate, which was already proposing the same updates, now proposes them alone, one at a time rather than in a weekly batch, and only once a new version has been out for a week, so a tampered release has time to be caught before it reaches Taupa.
