# Changelog

## [0.4.69] — 2026-11-16

### Added

- **Lloyds statements can now be imported from a PDF as well as a CSV.** The current account's PDF is read: its hidden screen-reader text is left out, so a transaction reads the same from the PDF as from the CSV, and a PDF and a CSV of the same period add nothing the other already imported. A credit card PDF is not imported yet: dropping one says to use the card's CSV instead, until a card PDF has been checked against its CSV for the same period.

### Changed

- **Transactions and Bills now take their Personal / Shared choice from the top bar, like the Overview and Analytics.** If you share money with someone and split costs in proportion, pick Personal or Shared once and Transactions and Bills show that side, with the same pick everywhere. The Scope filter on both pages is gone. Transactions now shows one side at a time, with its totals counting exactly the rows listed, instead of your own spending and the household's together. Shared lists the household's rows, Personal lists yours, and a transfer appears in both. If you were filtering on a category from the other side, it clears when you switch. The Bills summary figures still cover every bill. Following a category link from the Overview opens the page on the side that category was counted in. Closing a month with transactions still to categorise now offers one link per side. Households with nothing to choose between see no control, as before.

### Fixed

- **A Nationwide statement imported in its second format no longer adds the payments you already have.** If you imported a month from the CSV and then from the PDF (or the other way round), a payment worded differently in the two files (another payment type, a note after the name, or a payment reference only the PDF prints) used to count as new and be added twice. A payment is now recognised as the one you already have when it is on the same account, on the same day, for the same amount. It is skipped, the row says which payment it matched, and you can still tick it to import. The cost: a genuinely new payment with the same account, day and amount as one you already hold, which the file does not contain, is skipped unless you tick it. Two such payments that are in both files stay two, a refund of the same amount is added, and the same payment next month is a new transaction. If a file lists a payment you hold twice, once exactly as stored and once worded differently, the one you do not hold is added instead of both being skipped, wherever they sit in the file. A payment on another account, a partner's included, never counts as the one you already have, and a payment you deleted is not brought back by a differently worded one.

### Internal

- **The roadmap records the Personal / Shared toggle in the top bar.** The board shows the move of the choice from the Transactions and Bills filters to the top bar as done.
- **The roadmap records the second part of multiple statement formats per bank.** The feedback note says what has landed (the Lloyds current account PDF and the Nationwide CSV-to-PDF match) and what is still to come; the board card stays open until the last format does.
- **The second-format check now uses the matching rules the import uses for the bank it checks.** It takes the bank's statement format, so a bank that matches a payment reference (Nationwide) is checked with that, and one that doesn't is not.
- **The second-format check now counts a changed amount in the balance it reports.** When a second export carried the same bank reference with a different amount, the import would rewrite the stored amount but the check still reported the old balance, so a file with the wrong sign and matching references could pass. The balance it reports is now the one the import ends with.
