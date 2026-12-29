# RFC 0077: `zudoc`, documents to Markdown without Rust

Adopted from [RFC 0077](https://github.com/pedrobtz/packages/blob/e3622ba124ac4b7bf640a6f1e1c484f22847d45d/rfcs/not-started/0077-zudoc-documents-to-markdown.md)
on 2026-12-28. This file is the single source of truth for the design; the
RFC is now a pointer here.

- **Status:** Proposed. Each decision in §10 stays the maintainer's until
  the package repository records it, except D4, which the maintainer
  settled on 2026-11-18: `zudoc` replaces `anydoc`.
- **Date:** 2026-11-18.
- **Packages:** `zudoc` (not yet created; `zudoc` and `zudocs` are not
  in `tools::CRAN_package_db()` and there is no `pedrobtz/zudoc`
  repository, both checked on 2026-11-18). `Imports: zuarchive, zuxml,
  zumime, zuxlsx`. `LinkingTo: zuarchive, zuxml`. `Suggests: testthat
  (>= 3.2.0), withr, zupdf, commonmark`. `anydoc` is not declared: CI
  builds the Rust crate itself for the oracle (§8). No
  vendored code: the readers are the package's own C. MIT. The release
  order these imply is in [`zudoc.md`](https://github.com/pedrobtz/packages/blob/main/rfcs/plans/zudoc.md).
- **Source:** the `anydoc` crate 0.2.4 (the version `pedrobtz/anydoc`'s
  `Cargo.lock` pins), downloaded from crates.io on 2026-11-18 and read:
  `src/model/`, `src/render/markdown/`, `src/formats/`, `src/shared/`,
  `Cargo.toml`. The `pedrobtz/anydoc` R package at `51ac9f6`.
  `zuxml/inst/include/zuxml.h`. RFC 0076 (`zuarchive`). Tracking issue
  pedrobtz/packages#227. Nothing has been built.

## 1. What zudoc is

`zudoc` converts office documents to GitHub-Flavored Markdown in C, on
top of the family's container and XML layers, so that

```r
zudoc::to_markdown("quarterly-report.docx")
```

does what `anydoc::to_markdown()` does today with no Rust toolchain.
That toolchain is what keeps `anydoc` off CRAN: it needs rustc >= 1.88,
newer than the 1.75 Ubuntu 24.04 LTS ships (`anydoc`'s README), and the
2026-09-23 package review left CRAN's own rustc versions to be
confirmed before any submission.

`zudoc` replaces `anydoc`, which is never submitted to CRAN (D4). The
R API is kept so that the switch is a change of package name (D3).

> **Every office format into one document model, and one Markdown
> writer out of it, with nothing to install but R packages.**

### 1.1 What zudoc is not

- Not OCR. A scanned page is refused with the page numbers, as `anydoc`
  does, never silently dropped.
- Not a writer of office formats. `officer` does that.
- Not a layout engine. Output is reading order and structure, not
  positions, fonts or page geometry.
- Not an HTML converter. `zuhtml::html_markdown()` does that; zudoc
  reads XHTML only inside EPUB.

### 1.2 Where it sits among CRAN packages

| Package | Formats | Output | Needs |
| --- | --- | --- | --- |
| `readtext` | many | plain text | pdftools (Poppler), antiword |
| `officer` | docx, pptx, xlsx | content tables | xml2 (libxml2) |
| `docxtractr` | docx; doc, pptx via LibreOffice | tables | LibreOffice |
| `striprtf` | rtf | plain text | Rcpp |
| `epubr` | epub | text tables | xml2, xslt |
| `doclingr` | pdf, docx, pptx, html | structured data | Python, docling |
| `anydoc` | 12 parsers | GFM | rustc >= 1.88 |
| `zudoc` | anydoc's 12 | GFM | nothing beyond the zu family |

Only `doclingr` and `anydoc` keep structure (headings, lists, tables),
and both need a toolchain outside R. The plain-text readers are the
right answer when structure does not matter.

### 1.3 The admission test

The parity target is concrete: `anydoc` 0.2.4 is 24,470 lines of Rust,
already wrapped and tested in `pedrobtz/anydoc`, and its output can be
the oracle (§8). Most of what it needs underneath now exists in the
family or is filed: ZIP and CFB (RFC 0076), XML (`zuxml`, with a C
tree and streaming API), detection (`zumime`), spreadsheets (`zuxlsx`),
PDF text (`zupdf`).

## 2. Scope

The 0.1.0 formats are those `anydoc_formats()` lists: `docx`, `doc`,
`pptx`, `ppt`, `odt`, `ods`, `odp`, `rtf`, `epub`, `excel` (xlsx, xlsm,
xlsb, xls), `csv`, `pdf`. The roadmap orders them; 0.1.0 can ship a subset if the
legacy binaries lag (D6).

Per format, the content `anydoc` keeps: headings and their anchors,
paragraphs with emphasis, strong, strike, code, links and line breaks;
nested lists with their marker kinds; tables on a span-aware grid;
block quotes and code blocks; footnotes and endnotes; checkboxes;
images as alt text (bytes kept as assets); and math as TeX from OMML
and MathML.

## 3. Position in the `zu*` family

```text
zumime ─ detect ─┐
zuarchive ─ ZIP, CFB ─┤
zuxml ─ XML (C API) ──┼─► zudoc readers ─► document model ─► GFM writer
zuxlsx ─ cells ───────┤
zupdf ─ text, runs ───┘
```

- `zuxlsx` stays the spreadsheet reader; zudoc renders its cells. The
  xlsb and xls readers are filed there (zuxlsx#130, #131), not here.
- `zupdf` supplies text and, once zupdf#108 and #109 land, image-only
  page detection and positioned runs.
- `zuhtml` is not a dependency (D1).

## 4. Architecture

### 4.1 The document model

A C mirror of `anydoc`'s `src/model/`, which is 901 lines and already
the right shape:

- `Document`: blocks in reading order, notes (footnote or endnote, by
  id), assets (embedded bytes, by id).
- `Block`: heading (level, anchor, inlines), paragraph, list, table,
  block quote, code block (language, text), rule, math (TeX).
- `Inline`: text with style, link, image (external URL, asset or
  unavailable), anchor, note reference, line break, math, checkbox.
- `Table`: a grid of slots where each logical position appears exactly
  once, as an origin cell holding content and spans or as a covered
  slot pointing back at its origin; a header-row count; data or layout.

One arena per conversion, freed in one call, so a reader that fails
half way leaks nothing and an R interrupt between parts unwinds cleanly.

### 4.2 Readers

Plain C, no R API, so `zufuzz` can drive each one. Large parts
(`word/document.xml`, slide XML, `content.xml`) go through `zuxml`'s
streaming handlers; small ones (styles, numbering, relationships) go
through its tree API. Each reader resolves style cascades, numbering and
references before it builds model nodes, as `anydoc`'s frontends do.

### 4.3 The Markdown writer

One GFM writer over the model, the counterpart of `anydoc`'s
`src/render/markdown/` (2,296 lines with tests): escaping by context,
heading anchors, tables over the grid with covered slots written as
blank cells (GFM has no span syntax), notes as `[^id]` definitions.

Where `zuhtml::html_markdown()` already settled a question, zudoc
follows it, so the family's two Markdown writers agree. These rules come
from pedrobtz/zuhtml#117 (open on 2026-11-18), which fixed #101 to #107:

- emphasis nested inside emphasis of the same kind is not written again;
- no two delimiter runs may touch;
- `:` and `|` are escaped at the start of every line, so no line can
  read as a table delimiter row;
- adjacent code spans are joined into one;
- empty list items take no number;
- a reversed list counts down from the number of items written.

## 5. Public R API (proposed)

The same three functions `anydoc` exports, so switching is a namespace
change:

- `to_markdown(path, format = NULL, limits = doc_limits())`
- `to_markdown_raw(x, format = NULL, limits = doc_limits())`
- `doc_formats()`: the parsers, named as `anydoc_formats()` names them.

Later, not in 0.1.0: `doc_read()` returning the model as nested lists
or a block table, for callers that want structure rather than text.

Conditions: `zudoc_error` with the subclasses `anydoc` uses,
`_unsupported`, `_malformed`, `_encrypted`, `_needsOcr` (with `pages`
and `page_count`), `_resourceLimit`, `_missingPart`, `_io`.
`zuarchive_error`, `zuxml` and `zuxlsx` failures are mapped onto these.

## 6. Hostile input

Every reader treats its input as hostile. `doc_limits()` sets the
maximum input size, model nodes, nesting depth, table cells and total
output bytes, and passes the archive and XML limits through to
`zuarchive` and `zuxml`. Relationship targets are resolved inside the
package and never followed outside it; external links are written as
text, never fetched.

## 7. Encodings

RTF, doc and ppt carry legacy code pages (Windows-125x, Shift_JIS, GBK
and others). `zuutf` covers the Unicode forms only. They wait
until after 0.1.0 (D6), and so does this choice. The recommendation on
record (2026-12-28) is C tables of zudoc's own, generated from the WHATWG
index files, used by RTF only:

- Word 97 and later `.doc` stores 8-bit text as a fixed, 1252-like map,
  and `.ppt` as the low bytes of UTF-16. Only RTF names code pages.
- `Riconv` is in libR, so readers could not be fuzzed without R (§4.2),
  and its output varies by platform.
- The tables for all 14 pages compile to about 163 KB.

## 8. Testing and validation

- **Differential oracle:** the Rust crate itself, `anydoc` 0.2.4 from
  crates.io, not the R package (decided 2026-12-28: `pedrobtz/anydoc` is
  private and archived, so CI cannot install it). A CI job with
  rustc >= 1.88 builds the crate's own `convert` example, pinned by
  version and `Cargo.lock`, converts every fixture with it and with
  zudoc, and compares the Markdown. A difference is a zudoc bug, an
  anydoc bug filed upstream, or a recorded, deliberate departure. Moving
  the pin is a deliberate change of its own.
- **Corpora:** the test files of `firecrawl/anydoc` at tag `v0.2.4`
  (MIT; 1.7 MB, covering every format, with abuse and malformed cases),
  which the crate tarball does not ship, and the expected Markdown its
  `tests/snapshots/` holds for them. The snapshots let the R suite
  compare with the crate's output where there is no Rust. Then files
  written by LibreOffice in CI, which can save each format from one
  source document.
- **Per-reader fuzzing** with `zufuzz`, with the model invariants as the
  oracle: the grid invariant, every note reference resolving, output
  under the limits.
- **Snapshot tests** of the writer, from `anydoc`'s
  `render/markdown/tests.rs` cases rewritten as R tests.
- **Round-trip oracle** for the writer: render, parse back with
  `commonmark` (cmark-gfm), and compare with the model's text and
  structure. pedrobtz/zuhtml#117 adds exactly this for `html_markdown()`
  in `tests/testthat/helper-markdown.R` and
  `test-markdown-roundtrip.R`. Port those cases first; they are the
  escaping checklist §4.3's rules came from. `commonmark` joins
  `Suggests`.

## 9. Roadmap

The stages, their order and their exit criteria are in
[roadmap.md](roadmap.md).

## 10. Decisions

- **D1.** zudoc has its own document model and writer, not HTML through
  `zuhtml`. pedrobtz/packages#227 first suggested building HTML and
  reusing `html_markdown()`. Reading the crate changed that: the model is
  small, it carries notes and covered table slots that HTML would have
  to encode and decode again, and `zuhtml` has no C API. zuhtml#114
  stands on its own: blank covered cells match what `anydoc` writes.
- **D2.** Readers in C over `zuxml`'s C API, not R over `zuxml` trees:
  hostile input, interrupts and speed, and the C can be fuzzed.
- **D3.** The R API mirrors `anydoc`'s names, arguments and condition
  classes.
- **D4.** `zudoc` replaces `anydoc`. Settled by the maintainer on
  2026-11-18. From now on:
  - `anydoc` takes no new features and is never submitted to CRAN. It
    takes a fix only when the oracle needs one.
  - Once the `zudoc` repository exists, `anydoc`'s README says that
    zudoc is its replacement.
  - `anydoc`'s repository is archived when `zudoc` 0.1.0 is on CRAN.
    Its board card moves to `Shelved` then.
  - The differential oracle is the upstream Rust crate, not this R
    package (§8, decided 2026-12-28).
  - If D6 is taken, an `anydoc` user loses doc, ppt and rtf on
    switching until a later zudoc release. That is accepted: `anydoc`
    was never on CRAN, so no CRAN user is affected.
- **D5.** No zuhtml dependency, and no OCR.
- **D6.** 0.1.0 ships without doc, ppt and rtf (decided 2026-12-28);
  `doc_formats()` says so and they are refused as `_unsupported`.
- **D7.** Cells come from `zuxlsx` through R, in one new bounded function
  that returns a whole workbook as plain vectors (pedrobtz/zuxlsx#137);
  zudoc builds the model from them in C (decided 2026-12-28). What is
  missing is data (merges, hidden sheets, number formats) and limits,
  which a C API over today's reader would lack too. zudoc applies the
  number formats.
- **D8.** An EPUB content document that is not well-formed is refused as
  `_malformed`, naming part, line and column, after HTML named entities
  are resolved (decided 2026-12-28). EPUB requires well-formed XML, and
  recovering as `anydoc` does loses text silently: `R&D` loses its
  chapter. A document with an internal DTD subset, which `zuxml` refuses,
  is `_unsupported`.
- **D9.** PDF output is plain paragraphs in reading order, with scanned
  pages refused by number; it does not aim to match `pdf-inspector`
  (decided 2026-12-28), which samples 8 pages and so can lose a scanned
  page without an error. It needs pedrobtz/zupdf#108. If that is not on
  CRAN by submission, 0.1.0 refuses PDF as `_unsupported`.

## 11. Open questions

- Where legacy code-page tables live, for rtf after 0.1.0. §7 has the
  recommendation.

## 12. Sources and verification

Checked on 2026-11-18: `tools::CRAN_package_db()` for the packages in
§1.2 and for `zudoc`; `gh repo view pedrobtz/zudoc` (not found); the
crate's line counts are `wc -l` over each `src/` directory of
`anydoc-0.2.4.crate`.
