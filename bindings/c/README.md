<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/release.svg)](https://github.com/wickra-lib/wickra-synth/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — C / C++

---

**Deterministic synthetic market microstructure — for C / C++. `cargo build -p wickra-synth-c --release` — a prebuilt shared/static library plus a generated `wickra_synth.h`, no system dependencies.**

`wickra-synth-c` wraps `wickra-synth-core` in four C functions — build a generator from a spec, send it commands, free it, read the version — compiled as a `cdylib` and a `staticlib`. The C#, Go, Java and R bindings of wickra-synth call exactly these four.

## Install

Every [wickra-synth release](https://github.com/wickra-lib/wickra-synth/releases) attaches, per platform, `wickra_synth.h`, the C++ wrapper `wickra_synth.hpp` and the shared and static library. To produce them from a checkout:

```bash
cargo build -p wickra-synth-c --release
# -> target/release/libwickra_synth.{so,dylib} or wickra_synth.dll (+ import lib) + a staticlib
```

A plain C program then needs `-I bindings/c/include` and `-lwickra_synth` (with `-L target/release`).

## Quick start

[`examples/c/gen.c`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/c/gen.c) is the runnable example the CI smoke job executes; in full:

```c
/* A runnable C example: generate synthetic microstructure through the
 * wickra-synth C ABI and print the raw JSON output. Every language example
 * uses the same seed and prints the same candles. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_synth.h"

static const char *SPEC =
    "{\"seed\":42,\"bars\":20,\"start_price\":100.0,"
    "\"regimes\":[{\"kind\":\"trend\",\"len\":20,\"drift\":0.002,\"vol\":0.01}],"
    "\"microstructure\":{\"book_depth\":5,\"spread_bps\":4.0,\"trade_rate\":8.0,"
    "\"funding\":{\"interval_bars\":8,\"base_rate\":0.0001,\"sensitivity\":0.5}}}";

static const char *CMD = "{\"cmd\":\"generate\"}";

int main(void) {
    WickraSynth *synth = wickra_synth_new(SPEC);
    if (!synth) {
        fprintf(stderr, "failed to build synth\n");
        return 1;
    }

    /* Length-out protocol: learn the length, then read into a caller buffer. */
    int len = wickra_synth_command(synth, CMD, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        wickra_synth_free(synth);
        return 1;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        wickra_synth_free(synth);
        return 1;
    }
    wickra_synth_command(synth, CMD, buf, (size_t)len + 1);

    printf("wickra-synth %s\n", wickra_synth_version());
    printf("output: %s\n", buf);

    free(buf);
    wickra_synth_free(synth);
    return 0;
}
```

### Surface

```c
#include "wickra_synth.h"

WickraSynth *wickra_synth_new(const char *spec_json);
void                wickra_synth_free(WickraSynth *handle);
int32_t             wickra_synth_command(WickraSynth *handle,
                                                 const char *cmd_json,
                                                 char *out, size_t cap);
const char         *wickra_synth_version(void);
```

- **`wickra_synth_new`** builds a synth from a spec JSON. Returns
  `NULL` if the argument is null, not UTF-8, or not a valid spec.
- **`wickra_synth_free`** releases the generator together with any response it still holds; `NULL` is ignored.
- **`wickra_synth_command`** applies a command JSON and writes the
  response JSON into the caller's buffer using a length-out protocol (below).
- **`wickra_synth_version`** returns a static, NUL-terminated version
  string (do not free).

### Command / response protocol

Everything after construction goes through `wickra_synth_command`.
Commands are JSON objects with a `"cmd"` field: `set_spec`, `generate`,
`generate_stream`, `version`. Responses are JSON, e.g. a `GenOutput`
`{"candles":[...],"book_snapshots":[...],"trades":[...],"funding":[...]}` for
`generate`, an `{"events":[...]}` list for `generate_stream`, or `{"ok":true}`
for `set_spec`.

The answer lands in a buffer you own, in a measure-then-write pair, as `gen.c` above does: called with `out = NULL, cap = 0`, `wickra_synth_command` runs the command and returns the length of the JSON answer; called again with at least `len + 1` bytes it writes that answer and a NUL. The second call does not run the command again — the handle keeps the measured answer, keyed on the command bytes — so a `set_spec` inside the pair changes the spec exactly once. When `cap` is already larger than the answer, the first call writes it.

| Return | Meaning |
|--------|---------|
| `>= 0` | Length of the JSON answer, without the NUL. |
| `-1` `WICKRA_SYNTH_ERR_NULL` | `handle` or `cmd_json` was `NULL`. |
| `-2` `WICKRA_SYNTH_ERR_UTF8` | `cmd_json` is not UTF-8. |
| `-3` `WICKRA_SYNTH_ERR_PANIC` | The core panicked; the panic stopped at the boundary. |
| `-4` `WICKRA_SYNTH_ERR_PENDING` | A different command arrived before the measured answer was collected: finish the pair, or measure again with `out = NULL, cap = 0`. |

A spec the core rejects or a `cmd` it does not know is no error code: the answer itself reads `{"ok":false,"error":"..."}`.

Because a given seed produces byte-identical output on every platform, the JSON
a caller reads here matches, byte for byte, what every other language binding
and the [`wickra-synth` CLI](https://github.com/wickra-lib/wickra-synth) produce.

### Header generation

`include/wickra_synth.h` is generated with [cbindgen] and committed; CI
fails if it drifts from the source. Regenerate after changing the ABI:

```sh
cbindgen --config cbindgen.toml --crate wickra-synth-c --output include/wickra_synth.h
```

## Benchmark

In C the answer arrives already serialised as JSON in your buffer; the generation behind it is measured in Rust, where 100 000 bars with a 5-level book and 50 trades per bar take 140 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)).

## Documentation

- **C and C++ API page:** <https://synth.wickra.org/api/c>
- **Examples:** [`examples/c/`](https://github.com/wickra-lib/wickra-synth/tree/main/examples/c) — `gen.c` and `gen.cpp`, the golden checks in C and C++, and `streaming_test.c` for `generate_stream`.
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

[cbindgen]: https://github.com/mozilla/cbindgen
