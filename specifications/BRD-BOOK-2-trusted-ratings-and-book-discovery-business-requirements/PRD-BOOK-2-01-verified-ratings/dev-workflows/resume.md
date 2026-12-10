# Resume — BOOK-2-01 (dev)

- **Last completed:** `/docs-workflows:document BOOK-2-01` — command complete (2026-12-10T08:19:20Z)
- **Artifact:** `pr-draft.md`; in bookstore-docs, branch `ih/BOOK-2-01-make-quillmarks-star-ratings-trustworthy` @ `bb43343`, draft PR ihudak/bookstore-docs#5 (demo only — do not merge)
- **Next step:** `/docs-workflows:release-notes BOOK-2-01`
- **Suggested session name:** BOOK-2-01-verified-ratings-dev
- **Carry-forward decisions:**
  - Demo: ihudak/bookstore#13, #15 and #16 stay unmerged on purpose, since merging them would break running demo environments. The BOOK-2-01 docs were written against a local clone with all three merged, so ihudak/bookstore-docs#5 (`ih/BOOK-2-01-make-quillmarks-star-ratings-trustworthy`) is demo-only and stays unmerged as well. A release note written now would describe work that hasn't shipped.
  - Push `conformance/BOOK-2-01-02-storefront-ratings` in bookstore-specs and open its PR to main. Neither ref is left here, but its commit 3679bc3 is on origin/main.
  - `/security-workflows:scan BOOK-2-01-02` from the bookstore repository (waiting since 2026-10-16T13:03:39Z)
  - In ihudak/bookstore, merge #15 (`fix/BOOK-2-01-01-keep-comment-on-blank-change`) into `feat/BOOK-2-01-01-buyers-only-ratings-one-per-book`, then #13 (`feat/BOOK-2-01-01-buyers-only-ratings-one-per-book`) into master, then #16 (`feat/BOOK-2-01-02-storefront-ratings`) into master: ratings before web. This is held back by the demo decision above.
  - `/dev-workflows:conformance BOOK-2-01-01` to settle [DD#1]–[DD#6], then tick its 6 follow-ups and close [ER8] (waiting since 2026-10-16T13:03:39Z). /document's source check found DD#1–DD#4 met by the as-merged code.
  - `/dev-workflows:conformance BOOK-2-01` (PE), once every Epic has merged (waiting since 2026-10-16T13:03:39Z)
  - The [AD#4]–[AD#7] Rules were traced web-side only on BOOK-2-01-02. Their ratings half belongs to BOOK-2-01-01 and the PRD run.
  - The 4 follow-ups this run added to `follow-ups.md`: redraw the services diagram, the old ratings text on pages outside the change, the "Open X" wording, and `documentation_paths`.
