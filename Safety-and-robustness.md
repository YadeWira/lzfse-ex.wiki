# Safety and robustness

## Damaged input

The decoder is written to reject damaged streams without reading or writing
outside the caller's buffers and without hanging:

- `codec_check` (from zpaq-std) runs each block through several hundred
  damaged copies — flipped bits, overwritten bytes, truncations, damaged
  headers — on buffers allocated at their exact size.
- AddressSanitizer and UndefinedBehaviorSanitizer run the whole suite in a
  dedicated Linux CI job on every push.
- 3,700 random, mutated and truncated inputs pass under ASan+UBSan with no
  findings.

`lzfse_decode_buffer_with_status()` tells invalid input
(`LZFSE_DECODE_STATUS_ERROR`) from truncated input
(`LZFSE_DECODE_STATUS_SRC_EMPTY`) and from a destination buffer that is too
small (`LZFSE_DECODE_STATUS_DST_FULL`).

## File safety in the command line tool

- Writing over the input file is refused, including through a symbolic link or
  a hard link. The check compares device and inode (file ID on Windows).
- Output is written to a temporary file in the destination directory, synced
  and renamed into place, so an interrupted run never leaves a truncated file
  under the final name.
- A failed decode writes nothing.

The tests in `tests/cli-tests.cmake` cover these cases.

## What it does not do

- **No integrity check.** The LZFSE format has no checksum and no stored size.
  Silent corruption cannot be detected; store a hash next to the file if you
  need integrity.
- **No authentication.** The format says nothing about who produced a stream.
- **No repair.** A damaged stream is rejected, not rebuilt.
- **No streaming.** The library is buffer-to-buffer and the command line tool
  reads the whole input into memory.

## Reporting a bug

Open an issue at <https://github.com/YadeWira/lzfse-ex/issues> with the
version (the release tag or `LZFSE_VERSION_STRING`), the platform and
compiler, and the smallest input that reproduces the problem. For a crash or a memory error, a build with
`-DENABLE_SANITIZER=address,undefined` and the sanitizer output help a lot.
