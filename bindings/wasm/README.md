<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/npm.svg)](https://www.npmjs.com/package/wickra-synth-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — WASM

---

**Deterministic synthetic market microstructure — for WASM. `npm install wickra-synth-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

The synthetic-microstructure generator compiled to WebAssembly with [wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/), for a page or a bundler that wants seeded OHLCV, book, trade and funding data without a server: import the module, build a `Synth` from a spec, and read JSON answers from it.

## Install

```bash
npm install wickra-synth-wasm    # the bundler build of wasm-pack, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # for a page that has no bundler
wasm-pack build --target nodejs   # for node:test / Node.js
```

The output lands in `pkg/`.

## Quick start

```js
import { Synth } from "wickra-synth-wasm";

const spec = JSON.stringify({
  seed: 42,
  bars: 20,
  start_price: 100.0,
  regimes: [{ kind: "trend", len: 20, drift: 0.002, vol: 0.01 }],
  microstructure: { book_depth: 5, spread_bps: 4.0, trade_rate: 8.0 },
});

const synth = new Synth(spec);
const out = JSON.parse(synth.command(JSON.stringify({ cmd: "generate" })));
console.log(out.candles.length); // 20
```

### Surface

- **`new Synth(specJson)`** — the generator for one spec (seed, bars, start price, regimes, microstructure). A build with `--target web` has to `await init()` before.
- **`synth.command(cmdJson) -> string`** — `set_spec`, `generate`, `generate_stream` or `version` as `{"cmd": ...}`, answered with a JSON string.
- **`synth.version() -> string`** and the module-level **`version()`** — the wickra-synth version the `.wasm` was compiled from.

A spec the core rejects makes the constructor throw. A broken or unknown command does not: the browser gets `{"ok":false,"error":"..."}` back as the response.

### Determinism

In the browser the generator has no worker pool and runs on one thread, and that single-threaded run is the one the native build matches byte for byte, so a page and a Rust service with the same seed see the same candles.

## Benchmark

The `.wasm` is compiled from the same Rust code that natively builds 1 000 bars with a 5-level book and one trade per bar in 216 µs ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)); timings of the WebAssembly build itself are not in that table.

## Documentation

- **WebAssembly API page:** <https://synth.wickra.org/api/wasm>
- **Example:** [`examples/wasm/gen.mjs`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/wasm/gen.mjs) loads the `--target nodejs` build from `bindings/wasm/pkg` and prints the candles every other language prints.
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
