docs: BOOK-2-01 document verified ratings

> **Demo only — do not merge.** These pages describe ratings behaviour from ihudak/bookstore#13, ihudak/bookstore#15 and ihudak/bookstore#16. None of those three is merged, because merging them would break the demo environments that run the bookstore. The pages were written against a local clone with the three PRs merged into it. This PR shows what `/document BOOK-2-01` produces once they land; leave it unmerged.

## What this documents

BOOK-2-01, Verified ratings:

- Only a client who has bought a book (a paid order) can rate it, and each client has one rating per book.
- After the order is cancelled, the rating stays but can't be changed until the order is paid again.
- Rating summaries: the average and the number of ratings, shown on the **Books** list and on the book's page.
- The reasons the ratings service gives when it refuses a rating, and which errors carry them in `message`.
- The upgrade step for ratings that already exist: a danger callout on the data model page.
- Known issues: two that this release fixes are removed, and one is added (the load generator cannot remove ratings).

## Files

- `docs/guides/ratings.md`, `docs/guides/books.md`, `docs/guides/orders.md`, `docs/guides/load-generator.md`
- `docs/reference/api/ratings.md`, `docs/reference/api/ingest.md`, `docs/reference/errors.md`, `docs/reference/data-model.md`, `docs/reference/configuration.md`
- `docs/discover/how-it-works.md`, `docs/discover/glossary.md`
- `docs/troubleshooting/known-issues.md`
- `styles/config/vocabularies/Project/accept.txt` (adds "Quillmark")

No new pages; the nav is unchanged.

## Checks

- Both strict builds pass: public (`mkdocs.yml`) and internal (`mkdocs.internal.yml`). CI's other gates pass when run locally: no internal marker in the public site, the image budget, and `vale docs/` (exit 0).
- Render check: the public dev server returned HTTP 200 for the 11 pages written first. `guides/orders.md` was added later and covered by the builds and Vale only. The internal site wasn't served, because no page here is internal-only.
- Review: the Opus doc review returned BLOCK, the findings were fixed, and the re-review returned PASS WITH RECOMMENDATIONS. All 13 of its open findings were then applied. That verdict predates those edits and the later `guides/orders.md` edit, so the current text has not been re-reviewed.
- Source check: 65 of 66 claims were confirmed in the code. The remaining one differs from the PRD and is documented as the code behaves.

## Deferred

- Vale: 647 warnings and suggestions remain on the changed pages, and no errors.
- `docs/assets/bookstore-services.png` (How it works › Who calls whom) shows arrows that are out of date. It is kept for now, with corrected alt text and a note under it, and needs redrawing.
- Pages outside this change still describe the old ratings behaviour: `administration/index.md`, `troubleshooting/index.md`, `internal/architecture/index.md` and `internal/architecture/services.md`.
- "Open **X** in the menu" wording is left on the carts, orders, clients and storage guides and in `troubleshooting/index.md`.
- `troubleshooting/known-issues.md` still names v1.9.0.
- The `description` of `discover/how-it-works.md` (101 characters) and `discover/glossary.md` (46) is outside the 120–160 band.

PRD: [PRD-BOOK-2-01 Verified ratings](https://github.com/ihudak/bookstore-specs/blob/main/specifications/BRD-BOOK-2-trusted-ratings-and-book-discovery-business-requirements/PRD-BOOK-2-01-verified-ratings/prd.md)

🤖 Generated with [Claude Code](https://claude.com/claude-code)
<!-- implementation records read: 2026-12-09T10:16:39Z -->
