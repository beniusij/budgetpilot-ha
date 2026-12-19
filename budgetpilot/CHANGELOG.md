# Changelog

## [0.4.113] — 2026-12-19

### Internal

- **Code is now type-checked by the new, faster TypeScript 7;** the linter and the project's own checks stay on TypeScript 6 until they support the new version.
- **Guides to writing unit, page and end-to-end tests are now in the docs,** and the agent instructions say to read the right one before creating or changing a test. Agents may now update an existing test when the behaviour it checks changes on purpose, rather than asking first; they still may not weaken a test to make it pass.
