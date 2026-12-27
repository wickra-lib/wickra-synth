# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **Two quick starts of the READMEs run.** The Go one imports the module `go get`
  installs, `wickra-synth-go`; the npm WebAssembly package has no `init()`.
- **Dependency updates from Dependabot (#118-#120):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and twelve GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
  The jar is no longer attached to the page as well; it lives on Maven
  Central with its signatures.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 58 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. No manifest changed.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; correct the action version comments Dependabot
  left behind; run every entry on the family's schedule and cooldown; use
  setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.

## [0.2.1] - 2026-10-28

A maintenance release: the generators and their output are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

Generation is unchanged; the optional indicator oracle and the CSV reader move
to wickra 2.0.

### Changed

- **wickra-core and wickra-data 2.0,** the formula-audit release. The `validate`
  feature's oracle (an SMA) and the CLI's CSV candle reader are unchanged in 2.0.

## [0.1.4] - 2026-09-23

A maintenance release: the generator and its bindings are unchanged. It
publishes the refreshed dependency tree and toolchain pins.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 62 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. No manifest changed.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The Go install line names the published module.** The badge and `go get`
  in `bindings/go/README.md` pointed at the in-repo path
  `github.com/wickra-lib/wickra-synth/bindings/go`, which the Go proxy never
  serves; they now name the mirror `github.com/wickra-lib/wickra-synth-go`, as the
  other bindings' READMEs do.

### Documentation

- **The README opens with the library, and the snippet is tested.** Its first
  code block sat under `## Quickstart`, below Status and Documentation; the
  opening now shows the two calls the library is -- `GenSpec::from_json` and
  `generate`, with the replay assertion that is the whole contract -- then the
  same generation from the command line, as the siblings open.
  `crates/synth-core/tests/readme_snippet.rs` compiles and runs the snippet, so
  the README cannot drift from the API.

## [0.1.3] - 2026-09-18

### Changed

- **The Python 3.9 CI row installs no pytest.** One `ci-dev.txt` compiled for
  3.9 served every matrix row, which held pytest at 8.4.2 (below the fix for
  GHSA-6w46-j5rx-g56g) for 3.13 as well, needed an OSV suppression to say so
  and a Dependabot hold on the pytest major. The lock is split the way the
  family's is -- `ci-dev-py3.txt` with pytest 9.1.1 for 3.10 and up and the
  example job, `ci-dev-py39.txt` with maturin alone -- and the 3.9 row runs the
  same three modules through `bindings/python/tests/run_without_pytest.py`.
  `test_golden` loops over the corpus rather than parametrizing, with the spec
  name in the message; the suppression and the hold go with the exposure.
- **`fuzz/Cargo.lock` is a local artifact.** It was committed so a detached
  workspace would resolve the same everywhere, and it aged: it still named the
  crates at 0.1.0 two releases later, because nothing that bumps the workspace
  refreshes a detached lock. It is untracked and ignored now like in 22
  siblings; the `/fuzz` Dependabot entry stays and moves the manifest's ranges.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `toml = "1"` where the family writes `"1.1"`, the Maven compiler and surefire
  plugins one line behind (3.16.0 / 3.6.0), `@napi-rs/cli` ^3.8.6 against
  ^3.9.0, `codspeed-criterion-compat = "5"` against `"5.0.1"`, the C example's
  `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the example job
  running the newest Go and Java rather than the floors (`go 1.23`,
  `release 22`, `dotnet 8.0.x` now), and `examples/node` absent from Dependabot.

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **The Python 3.9 CI row installs no pytest.** One `ci-dev.txt` compiled for
  3.9 served every matrix row, which held pytest at 8.4.2 (below the fix for
  GHSA-6w46-j5rx-g56g) for 3.13 as well, needed an OSV suppression to say so
  and a Dependabot hold on the pytest major. The lock is split the way the
  family's is -- `ci-dev-py3.txt` with pytest 9.1.1 for 3.10 and up and the
  example job, `ci-dev-py39.txt` with maturin alone -- and the 3.9 row runs the
  same three modules through `bindings/python/tests/run_without_pytest.py`.
  `test_golden` loops over the corpus rather than parametrizing, with the spec
  name in the message; the suppression and the hold go with the exposure.
- **`fuzz/Cargo.lock` is a local artifact.** It was committed so a detached
  workspace would resolve the same everywhere, and it aged: it still named the
  crates at 0.1.0 two releases later, because nothing that bumps the workspace
  refreshes a detached lock. It is untracked and ignored now like in 22
  siblings; the `/fuzz` Dependabot entry stays and moves the manifest's ranges.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `toml = "1"` where the family writes `"1.1"`, the Maven compiler and surefire
  plugins one line behind (3.16.0 / 3.6.0), `@napi-rs/cli` ^3.8.6 against
  ^3.9.0, `codspeed-criterion-compat = "5"` against `"5.0.1"`, the C example's
  `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the example job
  running the newest Go and Java rather than the floors (`go 1.23`,
  `release 22`, `dotnet 8.0.x` now), and `examples/node` absent from Dependabot.

### Fixed

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.13 but kept the release
  checksums of 0.12.10, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.2] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.

