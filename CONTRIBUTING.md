# Contributing to the Odin RDF family

This file applies to every repository in the [odin-rdf](https://github.com/odin-rdf)
organization: [odin-rdf-parser](https://github.com/odin-rdf/odin-rdf-parser),
[odin-rdf-record](https://github.com/odin-rdf/odin-rdf-record),
[odin-rdf-sparql](https://github.com/odin-rdf/odin-rdf-sparql),
[odin-rdf-shacl](https://github.com/odin-rdf/odin-rdf-shacl), and
[odin-rdf-kv](https://github.com/odin-rdf/odin-rdf-kv).

odin-rdf-kv, an embedded key/value store, stands apart from the other four:
it imports nothing from the family, and nothing in the family imports it.

[odin-rdf-store](https://github.com/odin-rdf/odin-rdf-store) is **retired**
(final tag `v0.7.0`, no consumers since 2026-08-25) and read-only. It is kept
for its ADRs, which the other repositories cite throughout; nothing here
applies to it.

## Getting set up

The RDF projects reach each other through **relative Odin collections**, not
vendored copies or submodules — `-collection:rdf=../odin-rdf-parser`,
`-collection:record=../odin-rdf-record`. They must therefore sit side by side
in one directory:

```
odin-rdf/
├── odin-rdf-parser/
├── odin-rdf-record/
├── odin-rdf-sparql/
├── odin-rdf-shacl/
└── odin-rdf-kv/
```

Clone the ones you need into that layout — `init.sh` at the checkout root
does it for all five. A collection resolves in the *importing* compilation,
not the imported checkout, so a project that uses the record also needs the
parser present — the record's own sources import `rdf:`. odin-rdf-kv
declares no collection and builds on its own.

The same mechanism carries projects *outside* the family, with one extra hop:
a consumer keeps its own checkout beside `odin-rdf/` rather than inside it,
and points its collections into that directory instead of at its own
siblings. A consumer — `odin-rdf-app` here — is laid out like this:

```
workspace/
├── odin-rdf/       ← the five repositories, as above
└── odin-rdf-app/   ← -collection:rdf=../odin-rdf/odin-rdf-parser, and so on
```

Nothing in the family requires that shape — the collection flags take any
path, and a consumer that keeps the checkout root elsewhere need only say so
once, in its own build. Keeping it adjacent is what lets the relative paths
committed to a Makefile work on a fresh clone.

## Building and testing

Each repository runs its suite its own way, from the repository's root.
CI builds with the latest [Odin](https://odin-lang.org) release; use it
locally too.

**odin-rdf-record, odin-rdf-sparql and odin-rdf-shacl** are `make`-driven:

```sh
make test    # the full suite
make check   # vet every package with -vet -strict-style, plus the repository's own checks
make help    # list targets
```

odin-rdf-record needs `python3` for both: `make test` runs an independent
Python verifier beside the Odin one, and `make check` ends with `make api`,
which holds the exported surface to `doc/api-surface.txt`. odin-rdf-sparql
and odin-rdf-shacl also have `make bench`, which builds the benchmarks with
release flags and runs them.

**odin-rdf-parser** has no Makefile; you call `odin` directly. These are
the commands its CI runs, and its README describes what each test command
covers:

```sh
odin check rdf/turtle -no-entry-point -vet -strict-style
odin check rdf/trig -no-entry-point -vet -strict-style
odin check rdf/triples -no-entry-point -vet -strict-style
odin check rdf/quads -no-entry-point -vet -strict-style
odin test rdf/turtle -all-packages -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test rdf/trig -all-packages -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test rdf/triples -all-packages -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test rdf/quads -all-packages -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test tests/w3c/harness -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test tests/guards -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
odin test tests/readme -define:ODIN_TEST_FAIL_ON_BAD_MEMORY=true
```

Name the four format packages, not `rdf`: `-all-packages` reaches only
what the named package imports, and the root `rdf` package imports none of
the formats.

**odin-rdf-kv** has no Makefile either; its gate is a script:

```sh
scripts/test.sh                # debug, -o:speed, AddressSanitizer and the crash-sweep build, then odin check for darwin and linux on arm64 and amd64
scripts/test.sh --steady       # the same, plus the steady-state tests (minutes per configuration)
scripts/test-linux.sh arm64    # the suite in a Linux container; needs Docker (amd64 runs emulated on Apple Silicon)
```

Its README lists the modes that run only on demand.

**A change is not done until its repository's gate is green**: `make test`
and `make check` in odin-rdf-record, odin-rdf-sparql and odin-rdf-shacl,
the commands above in odin-rdf-parser, and `scripts/test.sh` in
odin-rdf-kv.

CI runs on Linux (`ubuntu-latest`), and odin-rdf-parser's runs on Windows
as well. No repository runs CI on macOS, so **a failure that happens only
on darwin shows up only in a local run**. darwin is supported everywhere
in the family, and a run on a Mac is where it is tested.
odin-rdf-record and odin-rdf-kv narrow the gap: their CI type-checks their
packages for darwin (arm64 and amd64) from the Linux runner, so a darwin
compile error is caught there, while a darwin test failure is not. Windows
is supported by odin-rdf-parser alone.

Two more ways a local run and CI can differ. CI builds against released
tags of the siblings, the ones pinned in each repository's
`.github/workflows/ci.yml`, where a local build uses whatever is checked
out beside it. And odin-rdf-kv's CI runs one configuration of its suite
(`-o:speed` with `KV_IO_HOOK` and `KV_NO_SYNC`), a subset of what
`scripts/test.sh` runs.

## What correctness means here

- **The W3C test suites define "done."** Each RDF layer runs the official
  suites for its layer hermetically, offline: odin-rdf-parser,
  odin-rdf-sparql and odin-rdf-shacl vendor theirs under `tests/w3c/`, and
  odin-rdf-record loads the parser's through the sibling checkout. A
  feature that the relevant suite does not cover still needs a test; a
  feature the suite *does* cover is measured by the suite. odin-rdf-kv is
  not an RDF layer and has no W3C suite; its own suite, crash sweeps
  included, is the measure there.
- **There is no `Term_ID` width matrix.** Testing width-sensitive code at
  both widths was a family rule while odin-rdf-store made the width a
  build-time choice. It was retired on 2026-08-25: odin-rdf-record fixes
  its widths by design, because its inline term encoding is frozen at first
  write, so the rule binds only the retired store and nothing here builds
  twice for width.
- **Memory is checked, not assumed.** Suites run with
  `ODIN_TEST_FAIL_ON_BAD_MEMORY=true` (the Makefiles pass it, and so do the
  parser commands above), promoting leaks and bad frees from warnings a
  passing build hides into failures. odin-rdf-kv checks memory with the
  AddressSanitizer build in `scripts/test.sh` instead.
- **README examples are compiled.** Each repository holds its README's code
  in `tests/readme` (in odin-rdf-kv, `tests/readme_test.odin`) so
  documentation cannot drift from the API. If you change an example, change
  it in both places.

## Design conventions

- **Primitives over frameworks.** Each layer supplies building blocks and
  leaves policy to its consumers. Servers, protocol layers, and pipelines
  are out of scope everywhere in the family.
- **Consume the interface, don't bypass it.** Downstream projects reach
  storage only through odin-rdf-record's published read API. If
  something is missing, propose it upstream with the evidence that
  motivated it rather than working around it locally.
- **Idiomatic Odin.** Explicit memory management, allocator awareness,
  streaming over materialization, straightforward procedural APIs.
- **Public APIs carry contract documentation** — lifetimes, ownership, and
  what a caller may rely on, not a restatement of the signature.

## Architecture decisions

Non-obvious decisions are recorded as ADRs in a repository's `.metis/adrs/`
(odin-rdf-parser, odin-rdf-record and odin-rdf-shacl hold them today) and
referenced from the code they govern (`STORE-A-0001`, `RDF-A-0001`, and so
on; the `STORE-` ones are in the retired odin-rdf-store). If you are about to contradict one, that is worth discussing in an
issue first — and if the ADR is simply wrong, saying so is a welcome
contribution.

## Pull requests

Small and focused beats large and comprehensive. Explain *why* in the
commit message; the diff already shows *what*. If a change is a trade-off,
say what you traded and what you considered.

Bug reports are most useful with the input that triggers them — an RDF
document, a query, a shapes graph — reduced as far as you can get it.
