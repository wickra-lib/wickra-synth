# Wickra Synth — C / C++ examples

Five programs against the wickra-synth C library: `gen.c` and `gen.cpp` generate the seed-42 spec of the other examples from C and from C++, and `golden_test.c`, `golden_test.cpp` and `streaming_test.c` are the `ctest` cases of the C ABI job. All of them call [`wickra_synth.h`](../../bindings/c/include/wickra_synth.h) except `golden_test.cpp`, which goes through [`wickra_synth.hpp`](../../bindings/c/include/wickra_synth.hpp), the C++ class that owns the handle and can only be moved.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-synth-c --release
```

`target/release/` then holds `libwickra_synth.so` on Linux, `libwickra_synth.dylib` on macOS, or on Windows (MSVC) `wickra_synth.dll` with its import library `wickra_synth.dll.lib`, each next to a static `libwickra_synth.a` / `wickra_synth.lib`.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/gen.c -I bindings/c/include -L target/release -lwickra_synth -lm -o gen
LD_LIBRARY_PATH=target/release ./gen        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/gen.c -I bindings/c/include target/release/wickra_synth.dll -lm -o gen.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `gen.c` | Builds the generator with `wickra_synth_new`, asks `wickra_synth_command` for the length of the `generate` answer, reads it into a `malloc`ed buffer and prints it. |
| `gen.cpp` | The same `generate` call from C++, reading the answer into a `std::vector<char>`. |
| `golden_test.c` / `golden_test.cpp` | Replay every spec in `golden/specs` and compare each answer byte for byte with `golden/expected`. |
| `streaming_test.c` | Checks that the events of `generate_stream` carry the same market as one `generate` call for the same spec. |

## Usage shape

`wickra_synth_new` → any number of `wickra_synth_command` pairs → `wickra_synth_free`, once. A pair is measure-then-write; the handle holds the measured answer until the write, so a `set_spec` is applied once even though it is asked for twice. The return codes are listed in [`bindings/c/README.md`](../../bindings/c/README.md).
