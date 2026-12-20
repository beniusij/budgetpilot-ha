# Changelog

## [0.4.117] — 2026-12-20

### Internal

- **When the coding assistant reviews a change, it now hands the review to a separate review agent without the reasoning of the session that did the work,** so the review reads the change as it stands; if no review agent can be started, it asks for the conversation to be cleared first.
- **Cutting a release now also raises the app's version in the record of the parts Taupa is built on,** and the release checks now notice when that record falls out of step, so installing the parts no longer rewrites it after every release. A release also refuses to start while any file it would change has edits not yet committed, so nothing unreviewed slips into it.
