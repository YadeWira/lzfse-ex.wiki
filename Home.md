# lzfse-ex

`lzfse-ex` is a fork of Apple's [LZFSE](https://github.com/lzfse/lzfse)
reference implementation, focused on portable, robust builds and on keeping
the on-disk format and the public API compatible with upstream.

It provides LZFSE compression (and the LZVN block format used internally by
LZFSE) as a small C99 library plus a command line tool.

## Supported platforms

| System  | Architectures                          | Toolchains                    |
|---------|----------------------------------------|-------------------------------|
| Linux   | x86, x86-64, ARM64                     | GCC, Clang                    |
| Windows | x86 (Windows XP SP3 or later), x86-64 (Windows 7 or later) | MSVC, MinGW-w64 |
| macOS   | x86-64, ARM64                          | Apple Clang                   |

## Quick start

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Command line tool:

```sh
build/lzfse -encode -i input.bin -o input.bin.lzfse
build/lzfse -decode -i input.bin.lzfse -o output.bin
```

Library API:

```c
#include "lzfse.h"

size_t bound = src_size + 12;
uint8_t *dst = malloc(bound);
size_t n = lzfse_encode_buffer(dst, bound, src, src_size, NULL);
/* n is 0 on failure, otherwise the compressed size */
```

## Pages

- [Building](Building) — per-platform builds, cross compilation, tests
- [API](API) — public functions, scratch buffers, version macros
- [Format and compatibility](Format-and-compatibility) — block types,
  byte-for-byte compatibility with Apple's encoder, limits
- [Testing](Testing) — unit tests, `codec_check`, sanitizers, large inputs
- [Performance](Performance) — measured ratio and speed, and what did not help
- [Releases](Releases) — version history and what changed

## Status

The current stable release is **1.0.4**. Version 1.0.3 is integrated as the
LZFSE codec of [zpaq-std 1.6.0](https://github.com/YadeWira/zpaq-std/releases/tag/v1.6.0)
(its `-ma:lzfse` output is byte-for-byte identical to Apple's encoder).
Windows XP SP3 x86 is tested by hand; Linux ARM 32-bit is not supported.
Only little-endian targets are supported. It has been validated by zpaq-std's
`codec_check` (23,000+ damaged blocks under ASan/UBSan, no failures) and its
encoder output is byte-for-byte identical to Apple's for inputs below 64 MiB.

Licensed under the BSD 3-clause license, same as upstream.
