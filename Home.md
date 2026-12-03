# lzfse-ex

`lzfse-ex` is a maintained line of Apple's [LZFSE](https://github.com/lzfse/lzfse)
reference codec: the same LZFSE format and C API, with portable builds, a
hardened decoder and a command line tool that cannot destroy its input. It is
lossless and has no external dependencies.

| Case | Compressed size | Encode |
|---|---|---|
| Mixed corpus, 52.1 MB | 79.66% | 57.7 MB/s |
| Repeated log lines, 40 MB | 5.33% | 116.4 MB/s |
| Zeros, 40 MB | 24,835 B | 9.7 MB/s |

Numbers: version 1.0.4, Intel Xeon E5-2697A v4, Linux x86-64, single thread,
end-to-end with the command line tool. Method: [Benchmarks](Benchmarks).

## What it guarantees

- **Every stream any version wrote still decodes**, and so does every stream
  Apple's encoder wrote. The format and the API are upstream's.
- **Default output is byte-identical to Apple's** below 64 MiB. Above that the
  encoder uses 256 KiB blocks (same format, different bytes) to keep 32-bit
  offsets in range.
- **Damaged input is rejected, not trusted.** The decoder returns an error
  status instead of reading out of bounds, and the command line tool leaves no
  partial output file.

## Quick start

```sh
lzfse -encode -i file -o file.lzfse
lzfse -decode -i file.lzfse -o file
```

Build from source with `make` or CMake; see [Installing](Installing).

## Pages

- [Installing](Installing) — build requirements, per-platform commands, release archive
- [Using lzfse-ex](Using-lzfse-ex) — every flag, pipes, exit codes, file safety
- [Compatibility and format](Compatibility-and-format) — block types, byte-identical output, limits
- [Benchmarks](Benchmarks) — measured ratio and speed, and what did not help
- [Safety and robustness](Safety-and-robustness) — fuzzing, sanitizers, damaged input, what it does not do
- [Library API](Library-API) — functions, scratch buffers, status codes, version macros
- [Platforms](Platforms) — supported systems, architectures and what CI runs
- [Building](Building) — native and cross builds, Windows, build options
- [Testing](Testing) — unit tests, `codec_check`, sanitizers, large inputs
- [Source layout](Source-layout) — what each file does
- [Releases](Releases) — version history and what changed
- [FAQ](FAQ) — frequent questions and where to report a bug

## The c-ex family

`lzfse-ex` follows the c-ex standard for README, wiki and command line
contract, shared with bcm-ex, heatshrink-ex, lizard-ex, lz5-ex, lzham-ex,
ultra-fast-lzma2 and FreeArc-ex.

## Downstream

[zpaq-std](https://github.com/YadeWira/zpaq-std) 1.6.0 and later bundle
`lzfse-ex` 1.0.3 as their LZFSE codec. Python bindings:
[dimkr/pylzfse](https://github.com/dimkr/pylzfse).

Licensed under the BSD 3-clause license, same as upstream.
