# Wickra Synth WASM examples

[`gen.mjs`](gen.mjs) runs the [WebAssembly binding](../../bindings/wasm) under Node rather than in a page: it `require`s the `--target nodejs` build from `bindings/wasm/pkg/wickra_synth_wasm.js`, generates the seed-42 spec of the other examples (with its 8-bar funding cycle) and prints the version and the first three candles — the same lines the Rust, Python and C examples print.

## Run

From the repository root, as the CI `examples` job does:

```bash
(cd bindings/wasm && wasm-pack build --target nodejs)
node examples/wasm/gen.mjs
```

Without the package built first, the script stops with a message that names the `wasm-pack` command.

For a page instead of Node, build `--target web` and load the module with `await init()` before `new Synth(spec)`, as the [binding README](../../bindings/wasm/README.md) shows; this directory has no browser demo.

## See also

- [`examples/README.md`](../README.md) — the seed-42 example in the other nine languages.
