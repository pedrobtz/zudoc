# zudoc: roadmap

Status: draft 2026-12-28. Implements [design.md](design.md).
Target: v0.1.0, the first CRAN release.
Tracking: [v0.1.0 (#2)](https://github.com/pedrobtz/zudoc/issues/2), with one
sub-issue per stage.

## Stages

<!-- markdownlint-disable MD013 -->
| Stage | Title | CI | Issue | Pull request | Done |
| --- | --- | --- | --- | --- | --- |
| 0 | [Package identity](#stage-0--package-identity) | quick | [#3](https://github.com/pedrobtz/zudoc/issues/3) | | |
| 1 | [Model and Markdown writer](#stage-1--model-and-markdown-writer) | full | [#4](https://github.com/pedrobtz/zudoc/issues/4) | | |
| 2 | [Public API, csv and the oracle](#stage-2--public-api-csv-and-the-oracle) | quick | [#5](https://github.com/pedrobtz/zudoc/issues/5) | | |
| 3 | [OOXML package and docx text](#stage-3--ooxml-package-and-docx-text) | full | [#6](https://github.com/pedrobtz/zudoc/issues/6) | | |
| 4 | [docx tables, notes and drawings](#stage-4--docx-tables-notes-and-drawings) | quick | [#7](https://github.com/pedrobtz/zudoc/issues/7) | | |
| 5 | [pptx](#stage-5--pptx) | quick | [#8](https://github.com/pedrobtz/zudoc/issues/8) | | |
| 6 | [epub](#stage-6--epub) | quick | [#9](https://github.com/pedrobtz/zudoc/issues/9) | | |
| 7 | [OpenDocument](#stage-7--opendocument) | quick | [#10](https://github.com/pedrobtz/zudoc/issues/10) | | |
| 8 | [Math](#stage-8--math) | quick | [#11](https://github.com/pedrobtz/zudoc/issues/11) | | |
| 9 | [Spreadsheets](#stage-9--spreadsheets) | quick | [#12](https://github.com/pedrobtz/zudoc/issues/12) | | |
| 10 | [PDF](#stage-10--pdf) | full | [#13](https://github.com/pedrobtz/zudoc/issues/13) | | |
| 11 | [Assurance](#stage-11--assurance) | quick | [#14](https://github.com/pedrobtz/zudoc/issues/14) | | |
| 12 | [Full CI](#stage-12--full-ci) | full | [#15](https://github.com/pedrobtz/zudoc/issues/15) | | |
| 13 | [v0.1.0 readiness](#stage-13--v010-readiness) | full | [#16](https://github.com/pedrobtz/zudoc/issues/16) | | |
| 14 | [Review](#stage-14--review) | full | [#17](https://github.com/pedrobtz/zudoc/issues/17) | | |

## Dependencies

Work in sibling packages that a stage waits for or touches.

<!-- markdownlint-disable MD013 -->
| Dependency | What | Stage |
| --- | --- | --- |
| [zuxlsx#137](https://github.com/pedrobtz/zuxlsx/issues/137) | Bounded, workbook-level grid reader | Blocks 9 |
| [zupdf#108](https://github.com/pedrobtz/zupdf/issues/108) | Flag scanned pages | Blocks 10 |
| [zuxml#129](https://github.com/pedrobtz/zuxml/issues/129) | Entity in an attribute dropped silently | Touches 6; not blocking, since zudoc resolves HTML entities first |
| zuarchive and zuxlsx on CRAN | Needed by `Imports` and `LinkingTo` | Blocks 13 |
<!-- markdownlint-enable MD013 -->

## Stage 0 — Package identity

**Issue.** [#3](https://github.com/pedrobtz/zudoc/issues/3), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** The package has its real identity, its CI and its assurance file, so
every later stage is written against a shuffled, measured suite.

**Work.**

- `DESCRIPTION`: real Title, Description and `Authors@R` (`cre`, `aut`,
  `cph`); `testthat (>= 3.2.0)` and `withr` in `Suggests`. The zu dependencies
  arrive with the stages that use them.
- `R-CMD-check.yaml` with the Windows R-devel runner row; `native-checks.yaml`
  (without `sanitizers`, which needs real C), `gctorture.yaml`, and
  `assurance.yaml` with `ungated-jobs: fail`.
- `.agents/assurance.md` from the template: kinds `compiled` `untrusted-input`
  `spec` `emits`. No R object outlives a conversion, so `lifecycle` does not
  apply.
- `tools/ci-run-tests.R`: shuffled, prints its seed, coverage on.
- README without scaffold text. `CLAUDE.md` and the CI labels exist already.

**Tests.**

- The shuffle: an order-dependent pair of tests, in a throwaway commit, fails
  under at least one seed.

**Exit criteria.**

- The quick profile passes and finishes in under five minutes; the time is
  recorded here.
- `assurance.yml` is green, with every unmet check a tracked `gap`.
- `DESCRIPTION` has no scaffold placeholder.

**Design.** [§8](design.md#8-testing-and-validation).

## Stage 1 — Model and Markdown writer

**Issue.** [#4](https://github.com/pedrobtz/zudoc/issues/4), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — the first compiled code, and the arena and unwind path every
reader builds on: sanitizers, valgrind, rchk and a dispatched step-100
gctorture.

**Goal.** A document model built in C renders to GFM, tested before any reader
exists.

**Work.**

- `src/core/`, which compiles without R headers: the arena, the model and the
  writer. `ctest/` builds it into a test binary.
- An internal R entry that builds a model from nested lists, so R tests can
  write any model. Not exported.
- The limits that belong to the model: nodes, nesting depth, table cells,
  output bytes.
- The writer: contextual escaping, heading anchors, nested lists, tables over
  the grid, notes, code, images as alt text, checkboxes, and math passed
  through as TeX.
- `commonmark` in `Suggests`. The `sanitizers`, `alloc-failure`, `mutation`
  and `fuzz` callers, with `tools/fuzz/writer.c` generating models from bytes.

**Tests.**

- Writer output: the cases of the crate's `render/markdown/tests.rs`, in
  `test-writer.R`.
- Escaping: render, parse with `commonmark`, compare text and structure with
  the model; cases ported from zuhtml's round-trip tests, in
  `test-writer-roundtrip.R`.
- Table grid: every position is one origin or one covered slot, and
  overlapping spans are refused, checked in `ctest/` and by
  `tools/fuzz/writer.c`.
- Limits: `limit - 1`, `limit` and `limit + 1` for each of the four, in
  `test-limits.R`.
- Unwind: every allocation failed in turn leaks nothing (`alloc-failure`, and
  `ctest/` under ASan).

**Exit criteria.**

- Every **Tests.** line exists and was seen to fail.
- A full-profile run and a step-100 gctorture run are green on the last
  commit.

**Design.** [§4.1](design.md#41-the-document-model),
[§4.3](design.md#43-the-markdown-writer), [§6](design.md#6-hostile-input).

## Stage 2 — Public API, csv and the oracle

**Issue.** [#5](https://github.com/pedrobtz/zudoc/issues/5), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** `to_markdown()` works end to end on the simplest format, and every
later reader has the Rust crate to be compared with.

**Work.**

- `to_markdown()`, `to_markdown_raw()`, `doc_formats()`, `doc_limits()` and
  the `zudoc_error` classes. A format whose reader is not built yet is refused
  as `_unsupported`.
- `Imports: zumime`, for detection.
- The csv reader: quoting, delimiter detection, UTF-8 and UTF-16.
- Fixtures and snapshots from `firecrawl/anydoc` at `v0.2.4`, with
  `PROVENANCE` and the MIT notice; those too large for the tarball are fetched
  by a script.
- `tools/oracle/`: builds the crate's `convert` example at 0.2.4, converts
  every fixture with both and prints the differences against a file of
  recorded departures. Its workflow caches the binary by version and
  `Cargo.lock`: the build took 8m50s locally on 2026-12-28.
- `tools/fuzz/csv.c`.

**Tests.**

- csv output: the four upstream snapshots, in `test-csv.R`; the live crate, in
  the oracle job.
- Raw and path input give the same Markdown for every fixture, in
  `test-api.R`.
- Refusals: each class is raised by an input built for it, with its fields, in
  `test-errors.R`. Classes no reader can raise yet are added with their
  reader.
- Input-size limit in bytes: straddled for path and raw input, in
  `test-limits.R`.
- The oracle job itself: a deliberately altered output turns it red, seen once
  in a throwaway commit.

**Exit criteria.**

- The oracle job is green on csv, and under five minutes with a warm cache.
- The Get started page's csv chunks run (`eval` on) and their output is
  checked.

**Design.** [§5](design.md#5-public-r-api-proposed),
[§6](design.md#6-hostile-input), [§8](design.md#8-testing-and-validation).

## Stage 3 — OOXML package and docx text

**Issue.** [#6](https://github.com/pedrobtz/zudoc/issues/6), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — the first parser of untrusted archives and XML, and the first
link against `libzuarchive.a` and `zuxml`'s C table on every platform.

**Goal.** A Word document's headings, paragraphs, links and lists come out as
Markdown, and the package layer the other OOXML and ZIP formats need exists.

**Work.**

- `LinkingTo: zuarchive, zukomp, zuxml` and `Imports: zuxml`, with
  `configure`. `libzuarchive.a` needs `libzukomp.a`, which the design's
  dependency list omits: settle `Imports` against `LinkingTo` for both here
  and record it in the design.
- Readers take the zuarchive and zuxml entry points as arguments, so a fuzz
  build links them without R.
- The package layer: parts, content types and relationships, with targets
  resolved inside the package; archive and XML limits passed through; their
  failures mapped to `zudoc_error` classes.
- docx: styles, numbering, runs, links, bookmarks, breaks, strict and
  transitional namespaces, alternate content.
- `tools/fuzz/docx.c`.

**Tests.**

- docx text: upstream snapshots for `text`, `blockstyle`, `numbering`,
  `outline`, `strict`, `altpath`, `manyrefs`, in `test-docx.R`, and the oracle
  job. A part of a fixture that needs Stage 4 is a recorded, temporary
  departure.
- Hostile packages: upstream's zip bomb, deep XML and truncated files are
  refused with the named class, in `test-hostile.R`.
- Relationship targets: `../` past the root, absolute and external targets are
  never opened, in `test-package.R`.
- Archive and XML limits: each straddled through `doc_limits()`, in
  `test-limits.R`.
- Mid-input failure: a document broken after good content raises an error and
  returns nothing, in `test-hostile.R`.

**Exit criteria.**

- Installs and links on the Linux, macOS and Windows legs.
- A full-profile run and a step-100 gctorture run are green on the last
  commit.

**Design.** [§3](design.md#3-position-in-the-zu-family),
[§4.2](design.md#42-readers), [§6](design.md#6-hostile-input).

## Stage 4 — docx tables, notes and drawings

**Issue.** [#7](https://github.com/pedrobtz/zudoc/issues/7), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** docx reaches parity with the oracle, math aside.

**Work.**

- Tables with spans, header rows and nested content; footnotes and endnotes;
  fields; checkboxes; images as alt text with their bytes kept as assets;
  embedded objects; text boxes.

**Tests.**

- Upstream snapshots for `tables`, `rich`, `ole` and the malformed docx set,
  in `test-docx.R`, and the oracle job.
- Every note reference in the output has exactly one definition, over all docx
  fixtures, in `test-notes.R` and `tools/fuzz/docx.c`.
- LibreOffice-written docx from one source document, compared with the crate
  in the oracle job.
- Asset bytes equal the archive member's, read with `zuarchive`, in
  `test-assets.R`.

**Exit criteria.**

- The oracle job shows no unrecorded docx difference except math.

**Design.** [§2](design.md#2-scope), [§4.1](design.md#41-the-document-model),
[§4.2](design.md#42-readers).

## Stage 5 — pptx

**Issue.** [#8](https://github.com/pedrobtz/zudoc/issues/8), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** Slides convert in presentation order, with titles as headings.

**Work.**

- Slide order, layout and master inheritance, placeholders, lists, tables,
  notes, links, images; `tools/fuzz/pptx.c`.

**Tests.**

- Upstream snapshots for the pptx set except `math`, in `test-pptx.R`, and the
  oracle job.
- Slide order follows the presentation's list and not the file names (upstream
  `order`), in `test-pptx.R`.
- The huge-span table is refused at the cell limit, in `test-hostile.R`.

**Exit criteria.**

- The oracle job shows no unrecorded pptx difference except math.

**Design.** [§2](design.md#2-scope), [§4.2](design.md#42-readers).

## Stage 6 — epub

**Issue.** [#9](https://github.com/pedrobtz/zudoc/issues/9), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** An EPUB converts in spine order, and one that is not well-formed is
refused.

**Work.**

- Container, OPF spine, XHTML to model, internal links and anchors, footnotes;
  `tools/fuzz/epub.c`.
- HTML named entities resolved before parsing: zuxml rejects `&nbsp;` in text
  and drops an entity in an attribute without an error (zuxml#129).

**Tests.**

- Upstream snapshots for the epub set except `math`, in `test-epub.R`, and the
  oracle job.
- Entities: all 2,125 names, in text and in attributes, compared with the
  WHATWG `entities.json`, in `test-entities.R`; unknown names are an error in
  both places.
- Malformed chapters (`R&D`, `one<br>two`, `1 < 2`): refused with part, line
  and column, never lost text, in `test-epub.R`. The crate loses text here, a
  recorded departure.

**Exit criteria.**

- The oracle job shows no unrecorded epub difference except math.

**Design.** [§1.1](design.md#11-what-zudoc-is-not), [§2](design.md#2-scope),
[§10](design.md#10-decisions).

## Stage 7 — OpenDocument

**Issue.** [#10](https://github.com/pedrobtz/zudoc/issues/10), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** odt, ods and odp convert through one shared reader.

**Work.**

- Styles, lists, tables with repeated and covered cells, notes, frames,
  slides, sheet values and durations; `tools/fuzz/odf.c`.

**Tests.**

- Upstream snapshots for odt, ods and odp except `math`, in `test-odf.R`, and
  the oracle job.
- Repeat counts: huge and empty repeats are bounded by the cell limit,
  straddled, in `test-limits.R`.
- An encrypted odt raises `_encrypted`, in `test-errors.R`.
- One source document saved by LibreOffice as docx and as odt gives the same
  text and structure, in the oracle job.

**Exit criteria.**

- The oracle job shows no unrecorded OpenDocument difference except math.

**Design.** [§2](design.md#2-scope), [§4.2](design.md#42-readers).

## Stage 8 — Math

**Issue.** [#11](https://github.com/pedrobtz/zudoc/issues/11), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** OMML and MathML come out as TeX in every format built so far.

**Work.**

- OMML and MathML to a shared math tree, and the TeX writer over it;
  `tools/fuzz/math.c`.

**Tests.**

- The cases of the crate's `shared/math/tests.rs`, in `test-math.R`.
- Upstream `math` snapshots for docx, pptx, epub and odt, in each format's
  test file, and the oracle job.
- The same formula as OMML and as MathML gives the same TeX, in `test-math.R`.

**Exit criteria.**

- No math departure is left in the oracle job's list.

**Design.** [§2](design.md#2-scope), [§4.1](design.md#41-the-document-model).

## Stage 9 — Spreadsheets

**Issue.** [#12](https://github.com/pedrobtz/zudoc/issues/12), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** xlsx and xlsm workbooks convert to one table per visible sheet, with
values as displayed.

**Work.**

- `Imports: zuxlsx`, at the version with the bounded workbook-level reader
  (zuxlsx#137).
- The model built in C from zuxlsx's result: sheet headings, merges as spans,
  hidden sheets, rows and columns left out, number formats applied.
- xlsb and xls refused as `_unsupported` until zuxlsx#130 and #131.

**Tests.**

- Upstream xlsx snapshots, in `test-excel.R`, and the oracle job.
- Number formats: displayed text compared with the crate over a workbook of
  formats and values, in the oracle job, and with what LibreOffice writes for
  the same workbook as csv.
- Hidden sheets, rows and columns, and merges: a workbook built for each, in
  `test-excel.R`.
- Limits: shared strings and padded cells each stopped at their limit,
  straddled, in `test-limits.R`.

**Exit criteria.**

- The oracle job shows no unrecorded xlsx difference.

**Design.** [§3](design.md#3-position-in-the-zu-family),
[§6](design.md#6-hostile-input), [§10](design.md#10-decisions).

## Stage 10 — PDF

**Issue.** [#13](https://github.com/pedrobtz/zudoc/issues/13), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — `zupdf` is a new optional dependency, so `nosuggests` must
run.

**Goal.** A PDF with text converts to paragraphs in reading order, and one
with scanned pages is refused by page number.

**Work.**

- `Suggests: zupdf`, at the version with zupdf#108. Without it, a PDF is
  refused as `_unsupported`, naming the package.
- Text split into column-aware paragraphs; `_needsOcr` with `pages` and
  `page_count`; `_encrypted`.

**Tests.**

- Text: LibreOffice saves the docx and odt fixtures as PDF; word recall and
  order against the source text meet a floor set in this stage, in the oracle
  job.
- Refusal: exact `pages` for built files (scan, scan with a stamp, OCR layer,
  figure only, blank page, scan deep in a long file), in `test-pdf.R`.
- Without zupdf: the class and message, in `test-pdf.R`, and the `nosuggests`
  leg.

**Exit criteria.**

- No page of any fixture is lost without an error.
- A full-profile run is green on the last commit.

**Design.** [§1.1](design.md#11-what-zudoc-is-not), [§2](design.md#2-scope),
[§10](design.md#10-decisions).

## Stage 11 — Assurance

**Issue.** [#14](https://github.com/pedrobtz/zudoc/issues/14), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `quick`.

**Goal.** The package meets the shared assurance rules for its kinds. No new
features.

**Work.**

- Every row of `.agents/assurance.md` filled; `fuzz` with a `reach-floor` for
  every harness.
- Mutation survivors, fuzz-reach and native-coverage gaps read; those that are
  missing oracles filed as issues.

**Tests.**

- None new, except the tests that close a gap found here: each is named in
  `.agents/assurance.md`.

**Exit criteria.**

- `assurance.yml` is green, and every remaining `gap` is closed or listed
  under After 0.1.0 with a reason.

**Design.** [§6](design.md#6-hostile-input),
[§8](design.md#8-testing-and-validation).

## Stage 12 — Full CI

**Issue.** [#15](https://github.com/pedrobtz/zudoc/issues/15), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — the closing stages always are.

**Goal.** The whole package passes the full profile. No new features.

**Work.**

- Fix everything the full profile and a step-100 gctorture run find, and any
  open `gctorture` or `fuzz` issue.

**Tests.**

- A regression test for each defect found, seen to fail before its fix.

**Exit criteria.**

- A full-profile run is green on the pull request, and a dispatched one on the
  merge commit.
- A step-100 gctorture run is green on the last commit.

**Design.** [§8](design.md#8-testing-and-validation).

## Stage 13 — v0.1.0 readiness

**Issue.** [#16](https://github.com/pedrobtz/zudoc/issues/16), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — the closing stages always are.

**Goal.** The package is a release candidate that depends only on CRAN
packages.

**Work.**

- `Version: 0.1.0`, `NEWS.md`, and `cran-comments.md` listing the r-actions
  legs.
- No `Remotes:`. zuarchive and zuxlsx are on CRAN at the versions needed;
  zupdf is too, or PDF is refused in 0.1.0.
- README and Get started evaluated, with real output. URLs and spelling clean.

**Tests.**

- Checked against the dependencies' CRAN versions, not GitHub `main`.
- `urlchecker::url_check()` and `spelling::spell_check_package()` report
  nothing.

**Exit criteria.**

- A full-profile run is green on the merge commit.

**Design.** [§3](design.md#3-position-in-the-zu-family),
[§5](design.md#5-public-r-api-proposed).

## Stage 14 — Review

**Issue.** [#17](https://github.com/pedrobtz/zudoc/issues/17), sub-issue of
[v0.1.0](https://github.com/pedrobtz/zudoc/issues/2).

**CI.** `full` — the closing stages always are.

**Goal.** The release candidate is reviewed twice. No new features.

**Work.**

- `pkg-critical-review`; its blocking and required findings fixed together in
  one pull request.
- Then `pkg-cran-review`, with every FAIL and WARN resolved.

**Tests.**

- A regression test for each behaviour finding, seen to fail before its fix.

**Exit criteria.**

- Every blocking and required review issue is closed.
- The `pkg-cran-review` table is clean, and `NEWS.md` has any user-visible
  fix.
- A full-profile run is green on the default branch, whose head becomes the
  release commit.

**Design.** [§8](design.md#8-testing-and-validation).

## After 0.1.0

- [§7](design.md#7-encodings), [§10](design.md#10-decisions) D6: rtf, doc and
  ppt. They are the costliest readers (about 5,200 lines of the crate) and rtf
  is the only one that needs code-page tables.
- [§2](design.md#2-scope): xlsb and xls, which wait for zuxlsx#130 and #131.
- [§3](design.md#3-position-in-the-zu-family): PDF headings, lists and tables,
  which wait for zupdf#109.
- [§5](design.md#5-public-r-api-proposed): `doc_read()`, the model as R data.

## Blocking open questions

None. The four that blocked a stage were settled on 2026-12-28 (design D6 to
D9).
