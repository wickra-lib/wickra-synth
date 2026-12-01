<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-synth-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — Go

---

**Deterministic synthetic market microstructure — for Go. `go get github.com/wickra-lib/wickra-synth-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

A cgo package around the wickra-synth C library: `wickra.New` takes a spec as a JSON string, `Command` sends it commands, and what comes back are the core's JSON answers, ready for `encoding/json`.

## Install

```bash
go get github.com/wickra-lib/wickra-synth-go
```

`wickra-synth-go` is the module the release workflow mirrors out of this directory: its `go.mod` names the standalone path, and it carries `include/wickra_synth.h` plus a prebuilt `wickra_synth` library in `lib/<goos>_<goarch>/`. cgo still needs a C compiler. Linux and macOS find the library through the rpath set at link time; on Windows, `wickra_synth.dll` has to sit next to the executable or on `PATH`.

### Building from this repository (contributors)

`bindings/go` is the source the mirror is cut from. A local `go test` needs the C library in the `lib/<goos>_<goarch>/` directory cgo links against — on Linux x86-64:

```bash
cargo build -p wickra-synth-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_synth.so bindings/go/lib/linux_amd64/
```

`go test ./...` inside `bindings/go` then runs `synth_test.go` and the golden check `golden_test.go`.

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-synth/bindings/go"
)

func main() {
	spec := `{"seed":42,"bars":20,"start_price":100.0,` +
		`"regimes":[{"kind":"trend","len":20,"drift":0.002,"vol":0.01}],` +
		`"microstructure":{"book_depth":5,"spread_bps":4.0,"trade_rate":8.0}}`

	synth, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer synth.Close()

	resp, err := synth.Command(`{"cmd":"generate"}`)
	if err != nil {
		panic(err)
	}
	fmt.Println(resp)
}
```

### Surface

- **`New(specJSON string) (*Synth, error)`** — parses the spec (seed, bars, start price, regimes, microstructure) and returns the generator; a spec the core rejects returns an `error`. `defer synth.Close()` frees the C handle.
- **`(*Synth) Command(cmdJSON string) (string, error)`** — sends `set_spec`, `generate`, `generate_stream` or `version` as `{"cmd": ...}` and returns the JSON answer.
- **`Version() string`** — the wickra-synth version of the linked C library.

`Command` returns an `error` only when its measuring C call returns a negative code: a nil handle, a command that is not UTF-8, or a panic caught at the boundary. It makes both calls back to back, so the C ABI's "different command in between" code cannot reach it. A rejected spec or an unknown `cmd` is not a Go error; the string then reads `{"ok":false,"error":"..."}`.

### Determinism

`Command` hands back the JSON exactly as the C library wrote it, without decoding it in Go, so for one seed the string is the one the Rust crate and the Python wheel produce.

## Benchmark

Each `Command` is two cgo calls, measure and write; the work behind them is Rust's — 1 000 bars with a 20-level book and 50 trades per bar take 1.10 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://synth.wickra.org/api/go>
- **Example:** [`examples/go/gen.go`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/go/gen.go) decodes the candles with `encoding/json` and prints three of them; its `go.mod` points at this directory with a `replace`.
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