## [0.1.1] - 2026-09-06

Completes what 0.1.0 could not. That tag reached crates.io, PyPI, Maven Central,
NuGet, the Go mirror and `wickra-synth-wasm`, then failed on the npm job before
publishing the main package or its six platform packages — so `wickra-synth` has
no 0.1.0 on npm, and there is no GitHub release for the tag.

### Changed

- **maturin reaches 1.15.0, the version the four sibling repos run.** Dependabot
  offered it twice and could not carry it: on Python 3.9 maturin 1.15.0 requires
  `tomli` (3.11+ has `tomllib` in the stdlib), and rewriting the maturin line
  alone leaves that requirement unpinned, so `--require-hashes` refuses the whole
  install and five Python jobs fail. Recompiled with
  `uv pip compile --upgrade --python-version 3.9 --generate-hashes`, which
  resolves the closure properly — maturin 1.15.0, packaging 26.3, pygments 2.21.0
  — and holds pytest at 8.4.2, because the 3.9 floor still applies to it.

### Fixed

- **A test spelled the version out, so the bump that fixed the release broke the
  build.** `version_command` asserted against the literal `0.1.0`, which makes
  every version bump fail a test — and makes the release the thing that
  discovers it. It reads `CARGO_PKG_VERSION` now; the shape of the reply is what
  the assertion was for.

- **The npm publish asked whether the binaries had been moved, two steps before
  moving them.** `Every platform package has its binary` reads
  `npm/<platform>/`, which `napi artifacts` fills — and that step stood *after*
  it, so the guard reported all six packages empty and the job failed on the
  v0.1.0 tag. The two proofs were added after the step they depend on and had
  never run against a real tag until then. `napi artifacts` now runs directly
  after the artefact download, ahead of both proofs.

  The guard did its job: it stopped six empty stubs from publishing, which is
  not recoverable on npm. Everything else in the run went out — crates.io, PyPI,
  Maven Central, NuGet, the Go mirror and `wickra-synth-wasm`.

## [0.1.0] - 2026-09-06

### Fixed

- **`Lint workflows` was red on `main`, and every pull request inherited it.**
  actionlint's shellcheck pass flagged SC2016 in the packed-tarball check: the
  error message wrapped `files` in backticks inside a single-quoted string, which
  shellcheck reads as an unexpanded command substitution. The word no longer
  carries backticks.

