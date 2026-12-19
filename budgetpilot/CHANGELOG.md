# Changelog

## [0.4.100] — 2026-12-19

### Fixed

- **A bill's cost history now marks only the price in effect as Current.** An earlier price that a later change has replaced reads Previous, in a muted colour, instead of also reading Current. A change that has not started yet still reads Scheduled.
- **A budget change that fails to save now tells you.** Recording, editing or removing a cost change in a bill's history used to fail without any message; it now shows the usual error notice.
- **Five more actions now tell you when they fail.** Closing or reopening a month, refreshing investment prices, archiving transactions removed at the bank, and claiming a shared account as yours on the dashboard used to fail without any message; each now shows the usual error notice.

### Internal

- **A check now fails code that starts a save or a page change and neither waits for it nor says it is deliberately left running**, or hands such an action to a button or form that cannot wait for it. About sixty places were marked or fixed so it starts clean. It makes the lint check take about 13 seconds instead of 4.
- **A second check fails any action that hides the usual error notice and shows no error of its own.** It found the five actions above.
- **Roadmap cards gain a Ready for Review lane**: a card leaves Doing once its pull request is finished and every check has passed, and goes back to Doing while review comments are addressed.
