# go-xapian

[![ci](https://github.com/0kaba0hub/go-xapian/actions/workflows/ci.yml/badge.svg)](https://github.com/0kaba0hub/go-xapian/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/0kaba0hub/go-xapian.svg)](https://pkg.go.dev/github.com/0kaba0hub/go-xapian)
[![Go Report Card](https://goreportcard.com/badge/github.com/0kaba0hub/go-xapian)](https://goreportcard.com/report/github.com/0kaba0hub/go-xapian)
[![Release](https://img.shields.io/github/v/release/0kaba0hub/go-xapian)](https://github.com/0kaba0hub/go-xapian/releases)
[![License: GPL v2+](https://img.shields.io/badge/License-GPLv2%2B-blue.svg)](LICENSE)

A thin, dependency-free cgo binding over the [Xapian](https://xapian.org) C++
search library ([source](https://github.com/xapian/xapian)). It exposes
writable/read databases, documents, queries and search results — with no
application-domain assumptions — so any Go program can build full-text search on
top of Xapian.

Because cgo cannot call C++ directly (name mangling, templates, exceptions,
RAII), every call crosses through a small `extern "C"` shim (`shim.cc` /
`shim.h`) that converts Xapian C++ exceptions into Go errors. All handles are
opaque pointers owned by the caller until the matching `Close`/`Free`.

## Requirements

- Go 1.27+
- Xapian with development headers at build time:
  - Debian/Ubuntu: `sudo apt-get install libxapian-dev`
  - Alpine: `apk add xapian-core-dev`
  - macOS (Homebrew): `brew install xapian`

CI runs the tests against two Xapian versions:

- 2.0.0, the `xapian-core` package of Alpine 3.25;
- 2.2.1, built from the release archive after checking its SHA-256.

## Usage

```go
package main

import (
	"fmt"

	"github.com/0kaba0hub/go-xapian"
)

func main() {
	w, err := xapian.OpenWDB("/tmp/idx")
	if err != nil {
		panic(err)
	}
	doc := xapian.NewDoc()
	_ = doc.AddTerm("hello")
	_ = w.ReplaceDocument(1, doc)
	doc.Free()
	_ = w.Commit()
	w.Close()

	db, _ := xapian.OpenDBMulti([]string{"/tmp/idx"})
	defer db.Close()
	q, _ := xapian.QueryTerm("hello")
	defer q.Free()
	hits, _ := db.Search(q)
	fmt.Println(hits) // [{1 ...}]
}
```

## API surface

- `WDB` — writable database: `OpenWDB`, `Commit`, `Close`, `ReplaceDocument`,
  `DeleteDocument`, `SetMetadata`, `GetMetadata`, `DocCount`, `DocExists`.
- `DB` — read database (combines shards): `OpenDBMulti`, `Close`, `LastDocID`,
  `DocIDs`, `Compact`, `Search`.
- `Doc` — document builder: `NewDoc`, `Free`, `AddTerm`, `AddBooleanTerm`.
- `Query` — query tree: `QueryWildcard`, `QueryTerm`, `QueryMatchAll`,
  `QueryCombine`, `Free`.
- `MSetEntry` — one search hit (`DocID`, `Weight`).

## License

GPL-2.0-or-later — see [LICENSE](LICENSE). (Xapian itself is GPL-2.0-or-later;
linking it makes this binding GPL too.)
