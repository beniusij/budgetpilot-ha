# Changelog

## [0.4.71] — 2026-11-29

### Internal

- **A /no-comments command cuts code comments down to what is essential.** On request, a review agent reads a set of files cold and deletes every comment that is not needed: notes that tools read, legal headers, constraints from outside the code and one-line pointers to the docs survive. A check then proves that nothing but comments changed, and anything the comments were excusing is listed for a separate change rather than fixed. Comments in tests are left alone unless they are asked for. A push is refused while the branch adds comments nobody has reviewed; running the command on just those comments clears it, and comments already in the code are never touched. The rule that a non-null assertion needs a comment is dropped: the code beside it should show why it is safe.
- **A coding agent can no longer finish a turn that leaves lint, the type check or the design checks failing.** When the turn changed app code, those three checks run as the agent stops (about seven seconds) and, if one fails, the agent is sent back to fix it with the output. It gets one retry: if the checks still fail it is let go and the failure is shown to you instead of looping. Tests, coverage and the Rust checks stay with the full verify and CI.
- **The roadmap's tasks move from the vault to GitHub.** Each phase is a GitHub project with one issue per deliverable, a Roadmap project shows the phases and bigger features on a timeline, and the vault keeps the reasoning each issue links to. Phase 1 now ends at the closed beta, with the public launch opening Phase 2. Feedback is filed as an issue from now on, the old feedback list is an archive, and the agent instructions and working terms describe how a card moves with its pull request.
