# fb2c — FB2 to EPUB and MOBI converter

Converts FictionBook 2 (`.fb2`, zipped `.fbz`) to EPUB 2 and Kindle MOBI in pure Go,
without Calibre or KindleGen. Output is deterministic: the same input gives a
byte-identical file. Used by [bopds](https://github.com/htol/bopds) for on-the-fly
downloads.

## Quick Start

```sh
go install github.com/htol/fb2c/cmd/fb2c@latest

fb2c convert book.fb2 book.epub
fb2c convert book.fb2 book.mobi
fb2c metadata book.fb2           # title, authors, language, ...
fb2c dump book.mobi              # PalmDB/MOBI/EXTH/INDX headers and records
fb2c dump --diff a.mobi b.mobi   # compare two MOBI files record by record
```

The output format follows the file extension. The CLI writes MOBI 6.

## As a library

```go
c := fb2c.NewConverter()
opts := fb2c.DefaultConvertOptions()
opts.MobiType = fb2c.MobiTypeBoth // "old" = MOBI 6, "new" = KF8, "both" = joint MOBI 6 + KF8
c.SetOptions(opts)
if err := c.Convert("book.fb2", "book.mobi"); err != nil {
	return err
}
```

## Features

- FB2 parsing with encoding detection, embedded images and covers, footnotes
  with back-links, and a hierarchical table of contents.
- EPUB 2 writer.
- MOBI 6, KF8 and joint MOBI 6 + KF8 writers with EXTH metadata and a native
  Kindle TOC index (INDX/TAGX/CNCX).
- A MOBI reader that backs `fb2c dump` and the round-trip tests.

## Architecture

`fb2` parses the book and renders HTML, `internal/mapper` maps it onto an
intermediate Open eBook model (`opf`), and the `epub`, `mobi` and `mobi/kf8`
writers package that model. Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md),
design decisions: [docs/DECISIONS.md](docs/DECISIONS.md), MOBI format notes:
[docs/MOBI6_SPECIFICATION.md](docs/MOBI6_SPECIFICATION.md).

## Testing

```sh
GOTOOLCHAIN=go1.26.6 go test ./...
```

Golden tests compare output byte for byte with committed files, and the Go
version changes the compressed bytes inside EPUB archives, so they pass only on
the pinned toolchain (`go.mod`). MOBI output is also read back with the built-in
reader. The suite needs no external tools; see [docs/TESTING.md](docs/TESTING.md).

## Status

In use behind bopds. PalmDOC compression is disabled (the encoder is known
broken), so MOBI files are uncompressed. Open technical debt is listed in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#known-issues-and-technical-debt).

## License

[MIT](LICENSE)
