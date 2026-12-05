# Changelog

## [0.4.83] — 2026-12-05

### Security

- **Two parts Taupa is built on have been updated to close known security holes.** One reads the PDF statements you import, where a maliciously crafted file could have run its own code. The other is the web server behind the app.
- **The part that moves you between screens has been brought up to date, closing more known security holes.** Nothing should look or behave differently.

### Internal

- **A PDF statement is now imported for real before each release.** The release checks open a made-up bank statement in a real browser and confirm the money going out and coming in is read correctly.
- **Known security holes in the parts Taupa is built on are now looked for automatically.** A check runs every week, and whenever those parts change, and fails on a serious one.
- **Updates to the parts Taupa is built on now arrive on their own, once a week, to be reviewed.**
