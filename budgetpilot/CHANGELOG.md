# Changelog

## [0.4.70] — 2026-11-29

### Added

- **You can move around Taupa from the keyboard.** Hold ⌘ (Ctrl on Windows) and press a number to open a page from the sidebar, in the sidebar's order: 1 Overview, 2 Transactions, 3 Bills, 4 Goals, 5 Analytics, 6 Accounts, 7 Reconcile, 8 Investments, 9 Loans. A page that is switched off keeps its number, so the others never move. ⌘, opens Settings and ⌘O opens Upload statements. ⌘[ and ⌘] go back and forward (Alt+← and Alt+→ on Windows). Each key is printed beside its page in the sidebar and on the Upload statements button, and pressing ? shows every shortcut in one list, including the search, month and category-menu keys you already had. After a shortcut opens a page, your next Tab starts on that page, and nothing happens while a dialog is open or the tour is running. A pro tip now points these shortcuts out too, and like the other tips it can be turned off with Show pro tips under Settings, This device.

### Changed

- **A statement with something to import now goes straight to the review.** Choose the account and the file, and if the file reads and has transactions to import, you land on the review without pressing Continue. A file with nothing new in it, such as one you have already imported, still waits on the first step, as does one Taupa could not check. Nothing is saved until you press Import. The review's header now says how many transactions the file holds and the dates they cover (and how many rows could not be read), so a wrong month is still easy to spot. Statements for investment accounts still wait for Continue.
- **The collapsed menu no longer shows the Taupa logo.** When the menu is narrowed to its icon strip, the first button is now the one that expands it again. The logo and name are back as soon as you widen the menu, and in the menu that slides over the page on a narrow window.
