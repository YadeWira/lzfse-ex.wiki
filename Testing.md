# Testing

## CTest

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

The suite has 18 tests:

| Test | What it checks |
|------|----------------|
| `api` | `tests/api-tests.c`: sizes from 0 B to 300 KB, exact-size destinations, one-byte-short destinations, truncated streams, garbage input, encode into a too-small buffer |
| `cli` | `tests/cli-tests.cmake`: empty file (encode/decode), empty file as decode input, garbage input, roundtrip, output = input refused (also through a symlink), a failed run leaves an existing output intact, no temporary files left behind, replaced output decodes back, with timeouts to catch hangs |
| `codec_check` | zpaq-std's harness on repository files (see below) |
| `roundtrip/*` | compress/decompress each file in `src/` and compare |

## codec_check

[`tests/codec_check/`](https://github.com/YadeWira/lzfse-ex/tree/master/tests/codec_check)
contains zpaq-std's pre-bundling harness (MIT license), which uses buffers
allocated at their exact size. For every block it checks:

- round trip from exact-size buffers;
- determinism (two compressions into differently pre-filled buffers);
- output caps one byte smaller than the result;
- a few hundred **damaged** copies (flipped bits, overwritten bytes,
  truncation, damaged headers), looking for memory errors and hangs.

Run it by hand on any files:

```sh
build/lzfse_codec_check file1 file2 ...
```

With the sanitizers enabled the memory checks are active. This harness found
the 8-byte over-read in `fse_in_checked_flush64()` fixed in 1.0.2, which
random mutation testing did not reach, and the encoder shift UB fixed in
1.0.3.

## Sanitizers

```sh
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug \
  -DENABLE_SANITIZER=address,undefined -DCMAKE_C_COMPILER=clang
cmake --build build-asan --parallel
ctest --test-dir build-asan --output-on-failure
```

This is the configuration used to validate damaged-input handling. The
current code passes 3,700 random/mutated/truncated inputs under ASan+UBSan
with no findings, in addition to `codec_check`.

## Large inputs

```sh
SIZE_MB=3072 ./scripts/test-large-inputs.sh build/bin/lzfse
```

Generates a file larger than 2 GiB (3 GiB by default), compresses,
decompresses and compares it. This is the regression test for the 32-bit
offset overflow fixed in 1.0.0. Requires `python3` and about 3x the size in
free disk space.

## All targets

```sh
./scripts/ci-matrix.sh
```

Builds and tests every target available on a Linux host: x86, x86-64, ARM64
(qemu-user), Windows x86/x64 (MinGW-w64 + Wine) and the sanitizer build. See
[Building](Building).

Windows XP SP3 x86 is tested by hand (GitHub has no XP runners): the x86
binaries are copied to an XP VM and the CLI tests, API tests and `codec_check`
are run there.

The GitHub Actions workflow runs the same matrix on Linux, Windows (MSVC and
MinGW), macOS (Intel and Apple Silicon) and a sanitizer job.
