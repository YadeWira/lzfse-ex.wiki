# Source layout

| Path | What it is |
|---|---|
| `src/lzfse.h` | Public API, version macros |
| `src/lzfse_tunables.h` | Encoder configuration (`HASH_BITS`, `HASH_WIDTH`, `GOOD_MATCH`, `LZVN_THRESHOLD`) |
| `src/lzfse_internal.h` | Internal types and streaming state machine |
| `src/lzfse_encode.c` | Encoder entry point (`lzfse_encode_buffer`) |
| `src/lzfse_encode_base.c` | Encoder internals, blocked path |
| `src/lzfse_encode_tables.h` | Encoder tables |
| `src/lzfse_decode.c` | Decoder entry point and status API |
| `src/lzfse_decode_base.c` | Decoder internals, block dispatch |
| `src/lzfse_fse.h`, `src/lzfse_fse.c` | Finite State Entropy coder |
| `src/lzvn_encode_base.h`, `.c` | LZVN encoder |
| `src/lzvn_decode_base.h`, `.c` | LZVN decoder |
| `src/lzfse_main.c` | Command line tool |
| `tests/api-tests.c` | Buffer-to-buffer API tests |
| `tests/cli-tests.cmake` | Command line behaviour tests |
| `tests/round-trip.cmake` | Compress/decompress each source file |
| `tests/codec_check/` | zpaq-std's damaged-input harness (MIT) |
| `scripts/ci-matrix.sh` | Build and test every available target |
| `scripts/test-large-inputs.sh` | Regression for inputs over 2 GiB |
| `Makefile` | Plain make build |
| `CMakeLists.txt` | CMake build, install and CTest registration |
| `lzfse.xcodeproj` | Xcode project (macOS) |
| `.github/workflows/ci.yml` | CI matrix |
