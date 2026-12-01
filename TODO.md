# To do

Shared list for everyone working on the Mtheory revenue database. Tick items off (`[x]`) or delete them when done, and commit the change.

## Tracker / data
- [ ] **Add TOP Financials 7 Sep–Oct 2026 royalty lines to the 2026 Revenue Tracker** (rows 76–82, $1,684.32 commission). They are in the database and on the live site but not in the sheet. Paste them at rows 76–82, or confirm they shouldn't be there. All 7 have no deposit date yet. (Found 1 Dec 2026.)
- [ ] **Regenerate `data/reconciliation.csv`** once the TOP Financials lines are settled. It still has the counts from before the October lines (Corey Smith 17, TOP Financials 76).
- [ ] **Corey Smith Oct 2026 support files:** the database has the PDF names (UR / CSTI / BBM - Oct - Mgmt.pdf) for rows 19–28, but the sheet's Support column is blank. Fill in the sheet, or decide to leave it.
- [ ] **Jelly Roll Unsupported $1,000,000 (4/14) line:** verify with Colin.
- [ ] **Jelly Roll 2023 tab:** decide whether to follow the rewritten sheet (held out of refreshes until then).
- [ ] **Sam Ryder Q3 rec:** GBP to USD FX rate still needed.
- [ ] **Jo Dee shows 8/1 to 11/6** in the commissionable-shows sheet have no tracker lines (only Nashville 11/6 is in the future). Not added to Projected shows.
- [ ] **Managers (people):** 21 active artists/clients have no manager names; fill in on the Users page.

## App / maintenance
- [ ] **Upgrade Next.js:** the installed version has a known security vulnerability, and `npm install` reports other vulnerable packages. Do it as its own change, then test.
- [ ] **Delete the `test/blue-background` branch** (GitHub and local) from the 1 Dec 2026 setup test. Its Vercel preview can be left or removed.
- [ ] Optional: set `ANTHROPIC_API_KEY` in Vercel to turn on Add data > From a PDF.

## Done
- [x] 1 Dec 2026: fixed line endings on the 17 Oct 2026 lines in `data/revenue_lines.csv` (the loader stopped on them).
- [x] 1 Dec 2026: Corey Smith Oct 2026 lines moved to rows 19–28 with the 11/24/2026 deposit date (live site checked).
