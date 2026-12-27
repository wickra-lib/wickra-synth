<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/npm.svg)](https://www.npmjs.com/package/wickra-synth)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — Node.js

---

**Deterministic synthetic market microstructure — for Node.js. `npm install wickra-synth` — prebuilt native binary, no system dependencies.**

A native addon built with [napi-rs](https://napi.rs/) that runs the seeded generator inside the Node process: `new Synth(spec)` takes the spec as a JSON string, and every `command` returns the core's JSON answer.

## Install

```bash
npm install wickra-synth
```

npm installs only the one of the six platform packages that fits your machine (`wickra-synth-linux-x64-gnu`, `wickra-synth-darwin-arm64`, `wickra-synth-win32-x64-msvc` and their siblings) as an optional dependency; Node 22 or newer.

### Building from this repository (contributors)

```bash
npm install
npm run build   # napi build --platform --release
npm test        # node --test
```

`napi build` writes `index.js` and `index.d.ts`; both are committed, and a CI step rebuilds them and fails when they differ from the commit.

## Quick start

```js
const { Synth } = require("wickra-synth");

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
console.log(out.candles[0]);     // { ts: 1700000000, open: 100.0, ... }

// The same seed yields byte-identical output in every language binding.
```

### Surface

- **`new Synth(specJson)`** — takes the seed, the bar count, the start price, the regimes and the microstructure settings as one JSON string.
- **`synth.command(cmdJson) -> string`** — runs one of `set_spec`, `generate`, `generate_stream` or `version`, sent as `{"cmd": ...}`, and hands the answer back as a JSON string.
- **`synth.version() -> string`** — the wickra-synth version compiled into this addon.

Only the constructor throws, when the core rejects the spec. `command` never throws: a command string that is not JSON, a missing or unknown `cmd`, or a bad spec sent with `set_spec` comes back as `{"ok":false,"error":"..."}` in the returned string.

### Determinism

Whether you call `generate` once or walk `generate_stream`, a seed gives the same bytes in Node as in the Rust crate: the addon passes the core's JSON through without re-encoding it.

## Benchmark

`JSON.parse` on the returned string is the work that happens in Node; generating is done in the Rust core, which builds 10 000 bars with a 20-level book and 50 trades per bar in 16.1 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://synth.wickra.org/api/node>
- **Example:** [`examples/node/gen.js`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/node/gen.js) runs the spec above with a funding schedule and prints the addon version, the bar count and three candles.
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
