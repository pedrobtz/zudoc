# CLAUDE.md

<!-- markdownlint-disable-next-line MD013 -->
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Shared conventions

<!-- r-skills: shared-rules -->

The portfolio's shared rules (`workflow`, `r-package`, `ci`, `native-code`,
`correctness`, `assurance`) come from the
[r-skills](https://github.com/pedrobtz/r-skills) plugin's `rules/`, loaded at
session start because of the marker above. Never copy them here. Where this
file and a shared rule disagree, this file wins for this package. Cloud
sessions do not load the plugin and run without them.

## What this is

zudoc converts office documents (docx, pptx, OpenDocument, EPUB, spreadsheets,
PDF and others) to GitHub-Flavored Markdown in C, for R users who want the
structure of a document and not only its text. It replaces `anydoc`, whose Rust
toolchain keeps it off CRAN, and keeps its R API. It needs nothing beyond the
zu family: containers come from zuarchive, XML from zuxml, detection from
zumime, cells from zuxlsx and, optionally, PDF text from zupdf. It does no OCR,
writes no office formats, and is neither a layout engine nor an HTML converter.

[`.agents/design.md`](.agents/design.md) is the specification and outranks
this file. It records the RFC it was adopted from. The order in which the
sibling packages have to reach CRAN is in
[the zudoc release plan](https://github.com/pedrobtz/packages/blob/main/rfcs/plans/zudoc.md).

## Current state

Scaffolded with `create-pkg.sh`; no functionality yet (2026-12-28).
[`.agents/roadmap.md`](.agents/roadmap.md) takes it to v0.1.0. The Get started page,
`vignettes/zudoc.Rmd`, shows the designed API and is not evaluated.

## Versions and dependents

`v0.1.0` issue: [#2](https://github.com/pedrobtz/zudoc/issues/2).
Sibling packages that depend on this
one: none.

## Commands

Only the shared commands so far.

## Architecture

To be written as stages land; see §4 of the design. The scaffold set up a C
layer in `src/`, registered through `useDynLib(zudoc, .registration = TRUE)`,
with no routines in it yet.

## Invariants that are easy to break

The design already fixes these:

- **Readers are plain C with no R API** (§4.2). `zufuzz` drives each one on its
  own; an R call inside a reader ends that.
- **One arena per conversion, freed in one call** (§4.1). A separate allocation
  leaks when a reader fails half way or the user interrupts.
- **Each logical table position appears exactly once**, as an origin cell or as
  a covered slot pointing at its origin (§4.1). The writer and the fuzzing
  oracle both rely on it.
- **Nothing outside the document is followed or fetched** (§6). Relationship
  targets resolve inside the package; external links are written as text.
- **No dependency on zuhtml** (D1, D5), and **`anydoc` is never declared** in
  `DESCRIPTION`: the oracle is the Rust crate, built only by a CI job (§8).

## Testing

Conformance suite, helpers and runtime: none yet. The planned oracles are in
§8 of the design.

## Continuous integration

- `R-CMD-check.yaml`, `coverage.yaml` and `cran-release.yaml` call the shared
  r-actions workflows.
- `pkgdown.yaml` is the package's own: it builds the site from main and
  deploys it to `gh-pages`; no pull request runs it.
