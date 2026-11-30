# Changelog

## [0.4.73] — 2026-11-30

### Internal

- **Some unused internal code is removed.** A few helpers that nothing in the app called, and the tests that only covered them, are gone. Nothing changes in how the app works.
- **Comments in those files are trimmed to what is essential.** Notes that restated the code or referred to the old Notion storage are gone. Nothing changes in how the app works.
- **A safeguard for saved bill and loan icons.** A check now fails if an icon that a bill or loan may already have saved is renamed or removed, which would have left it showing no icon. Nothing changes in how the app works.
