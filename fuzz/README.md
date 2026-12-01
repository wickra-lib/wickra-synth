# Fuzzing Wickra Synth

One target per **input form**, not per function. The rule is that anything which
takes data from outside gets one, and the question a new target has to answer is
"what shape of input reaches this, and does anything else already cover it?"

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01
```

`nightly-2026-07-01` is the toolchain the `fuzz-smoke` job of `ci.yml` pins; a rolling nightly once hit a compiler crash in codegen, so the date only moves when every Wickra repository moves it.

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_toml` | The TOML spec parser. |
| `c_abi_buffer` | The C ABI's length-out buffer protocol. |
| `spec_parse` | The spec-parsing surface: arbitrary bytes are parsed as a `GenSpec` (JSON). |
| `generate` | The generator with a bounded spec derived from arbitrary bytes. |
| `rng_stream` | The PRNG driver: any seed must yield a total, panic-free draw stream — `next_f64` stays in `[0, 1)`, `next_normal` is finite, `next_poisson` never loops forever, and the same seed always produces the same sequence. |
| `command_json` | The `command_json` FFI boundary that every binding calls. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_toml
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu c_abi_buffer
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu generate
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu rng_stream
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu command_json
```

Without a limit a target keeps going until it finds a crash or you stop it. `fuzz-smoke` builds all six and gives each 30 seconds, one at a time, like this:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_toml -- -max_total_time=30
```

For wickra-synth, passing means: a spec that does not parse or validate comes back as an `Err` from `GenSpec::from_json` or `from_toml`, a broken command as `{"ok":false,...}` from `command_json`, a too-small buffer as a length from the C ABI, and no seed makes the PRNG panic or loop.
