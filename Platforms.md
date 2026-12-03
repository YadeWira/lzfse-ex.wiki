# Platforms

| System | Architecture | Status | Tested by |
|---|---|---|---|
| Linux | x86-64 | Supported | CI (`ubuntu-24.04`) |
| Linux | x86 | Supported | CI (`-m32`, multilib) |
| Linux | ARM64 | Supported | CI (cross + `qemu-aarch64`) |
| Windows | x86-64 | Supported (Windows 7+) | CI (MSVC and MinGW + Wine) |
| Windows | x86 | Supported (Windows XP SP3+) | CI (MSVC x86); MinGW x86 via `ci-matrix.sh` |
| Windows XP SP3 | x86 | Supported, extra | By hand on an XP SP3 VM |
| macOS | Apple Silicon | Supported | CI (`macos-15`) |
| macOS | Intel | Supported | CI (`macos-15-intel`) |
| Linux | ARM 32-bit | **Not supported** | Dropped in 1.0.4 |
| Any | big-endian | **Not supported** | Refused at compile time |

Windows x86 is built with MSVC and MinGW-w64; the XP SP3 binaries pass the
test suite, `codec_check` and round trips up to 10 MB on a real XP machine.
GitHub has no XP runners, so that check is manual.

Only little-endian targets are supported: the LZFSE format is little-endian
and no byte-swapping path exists (upstream issue #23). A big-endian build
fails at compile time instead of producing streams that cannot be decoded.

## What the CI runs

`.github/workflows/ci.yml` has ten jobs:

- Linux x86-64, x86 (multilib) and ARM64 (qemu-user), each building with
  CMake and running `ctest`;
- a Linux job with `LZFSE_FAST_ENCODE=ON`;
- MinGW-w64 x86-64 cross build, tests run under Wine;
- MSVC x86-64 and x86 on `windows-2022`;
- macOS on Apple Silicon (`macos-15`) and Intel (`macos-15-intel`);
- a sanitizer job (AddressSanitizer + UndefinedBehaviorSanitizer).

The sanitizer configuration is described in [Testing](Testing). The Windows
builds are run natively on `windows-2022`; the MinGW job cross-compiles on
Linux and runs the tests under Wine.
