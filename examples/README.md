# Wickra Synth examples

A runnable "generate a synthetic market" example in every language. Each one
builds a generator from the **same seeded spec** — seed `42`, 20 bars starting
at price `100.0`, a single trend regime (`drift 0.002`, `vol 0.01`), a 5-level
book at `4 bps` spread and `8` trades/bar, plus an 8-bar funding cycle — and
prints the version and the first three candles.

The commands below are the ones the `examples` job in [`ci.yml`](../.github/workflows/ci.yml) runs, from the repository root unless a step says otherwise. The job builds the C library twice before the bindings that need it: `cargo build -p wickra-synth-c --release` for C, C++, C#, Go and R, and `cargo build -p wickra-synth-c` because the Java example loads the debug build from `target/debug`.

## Rust — `examples/rust/`

```bash
cargo run -p wickra-synth-example
```

| Example | What it does |
| --- | --- |
| `src/main.rs` (binary `gen`) | Calls `wickra_synth_core::generate` on the spec and prints the version and three candles. |

## C / C++ — `examples/c/`

```bash
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
./examples/c/build/gen
./examples/c/build/genpp
```

| Example | What it does |
| --- | --- |
| `gen.c` | Measures the answer with `wickra_synth_command(..., NULL, 0)`, reads it into a `malloc`ed buffer and prints the raw JSON. |
| `gen.cpp` | The same call from C++ with a `std::vector<char>` buffer. |
| `golden_test.c`, `golden_test.cpp` | `ctest` cases of the C ABI job: every golden spec, answer compared byte for byte (the C++ one through `wickra_synth.hpp`). |
| `streaming_test.c` | `ctest` case: `generate_stream` must describe the same market as `generate`. |

## C# — `examples/csharp/`

```bash
dotnet run --project examples/csharp/Gen -c Release
```

| Example | What it does |
| --- | --- |
| `Gen/Program.cs` | Parses the answer with `System.Text.Json` and prints three candles as raw JSON. |

## Go — `examples/go/`

The example's `go.mod` replaces the module with `../../bindings/go`, so the library has to be staged there first (Linux x86-64 shown):

```bash
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_synth.so bindings/go/lib/linux_amd64/
export LD_LIBRARY_PATH="$PWD/bindings/go/lib/linux_amd64:${LD_LIBRARY_PATH:-}"
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `gen.go` | Unmarshals the candles with `encoding/json` and prints three of them. |

## Java — `examples/java/`

```bash
mvn -B -q -f bindings/java package -DskipTests
javac -cp bindings/java/target/classes examples/java/Gen.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir=target/debug \
  -cp "bindings/java/target/classes:examples/java/out" Gen
```

| Example | What it does |
| --- | --- |
| `Gen.java` | Opens a `Synth` in try-with-resources and prints the generated JSON. |

## R — `examples/r/`

With `WKSYNTH_INC=bindings/c/include` and `WKSYNTH_LIB=target/release` set, as the job sets them:

```bash
export LD_LIBRARY_PATH="$WKSYNTH_LIB:${LD_LIBRARY_PATH:-}"
R CMD INSTALL bindings/r
Rscript examples/r/gen.R
Rscript bindings/r/golden_test.R
```

| Example | What it does |
| --- | --- |
| `gen.R` | Calls `wksynth_new` and `wksynth_command` and prints the answer. |

## Python — `examples/python/`

This step runs inside `bindings/python`:

```bash
pip install --require-hashes -r ../../.github/requirements/ci-dev-py3.txt
maturin build --release --out dist
pip install --no-index --find-links dist wickra-synth
python ../../examples/python/gen.py
```

| Example | What it does |
| --- | --- |
| `gen.py` | Loads the answer with `json.loads` and prints the version, the bar count and three candles. |

## Node.js — `examples/node/`

```bash
cd bindings/node
npm install --no-audit --no-fund
npx napi build --platform --release
cd ../../examples/node
npm install --no-audit --no-fund
node gen.js
```

| Example | What it does |
| --- | --- |
| `gen.js` | `require`s the addon, runs `generate` and prints three candles. |

## WebAssembly — `examples/wasm/`

The example runs the WebAssembly build under Node, so the package is built for the `nodejs` target:

```bash
(cd bindings/wasm && wasm-pack build --target nodejs)
node examples/wasm/gen.mjs
```

| Example | What it does |
| --- | --- |
| `gen.mjs` | Loads `bindings/wasm/pkg/wickra_synth_wasm.js` and prints the candles the native builds print. |

## Example specs

[`data/specs/`](data/specs) holds one spec per regime — `trend.json`, `range.json`, `vol.json`, `crash.json` — and `mixed.json`, which chains all four. No example reads them; they are inputs for the CLI, `cargo run -p wickra-synth -- --spec examples/data/specs/crash.json`, or for any binding in place of the inline spec. The cross-language golden fixtures every binding is checked against live in [`../golden/`](../golden).
