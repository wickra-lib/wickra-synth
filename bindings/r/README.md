<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — R

---

**Deterministic synthetic market microstructure — for R. `install.packages("wickrasynth", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

The `wickrasynth` package brings the seeded generator into an R session through a small `.Call` glue over the wickra-synth C library: three functions, `wksynth_new`, `wksynth_command` and `wksynth_version`, exchanging JSON strings.

## Install

From r-universe:

```r
install.packages("wickrasynth", repos = "https://wickra-lib.r-universe.dev")
```

`configure` fetches the C library of exactly this package version from the wickra-synth GitHub release with base R's `download.file` — up to six tries, 20 s apart, so neither curl nor wget is needed — and bundles it next to the compiled `.Call` glue. Compiling that glue takes a C toolchain (Rtools on Windows). `WKSYNTH_INC` and `WKSYNTH_LIB` switch it to a local build instead, see below.

### Requirements

`DESCRIPTION` declares `R (>= 4.1)`. Nothing in the binding needs a feature
newer than base R has had for years — the floor is the oldest release this
project is willing to support rather than a technical minimum, because nothing
older is tested. CI builds against R `release` only.

### Building from this repository (contributors)

To compile against a `cargo build -p wickra-synth-c --release` from this checkout rather than the release download, name the directories of its header and library:

```bash
export WKSYNTH_INC=/path/to/bindings/c/include   # the header dir
export WKSYNTH_LIB=/path/to/target/release       # the library dir
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

With a library from `WKSYNTH_LIB`, R has to find it at run time as well: on `LD_LIBRARY_PATH` on Linux, `DYLD_LIBRARY_PATH` on macOS, `PATH` on Windows.

## Quick start

```r
library(wickrasynth)

spec <- paste0(
  '{"seed":42,"bars":20,"start_price":100.0,',
  '"regimes":[{"kind":"trend","len":20,"drift":0.002,"vol":0.01}],',
  '"microstructure":{"book_depth":5,"spread_bps":4.0,"trade_rate":8.0}}'
)

synth <- wksynth_new(spec)
response <- wksynth_command(synth, '{"cmd":"generate"}')
cat(response)
```

### Surface

- **`wksynth_new(spec_json)`** — the generator for one spec (seed, bars, start price, regimes, microstructure) as an external pointer that a finalizer frees; a rejected spec stops with an R error.
- **`wksynth_command(synth, cmd_json)`** — sends `set_spec`, `generate`, `generate_stream` or `version` as `{"cmd": ...}` and returns the JSON answer as a character string.
- **`wksynth_version()`** — the wickra-synth version of the bundled C library.

`wksynth_command` stops with an R error on a closed handle or a negative code from the C library. A rejected spec or an unknown `cmd` does not: the string it returns reads `{"ok":false,"error":"..."}`.

### Determinism

The string `wksynth_command` returns is the C library's JSON, copied as is; parse it with a JSON package of your choice, and for one seed you parse the same text the Java and C# bindings receive.

## Benchmark

`.Call` passes the command into the C glue and the answer back as one string; how long the generating takes is measured in Rust: 100 000 bars with a 20-level book and 50 trades per bar in 200 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://synth.wickra.org/api/r>
- **Example:** [`examples/r/gen.R`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/r/gen.R)
- **Repository:** <https://github.com/wickra-lib/wickra-synth>

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-synth/blob/main/SECURITY.md>.

## Disclaimer

`wickra-synth` generates **synthetic** market data for testing, training and
demonstration. It is not real market data and is not financial advice; it comes
with no warranty.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-synth/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-synth/blob/main/LICENSE-MIT) at your option.
