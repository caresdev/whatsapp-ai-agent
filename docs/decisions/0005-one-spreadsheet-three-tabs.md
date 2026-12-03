# One spreadsheet with three tabs, not three spreadsheets

**Date:** 2026-09 · **Status:** Accepted

**Decision:** All structured data lives in a single Google Spreadsheet with
three tabs, `cardapio` (menu), `configuracoes` (settings) and `pedidos`
(orders), addressed by one `GOOGLE_SHEETS_ID`.

**Why:**

- **One thing to grant.** The service account needs an Editor share on every
  document it touches. Three documents means three shares, and a missed one
  surfaces as a permissions error at runtime rather than a failure at setup.
- **One thing to restore.** Google's revision history is per file. With a
  single document, the menu, settings and orders roll back to a consistent
  point together.
- **One thing for the owner to keep track of.** She works in one bookmark with
  tabs along the bottom, not three files in Drive.
- **One environment variable.** The alternative needed `MENU_SHEET_ID`,
  `SETTINGS_SHEET_ID` and `ORDERS_SHEET_ID`, none of which had made it into
  `.env.example`. The drift showed up before the data model was even built.

**Tradeoff accepted:** access is all or nothing. Anyone who can edit the menu
can also read `pedidos`, which holds customer names, phone numbers and
delivery addresses. Today the only editor is the owner, so this costs nothing.

**Re-evaluate when:** someone other than the owner needs to maintain the menu,
or the menu needs to be shared read-only. Splitting `pedidos` into its own
document is then a small migration, not a redesign.

**Related:** tab names and column headers are Portuguese. The spreadsheet is
the one artifact the non-technical owner edits directly, for the same reason
as the [Portuguese-only system prompt](0002-portuguese-only-system-prompt.md).
