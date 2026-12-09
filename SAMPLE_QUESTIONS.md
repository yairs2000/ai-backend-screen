# Sample questions (answer key)

Use these to sanity-check your ingestion: for each question, retrieval over
your store should surface a chunk from the listed source and page. Pages are
1-indexed PDF pages. This file lives outside `docs/` on purpose so it is not
ingested.

Files:
- `defender` = `docs/defender-series-vinyl-windows-spec-sheet.pdf` (2 pages)
- `impervia` = `docs/impervia-spec-sheet-pros.pdf` (3 pages)

| # | Question | Expected source | Page | Answer |
|---|----------|-----------------|------|--------|
| 1 | How many insulating air chambers can a Defender Series frame have? | defender | 1 | Up to 18 |
| 2 | What is the maximum width of a Defender Series double-hung window? | defender | 2 | 53.125" (table row "Double-Hung") |
| 3 | What warning applies to window screens on the Defender Series? | defender | 1 | Footnote 4: a screen will not stop a child or pet from falling out of an open window or door (footnote text, not body copy) |
| 4 | How much more impact-resistant is Impervia fiberglass than Andersen Fibrex, and how was it tested? | impervia | 1 and 3 | 73x (page 1, repeated on 2); ASTM D256 Method C on 10 samples (footnote 2, page 3) |
| 5 | What temperature range is Impervia fiberglass tested to? | impervia | 1 | -40°F to 180°F |
| 6 | Which Impervia windows use the Easy-Slide Operator, and what is the alternative? | impervia | 1 and 2 | Casement and awning windows; the fold-away crank is the alternative (page 2 hardware section) |
| 7 | What is the FL approval number for the Impervia sliding patio door? | impervia | 2 | 39352 (same for one-, two- and three-panel; table row) |
| 8 | Compare the solid frame colors offered by Defender Series and Impervia. | defender + impervia | 2 (both) | Defender: White, Bronze. Impervia: White, Brown, Black. Needs chunks from both documents. |

## Negative case (should not be answered)

| Question | Expected behaviour |
|----------|--------------------|
| What does a Defender Series window cost per square foot? | Not in the documents. Retrieval may return loosely related chunks, but a good answer says the information isn't available rather than inventing a price. |

## Things these questions probe

- **Tables** (Q2, Q7): rows must stay intact. A chunk boundary through a row
  can separate the style name from its numbers.
- **Footnotes** (Q3, Q4): the answer sits in small text at the top or bottom
  of a page, away from the claim it supports.
- **Page metadata** (all): your chunks need a `page` value to verify the
  expected pages above.
- **Multi-document retrieval** (Q8): top-k must span both sources.
