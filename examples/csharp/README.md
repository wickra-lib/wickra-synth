# Wickra Synth examples — C#

`Gen/Program.cs` generates the seed-42 spec through the [C# binding](../../bindings/csharp), walks the `candles` array with `System.Text.Json` and prints three candles as raw JSON. The project references the binding, and `DllResolver` finds the C library in the Cargo `target/` tree, so it has to be built first:

```bash
cargo build -p wickra-synth-c --release
```

## Run

From the repository root, the command of the CI `examples` job:

```bash
dotnet run --project examples/csharp/Gen -c Release
```

## The examples

| Example | What it does |
|---------|--------------|
| `Gen/Program.cs` | `using var synth = new Synth(spec)`, one `generate` command, the version and three candles printed. |