- **The examples job installed maturin unpinned.** `ci.yml` already carries the
  reasoning one job above it — *"the hash-pinned lock, not a bare `pip install
  maturin pytest`. The lock existed and nothing installed it, so the pinning
  proved nothing"* — and the examples job did exactly that. It now installs
  `--require-hashes -r .github/requirements/ci-dev.txt` like its neighbour.
  (OpenSSF Scorecard `PinnedDependenciesID`.)

- **`@napi-rs/cli` reached 3.8.6, with the generated loader it emits.**
  `bindings/node/index.js` is generated and committed, and 3.8 emits a different
  loader: bumping the manifests alone leaves the 590-line loader from 3.7 against
  the new CLI, which fails at `Failed to load native binding` on Node 22 and 24.
  The regenerated loader ships with the bump, and the lock pins 3.8.6 — the same
  version `wickra-exchange` and `wickra-benchmark` run.

### Changed

- **Dependabot no longer offers a pytest major for the CI requirements.**
  `ci-dev.txt` is compiled with `--python-version 3.9`, which is what lets one
  lock cover the 3.9-through-3.13 matrix. Dependabot resolves against its own
  interpreter and cannot see that floor, so it offered pytest 9.1.1
  (`requires-python >=3.10`) and the three 3.9 jobs failed. The major is ignored
  for that ecosystem; everything below it is still offered, and
  `scripts/update-lockfiles.sh` — which does apply the floor — remains the way
  the lock moves.

### Added

- `docs/`: deep-dive documentation — `ARCHITECTURE.md` (workspace layout and the
  core-only-randomness design), `GENSPEC.md` (the input specification),
  `REGIMES.md` (the trend/range/crash/vol price-path formulas),
  `MICROSTRUCTURE.md` (order book, trades and funding), `DETERMINISM.md` (the
  PRNG and the fixed per-bar draw-order contract), and `Cookbook.md` (recipes).
  `BENCHMARKS.md` now carries measured generation-throughput numbers.
- `.github/workflows/`: the full CI suite — `ci.yml` (format/clippy on both
  feature sets, a 3-OS × 2-feature test matrix, MSRV 1.86 + MSRV-node 1.88,
  cargo-deny, a CLI smoke test, and per-binding jobs for the C ABI, Python,
  Node.js, WASM, Go, C#, Java and R with header/index drift checks), plus
  `codeql.yml`, `scorecard.yml`, `zizmor.yml`, `links.yml`, `bench.yml`,
  `sync-metadata.yml` and a USER-GO-gated `release.yml`.
- `examples/`: a runnable "generate a synthetic market" example in every
  language (Rust, Python, Node.js, C, C++, Go, C#, Java, R), each printing the
  same first three candles from seed 42 — a visible cross-language-equality
  proof.
- `wickra-synth-core` tests: `conformance` (serde round-trip of every spec/output type;
  unknown/missing fields and unknown regime kinds are rejected), `golden`
  (byte-exact against `golden/expected`), `stream_eq_batch` (the reassembled
  event stream equals the batch output), `rng_vectors` (fixed SplitMix64 /
  xoshiro256++ reference vectors — the reproducibility anchor), and
  `proptest_invariants` (random specs stay finite and well-formed; same seed →
  identical output).
- `fuzz/`: cargo-fuzz targets `spec_parse`, `generate` (bounded to avoid OOM),
  `rng_stream`, and `command_json` — the parse/generate/PRNG/FFI surfaces must
  never panic on arbitrary input.
- `synth-bench`: Criterion benchmarks for `generate` scaling by bar count, book
  depth and trade rate, plus JSON serialization.
- `GenSpec`/`Regime`/`Microstructure`/`FundingSpec` now reject unknown fields
  (`deny_unknown_fields`) so a typo'd spec is an error, not silently ignored.
- `golden/`: the cross-language golden corpus — five `specs/*.json` (trend,
  range, crash, vol, mixed) and their byte-exact `expected/*.json` `GenOutput`
  fixtures, blessed from `wickra-synth-core::generate`. Every language binding replays
  the specs and must reproduce the expected output byte-for-byte. No `data/`
  directory: the seed is the complete input.
- `bindings/r`: R bindings (`wickrasynth`) over the C ABI hub via `.Call`, with
  an external-pointer handle freed by a finalizer, the header/library provided
  out-of-tree through `WKSYNTH_INC`/`WKSYNTH_LIB`, and a plain-R test script
  covering generate, determinism, stream-vs-batch candle equality and the
  in-band error path.
- `bindings/java`: JVM bindings (`org.wickra.synth.Synth`) over the C ABI hub via
  the Foreign Function & Memory API (FFM/Panama), with an `AutoCloseable` handle
  and JUnit 5 tests covering generate, determinism, stream-vs-batch candle
  equality and the in-band error path.
- `bindings/csharp`: .NET bindings (`Wickra.Synth`) over the C ABI hub via
  `[LibraryImport]` P/Invoke, with a `SafeHandle`, a `DllImportResolver` that
  probes the packaged/dev/CI layouts, and xUnit tests covering generate,
  determinism, stream-vs-batch and the in-band error path.
- `bindings/go`: cgo bindings over the C ABI hub exposing a `Synth` type
  (`New` / `Command` / `Close` / `Version`), with the header vendored under
  `include/` (drift-checked) and the prebuilt library staged per platform under
  `lib/<goos>_<goarch>/`; tests cover generate, determinism, stream-vs-batch and
  the in-band error path.
- `bindings/wasm`: wasm-bindgen bindings exposing a `Synth` class (`command` /
  `version`) plus a module-level `version()` over the same `command_json`
  surface; a direct `default-features = false` core dep keeps the browser build
  byte-identical to native, verified by a wasm-pack golden test.
- `bindings/node`: napi-rs bindings exposing a `Synth` class (`command` /
  `version`) over the same `command_json` surface, with generated `index.js` /
  `index.d.ts`, per-platform npm sub-packages, and node:test
  smoke/completeness/golden tests.
- `bindings/python`: PyO3/maturin bindings (`abi3-py39`) exposing a `Synth`
  class with `command` / `version` over the same `command_json` surface, with
  type stubs, `py.typed`, and smoke/completeness/golden tests.
- `bindings/c`: the no-hidden-allocation C ABI (`cdylib` + `staticlib`) — the hub
  every C-capable language (C, C++, C#, Go, Java, R) links against. Four
  functions (`wickra_synth_{new,command,free,version}`) expose the
  `command_json` surface through a caller-owned length-out buffer protocol; the
  cbindgen header `include/wickra_synth.h` is committed and drift-checked.
- `wickra-synth` (CLI): the reference `wickra-synth-core` consumer. Loads a `GenSpec`
  from a `.json`/`.toml` file or the quick-spec flags, generates the batch or
  streamed output, and prints it as a text summary, JSON (byte-identical to
  `generate`), or CSV (`timestamp,open,high,low,close,volume`, read-back
  verified against the ecosystem CSV reader).
- `wickra-synth-core`: the data-driven generation engine. A serde `GenSpec` (regimes,
  microstructure, optional funding) plus a portable seeded PRNG (SplitMix64 →
  xoshiro256++, all randomness in the core) produce OHLCV candles, order-book
  snapshots, trades and funding. Exposed through `generate` (batch),
  `generate_stream` (event list — same draws, same order), and the `Synth`
  handle's single `command_json` boundary. An optional `validate` feature runs
  the wickra-core indicators over the output as a sanity check.
- Repository scaffolding: Cargo workspace, the `wickra-synth-core` crate stub,
  supply-chain configuration (`deny.toml`, `osv-scanner.toml`, `lychee.toml`),
  lint configuration (`clippy.toml`), `repo-metadata.toml`, governance docs, the
  `.github` tree (issue/PR templates, `setup-rust`, `sync-metadata.py`,
  dependabot), and dual `MIT OR Apache-2.0` licensing.
- `bindings/c/include/wickra_synth.hpp`: an optional header-only C++ hull over
  the C ABI — a move-only RAII `wickra::synth::Synth` that owns the handle and
  runs the two-call length protocol, returning the response unmodified.
- `examples/wasm/gen.mjs`: the WebAssembly example, so all ten reaches have a
  runnable one. The `examples/` table listed nine.
- Golden-corpus parity in every binding. Go, C#, Java, R, WebAssembly and the
  C / C++ examples now replay all of `golden/specs` and assert the response is
  byte-for-byte `golden/expected`. Until now only Python and Node compared
  against the committed corpus; the other six compared one call against a second
  call in the same process, which is true of any pure function and proves
  nothing about parity with the other nine languages. `examples/c` gains
  `golden_test.c` and `golden_test.cpp`, registered as ctest targets, with the
  fixture list derived from the corpus at configure time so a new spec is picked
  up without editing C.

- `scripts/`: five invariant checks nothing in the repository performed.
  `check_version_sync.py` (nineteen version touchpoints across six package
  managers, with exact counts), `check_license_copies.py` (every published
  package carries the texts its SPDX expression names),
  `check_readme_links.py` (a binding README is a registry long description and
  cannot use repository-relative links), `check_binding_surface.py` (every
  binding exposes the whole C ABI, spelled its own way) and
  `check_r_abi_skew.py` (the R wrapper against the ABI its `DESCRIPTION`
  names). Plus `scripts/update-lockfiles.sh`, which regenerates the Cargo, npm
  and hash-pinned Python locks and fetches `uv` only on request, against a
  recorded checksum.
- Five issue templates — detailed bug report, detailed feature request,
  performance regression, documentation, question — and the long-form
  pull-request template, reachable with `?template=detailed.md`.
- `LICENSES/MIT.txt` and `LICENSES/Apache-2.0.txt`, the REUSE-conformant second
  copies, and `docs/README.md`, the signpost that says which pages under
  `docs/` are contracts the tests enforce.
- `bindings/csharp/README.md`, the developer view of that directory (the file
  NuGet renders stays one level down).
- Licence texts beside every published package: `wickra-synth-core`, `wickra-synth`,
  and the Python, Node and WebAssembly bindings. The npm manifests list them in
  `files`; wasm-pack had been reporting their absence on every build.
- `README.md`: `Project layout`, `Building everything from source`, `Testing`
  and `Ecosystem`, a runnable command above the first heading, and a
  Requirements table naming all eight declared floors and the manifest each one
  lives in.
- `docs.rs` metadata (`all-features`, `--cfg docsrs`) on both published crates.
  docs.rs builds with nightly and sets `docsrs`; GitHub CI is stable and never
  does, so without this the published reference omits feature-gated items and
  the nightly-only path is exercised nowhere before the release.

- Seven CI jobs the pipeline was missing: `fuzz-smoke` (all four targets, 30 s
  each, list derived from `cargo fuzz list`), `binding-surface` (the five
  invariant scripts), `semver` (`cargo-semver-checks` on `wickra-synth-core`),
  `examples-smoke` (every example actually run, in all ten reaches),
  `python-wheel-container-smoke` (manylinux and musllinux), a non-blocking
  `links` copy of the weekly lychee run, and `osv-scan`.
- `.github/workflows/actionlint.yml` — workflow correctness and, through the
  bundled shellcheck, the shell inside every `run:` block. zizmor reads the
  workflows for security; nothing read them for whether they work.
- `.github/workflows/codspeed.yml` — instruction counts per pull request. The
  bench crate's `criterion` is now `codspeed-criterion-compat` under that name;
  without the alias the benches run under the CodSpeed runner and report
  nothing.
- `.github/codeql/codeql-config.yml`, and six more languages in the CodeQL
  matrix. Rust was the only one analysed, so three of the four places a memory
  mistake is possible here — the Go binding's `unsafe.Pointer`, the R glue's
  external-pointer finalizer, the hand-written C++ hull — were unscanned.
- Dependabot entries for the fuzz crate (a detached workspace the root `cargo`
  entry never reached) and the Go example module.

- A `gate` job in `release.yml`. Everything that builds or publishes hangs off
  it, and it refuses two things: a run that is not a `v*` tag push (a
  `workflow_dispatch` from any branch would otherwise publish that branch to six
  registries) and a tag whose name disagrees with the workspace version.
- Provenance attestations for the NuGet package, the Maven jar and the C ABI
  tarballs. Only crates, wheels and the sdist were covered, and the C ABI is the
  binary six of the ten reaches load at run time.
- A `release` profile in `bindings/java/pom.xml` — sources jar, javadoc jar,
  GPG signing and the Central publishing plugin with `waitUntil=published`, so a
  green job means published rather than accepted — plus the `<scm>` and
  `<developers>` blocks Central validates for.

- `examples/c/streaming_test.c` — the C ABI had a golden test and no
  streaming one, so a divergence between `generate` and `generate_stream` would
  have left every fixture passing while a consumer reading the stream saw a
  different market.
- `bindings/r/golden_test.R`, run by CI from the repository root and kept out of
  the tarball. A shipped R test must not reason about the repository it came
  from, and the corpus check did.
- The release gate now requires CI to be green on the tagged commit, waiting up
  to twenty minutes on undecided checks rather than reading a still-running one
  as a failure.
- `npm pack --dry-run` verifies the packed tarball carries the native addon and
  the licence texts that `files` promises.

- `docs/PROTOCOL.md` — the `command_json` boundary written down: the four
  commands, their request and response envelopes, spec resolution, the per-bar
  event order, and how a consumer detects failure (a successful `generate` has
  no `ok` field, because the response is the data). It existed only in a `match`
  arm, which made the Rust source the specification for the other nine
  languages.
- `docs/GENSPEC.md` now lists all fourteen validation rules with their messages,
  and says which sizes are deliberately unbounded and why. One was documented.
- `GenSpec::validate` is public. The validation rules are the input contract,
  and a caller building a spec in code had no way to ask.
- `bindings/r/man/` — four `.Rd` pages, and a `R CMD check` job in CI. The
  package exported three functions with no documentation at all, and nothing ran
  the check that says so; `R CMD INSTALL` compiles and loads but does not check,
  and r-universe runs the check. It reports `Status: OK`.
- `fuzz/README.md`, `fuzz/.gitignore`, and a committed `fuzz/Cargo.lock`. A
  detached workspace with an ignored lockfile resolves differently on every
  machine, and the `/fuzz` Dependabot entry had nothing to update.
- Coverage measures `wickra-synth` (the CLI) alongside the core. It is
  hand-written product code and the tool `golden/README.md` blesses the corpus
  with; the blueprint's exclusion is for generated binding glue.
- C++ joins `scripts/check_binding_surface.py`. It is the tenth reach, travels
  inside the C binding as a header-only hull, and was checked by nothing but
  compilation.

### Changed

- Nine GitHub Actions move to the family's current pins, including
  `github/codeql-action` v4.37.3 — v4.37.9 and `actions/setup-java` v5.6.0 —
  v6.0.0.
- `SECURITY.md`'s scope is accurate. It claimed unbounded allocation from a
  hostile `GenSpec` as a vulnerability; `bars` and `book_depth` are the caller's
  own sizes and generating a billion bars allocates a billion bars. What is in
  scope is a spec that passes validation and then panics, wraps, or diverges
  between bindings.

- `bindings/node/src/lib.rs` joins the CodeQL exclusions: napi-derive expands
  each `#[napi]` into FFI glue and CodeQL attributes it back to the macro's
  source span, one false `access-invalid-pointer` per exported class.
- The pinned `uv` download moves to 0.12.10 with its published checksums.
- `osv-scanner.toml` records GHSA-6w46-j5rx-g56g (pytest tmpdir handling) with
  the assessment: the fix needs pytest 9, pytest 9 needs Python 3.10, and the
  matrix covers 3.9 because that is the floor the abi3 wheel declares.

- Every workflow job has a `timeout-minutes`. Nineteen had none and inherited
  GitHub's six-hour default, so a job wedged on a hung download held a runner
  for six hours while the pull request read as merely slow.
- The Python CI job installs the hash-pinned
  `.github/requirements/ci-dev.txt` instead of `pip install maturin pytest`. The
  lock existed for the OpenSSF pinned-dependencies check and nothing installed
  it, so the pinning proved nothing.

- The R binding builds without our CI environment. It linked against a header
  and library handed to it through `WKSYNTH_INC` / `WKSYNTH_LIB`, which only our
  own R job sets — so r-universe, which runs `R CMD INSTALL` with no such
  variables, could never have produced a binary. `configure` and `configure.win`
  now download the `wickra-synth-c-<triple>.tar.gz` release asset named by
  `DESCRIPTION: Version` and bundle it beside the package object, with an rpath
  on Unix. `WKSYNTH_INC` / `WKSYNTH_LIB` remain the developer override.
  `DESCRIPTION` gains `Depends: R (>= 4.1)`.
- `bindings/node/package.json` stops listing `npm` in `files`. That directory
  holds the six per-platform manifests npm installs from the registry; shipping
  them inside the main tarball as well served nothing.
- `wickra-core` / `wickra-data` move from `0.9` to `1.0`, the published line.

### Removed

- The `parallel` feature and the rayon dependency. `wickra-synth-core` declared
  `default = ["parallel"]` and pulled in rayon, but no code path ever used it:
  generation is sequential by construction — one PRNG stream, one fixed draw
  order — so bar N cannot be produced before bar N-1. The feature compiled rayon
  into every default build, and the bench crate documented a "parallel engine"
  and a "single-threaded path" that were the same code. `wickra-synth-core` now
  declares no default features; `validate` is unchanged.
- The unused `rust_decimal` workspace dependency. Prices and quantities are
  `f64` rounded through `round_to`; nothing in the workspace used the crate.

### Fixed

- `release.yml` waited for six of its nine publishers before creating the
  GitHub release, so a failed NuGet, Maven or Go-mirror job stopped exactly one
  registry while the other five shipped and the release went out
  half-published.
- `java-publish` deployed to Maven Central and kept nothing, so the release page
  listed a wheel, a crate, a `.node` and a `.nupkg`, and no jar.
- `go-mirror` copied the Go tests into the published module. They read
  `../../golden`, a path that exists in this repository and nowhere in the
  module a consumer downloads, so `go test ./...` against `wickra-synth-go` fails
  on something that was never going to be there. It also never compiled the
  assembled tree, although the step rewrites the module path in every file with
  `sed`.
- The npm platform packages are assembled at publish time and their manifests
  list `LICENSE-MIT` and `LICENSE-APACHE` in `files`, but nothing staged the
  texts into those directories, so npm would have packed neither.
- `mvn -Prelease deploy` matched no profile: Maven warns and deploys a bare jar
  with no sources, no javadoc, no signatures and no publishing plugin, all four
  of which Central rejects. The pom also declared one `<license>` naming the
  SPDX expression instead of the two licences.
- `examples/go/go.mod` required `.../bindings/go v0.0.0` with no `replace`
  directive — a version no module proxy can resolve, for a module that lives
  in this repository. `go build .` failed with "missing go.sum entry" and
  always had; `examples/README.md` listed it as `go run .` and nothing ran it.
- `.github/requirements/ci-dev.txt` was compiled against Python 3.12 and pinned
  pytest 9, which cannot be installed on the 3.9 row of the matrix.
  Recompiled against 3.9, the oldest interpreter, so one lock covers every row.
- Three action pins carried a version comment that disagreed with the SHA, and
  Dependabot acts on the comment: `Swatinem/rust-cache` was pinned to an
  untagged commit labelled `# v2`, `actions/setup-node` was labelled `v6.4.0` on
  three lines and `v7.0.0` on the same SHA elsewhere, and
  `lycheeverse/lychee-action` was labelled `# v2` for a v2.9.0 commit.
- Three workflow headers described bindings that had long since landed as still
  to come, each citing `P-FS-3` — a phase id belonging to a different
  repository — and `release.yml` described this project's Python binding as
  "pure canonicalization + hashing", which is a different project entirely.
- The first recipe in `docs/Cookbook.md` passed `--regime`, which the CLI does
  not accept — the flag is `--kind`. The documented command exited with
  `unexpected argument`.
- The ecosystem paragraph in `README.md` was pasted twice, the second copy
  truncated to a sentence fragment.
- `BENCHMARKS.md` reported generation times three to five times slower than the
  bench measures. The table is re-measured, and now names the machine.
- Four binding READMEs linked their licences relatively (`../../LICENSE-MIT`).
  Those files are rendered by PyPI, npm, NuGet, pkg.go.dev and r-universe with
  no repository around them, so the links were broken on every page a consumer
  reads.
- `SECURITY.md`'s supported-versions table said `0.1.x` where every other
  version touchpoint says `0.1.0`, so a bump would have left it behind
  silently.

[Unreleased]: https://github.com/wickra-lib/wickra-synth/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-synth/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-synth/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-synth/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-synth/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-synth/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/wickra-lib/wickra-synth/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-synth/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-synth/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-synth/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-synth/releases/tag/v0.1.0
