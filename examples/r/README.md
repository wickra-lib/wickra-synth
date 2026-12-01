# Wickra Synth examples — R

`gen.R` loads `wickrasynth`, builds the seed-42 generator with `wksynth_new`, sends `generate` with `wksynth_command` and prints the version and the JSON answer. To run it against this checkout rather than a released package, install the [R binding](../../bindings/r) over a local C library, as the CI `examples` job does:

```bash
cargo build -p wickra-synth-c --release
export WKSYNTH_INC="$PWD/bindings/c/include" WKSYNTH_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKSYNTH_LIB:${LD_LIBRARY_PATH:-}"
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/gen.R
Rscript bindings/r/golden_test.R
```

`golden_test.R` is not an example but the R side of the golden check the job runs right after it.

## The examples

| Example | What it does |
|---------|--------------|
| `gen.R` | `wksynth_new(spec)`, `wksynth_command(synth, '{"cmd":"generate"}')`, version and answer printed with `cat`. |
