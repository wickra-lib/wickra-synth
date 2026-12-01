# Wickra Synth examples — Java

`Gen.java` opens a `Synth` from the [Java binding](../../bindings/java) in a try-with-resources block, runs `generate` on the seed-42 spec and prints the version and the JSON answer. It loads the C library from `-Dnative.lib.dir`; the CI `examples` job points that at the **debug** build, so build that one:

```bash
cargo build -p wickra-synth-c
```

## Run

From the repository root, as the job runs it (JDK 22 or newer):

```bash
mvn -B -q -f bindings/java package -DskipTests
javac -cp bindings/java/target/classes examples/java/Gen.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED -Dnative.lib.dir=target/debug \
  -cp "bindings/java/target/classes:examples/java/out" Gen
```

`-Dnative.lib.dir=target/release` works just as well after a `--release` build.

## The examples

| Example | What it does |
|---------|--------------|
| `Gen.java` | `new Synth(SPEC)`, `synth.command("{\"cmd\":\"generate\"}")`, then `Synth.version()` and the answer printed. |
