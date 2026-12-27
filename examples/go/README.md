# Wickra Synth examples — Go

`gen.go` runs the seed-42 spec through the [Go binding](../../bindings/go) and prints three candles. Its `go.mod` replaces the binding with `../../bindings/go`, so cgo links against whatever library sits in that directory's `lib/<goos>_<goarch>/`.

## Run

From the repository root, the CI `examples` job does this on Linux x86-64 (use your own `GOOS_GOARCH` directory elsewhere):

```bash
cargo build -p wickra-synth-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_synth.so bindings/go/lib/linux_amd64/
export LD_LIBRARY_PATH="$PWD/bindings/go/lib/linux_amd64:${LD_LIBRARY_PATH:-}"
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `gen.go` | `wickra.New`, one `generate` command, the candles decoded with `encoding/json`, three of them printed. |
