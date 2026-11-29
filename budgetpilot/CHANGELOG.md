# Changelog

## [0.4.72] — 2026-11-29

### Internal

- **The code map is now refreshed when a change is committed, not after a merge.** It used to be rebuilt in the background once a merge landed, which left the working copy changed and made the automatic release step skip, so several merges went out without a version. The refreshed map is now part of the commit that moved it, and release commits leave it alone.
- **The house rules for code comments and for writing tests are now written down.** Comments are kept only for a short list of reasons, and a push that adds one nobody has reviewed is still refused. Tests of an ordering need three or more items, a test must not rely on random data never containing a short value, and the notes on mutation testing now say why new helpers go in their own file.
- **The browser tests now run before every release is built.** The tests that sign in, import a statement and use the filters in a real browser used to be run by hand. They now run as part of publishing a release, and a failing run stops the release from being built or deployed.
- **Pull requests are now merged with a merge commit instead of a rebase.** Each one lands on the main branch as a single merge that keeps the commits it was reviewed with and can be undone in one step, and a branch is brought up to date by merging the main branch into it, so it is never rewritten or force-pushed. The written rules, the stacked-pull-request instructions and the plans that quoted the old method all say the same thing now.
- **The upload page's notes now say what the import review can and cannot see.** They claimed the review shows transactions you have deleted. It does not: a statement row that matches a deleted transaction appears as new in the review, and the import then brings the deleted transaction back, counted as updated.
- **The /no-comments command now fixes the code it flags, in the same pull request.** It used to list code that had leaned on a deleted comment and leave it for a separate change. It now makes those small fixes, such as a rename or a named check, as commits of their own after the comment cut, and stops to ask if one would change behaviour or an existing test. Its comment-only check also no longer mistakes a sentence that merely mentions a tool directive for the directive itself, so such a comment can finally be deleted.
