# Get started with zudoc

Office documents carry headings, lists and tables that plain-text
readers throw away. zudoc keeps them, by converting the document to
GitHub-Flavored Markdown, with nothing to install but R packages. This
page converts one small file, then shows how formats, failures and
limits work.

``` r

library(zudoc)

units <- "Region,Units\nNorth,120\nSouth,95\n"
path <- tempfile(fileext = ".csv")
writeLines(units, path, sep = "")
```

## Convert a document

`to_markdown()` takes a path and returns Markdown. The call is the same
for a Word report, a slide deck or, as here, a CSV file, because every
format is read into one document model and written by one Markdown
writer.

``` r

md <- to_markdown(path)
cat(md)
```

## Let zudoc detect the format, or name it

With `format = NULL`, the default, zudoc works out the format itself.
`doc_formats()` lists the names you can give instead.
`to_markdown_raw()` converts bytes already in memory, such as a
download; CSV has no signature to detect, so name it.

``` r

doc_formats()

to_markdown_raw(charToRaw(units), format = "csv")
```

## Handle a document that is refused

zudoc raises an error rather than dropping content silently. Every error
has the class `zudoc_error`, with a subclass for the cause: encrypted,
malformed, unsupported, or a scanned PDF that needs OCR. Here the CSV
bytes are passed off as a Word document.

``` r

tryCatch(
  to_markdown_raw(charToRaw(units), format = "docx"),
  zudoc_error = function(e) conditionMessage(e)
)
```

## Bound what an untrusted file can cost

Every file is treated as hostile. `doc_limits()` caps the input size,
the nesting depth, the number of table cells and the size of the output,
and both converters apply it by default.

``` r

limits <- doc_limits()
to_markdown(path, limits = limits)
```

## Where next

The [reference index](https://pedrobtz.github.io/zudoc/reference/) lists
every function.
