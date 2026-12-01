<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Synth — deterministic synthetic market microstructure: OHLCV, order book, trades and funding from a single seed, byte-identical across ten languages" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/ci.svg)](https://github.com/wickra-lib/wickra-synth/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-synth)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-synth)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-synth/license.svg)](https://github.com/wickra-lib/wickra-synth#license)

# Wickra Synth — Java

---

**Deterministic synthetic market microstructure — for Java. `org.wickra:wickra-synth` — prebuilt native library inside the jar, no JNI, no system dependencies.**

`org.wickra.synth.Synth` calls the wickra-synth C library through the Foreign Function & Memory API (Panama) — no JNI glue to compile — and returns the generator's answers as JSON strings for whichever JSON library your project already uses.

## Requirements

- JDK 22 or newer, started with `--enable-native-access=ALL-UNNAMED`, since `Native.java` binds the C functions through the FFM API.
- The `wickra_synth` library. The published jar bundles it under `/native/<os>-<arch>/` and copies it to a temporary file on first use; `-Dnative.lib.dir=<dir>` takes precedence, which is how this repository's Maven build points at a `cargo build -p wickra-synth-c` output in `target/debug`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-synth</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-synth:0.2.3")
```

## Quick start

```java
import org.wickra.synth.Synth;

String spec = "{\"seed\":42,\"bars\":20,\"start_price\":100.0,"
    + "\"regimes\":[{\"kind\":\"trend\",\"len\":20,\"drift\":0.002,\"vol\":0.01}],"
    + "\"microstructure\":{\"book_depth\":5,\"spread_bps\":4.0,\"trade_rate\":8.0}}";

try (Synth synth = new Synth(spec)) {
    String response = synth.command("{\"cmd\":\"generate\"}");
    System.out.println(response);
}
```

### Surface

- **`new Synth(String specJson)`** — the generator for one spec (seed, bars, start price, regimes, microstructure); a spec the core rejects throws `IllegalArgumentException`. `Synth` is `AutoCloseable`, so a try-with-resources block frees the native handle.
- **`String command(String cmdJson)`** — sends `set_spec`, `generate`, `generate_stream` or `version` as `{"cmd": ...}` and returns the JSON answer.
- **`static String version()`** — the wickra-synth version of the loaded native library.

`command` throws `IllegalStateException` on a closed `Synth` or when its measuring C call returns a negative code (null pointer, invalid UTF-8, a caught panic). A rejected spec or an unknown `cmd` is no exception: the returned string reads `{"ok":false,"error":"..."}`.

### Determinism

`command` turns the bytes the C library wrote straight into a `String`, without a JSON round trip in Java, so for one seed it holds the same text the Go module and the Node addon return.

## Benchmark

A `command` is two FFM downcalls inside a confined `Arena`, one to measure and one to write; the generator behind them is Rust's, measured at 10 000 bars with a 5-level book and 50 trades per bar in 14.4 ms ([BENCHMARKS.md](https://github.com/wickra-lib/wickra-synth/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://synth.wickra.org/api/java>
- **Example:** [`examples/java/Gen.java`](https://github.com/wickra-lib/wickra-synth/blob/main/examples/java/Gen.java), run with `-Dnative.lib.dir` pointing at a local C ABI build.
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
