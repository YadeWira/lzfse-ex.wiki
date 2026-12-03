# Releases

All releases: <https://github.com/YadeWira/lzfse-ex/releases>

The current release is **1.0.4** (2026-10-30).

| Tag | Commit | Highlights |
|-----|--------|------------|
| [v1.0.4](https://github.com/YadeWira/lzfse-ex/releases/tag/v1.0.4) | `3459927` | CLI: `-v` no longer prints `inf`/`nan`. Decoder: distance check with integer offsets. Build: big-endian compile-time error. Optional `LZFSE_FAST_ENCODE` preset. Windows XP SP3 x86 tested; Linux ARM 32-bit dropped. |
| [v1.0.3](https://github.com/YadeWira/lzfse-ex/releases/tag/v1.0.3) | `9588765` | Encoder: avoid negative shift exponent in `fse_init_encoder_table` when `k == 0` (UBSan). Tests: fix `codec_check` link on macOS without ASan. |
| [v1.0.2](https://github.com/YadeWira/lzfse-ex/releases/tag/v1.0.2) | `9d9c71c` | Decoder: fix an 8-byte over-read in the FSE input stream on damaged data (inherited from Apple). Bundle `codec_check` as a CTest. |
| [v1.0.1](https://github.com/YadeWira/lzfse-ex/releases/tag/v1.0.1) | `5799ebe` | Decoder: avoid unsigned pointer underflow in short-distance match copies (UBSan). Add `LZFSE_EX_VERSION_STRING`. CMake 3.5 / CMake 4 compatibility. |
| [v1.0.0](https://github.com/YadeWira/lzfse-ex/releases/tag/v1.0.0) | `72e04ef` | First `lzfse-ex` release: empty/corrupt input crashes fixed, decode status API, >2 GiB encoder fix, 64-bit file offsets, tests and CI matrix, SONAME. |

Each release has an `lzfse-ex-<version>-embed.tar.gz` asset with only the
`.c`/`.h` files of the codec (no CLI, no tests) for vendoring into another
project.

## Versioning

- Versions follow `MAJOR.MINOR.PATCH`; the public API is additive.
- The shared library keeps SONAME `liblzfse.so.1` (`VERSION 1.x.y`,
  `SOVERSION 1`); the macOS dylib uses the matching compatibility version.
- The version is available at compile time through `LZFSE_VERSION_*` and
  `LZFSE_EX_VERSION_STRING` in `lzfse.h`.

## Relationship to upstream

`lzfse-ex` started from `lzfse-1.0` (<https://github.com/lzfse/lzfse>) and
keeps upstream's BSD 3-clause license, format and API. Bug reports and fixes
that are not fork-specific are worth sending upstream as well.
