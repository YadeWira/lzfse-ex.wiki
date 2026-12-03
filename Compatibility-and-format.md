# Compatibility and format

`lzfse-ex` reads and writes the same bitstream as Apple's LZFSE, and the
public API is source- and binary-compatible with upstream for the existing
functions.

**Every stream any version of this line wrote still decodes**, and so does
every stream Apple's encoder wrote. There has been no format change.

## Block types

An LZFSE stream is a sequence of blocks. Each block starts with a 4-byte
magic:

| Magic  | Block |
|--------|-------|
| `bvx1` | LZFSE-compressed block, header version 1 |
| `bvx2` | LZFSE-compressed block, header version 2 |
| `bvxn` | LZVN-compressed block |
| `bvx-` | Uncompressed block (8-byte header) |
| `bvx$` | End of stream |

The format stores multi-byte fields in little-endian order. **Only
little-endian targets are supported** (x86, x86-64, ARM, ARM64, macOS); the
encoder and decoder would need byte swapping on a big-endian target, which is
not implemented (upstream issue #23). A big-endian build fails at compile
time instead of producing streams that cannot be decoded.

## Encoder compatibility

- For inputs **below 64 MiB**, the encoder takes the same code path as
  upstream and produces **byte-for-byte identical output** for the same input.
- For inputs **of 64 MiB or more**, `lzfse-ex` encodes in 256 KiB blocks and
  translates the encoder state between them. This is upstream's own blocked
  path, which upstream only enabled at 4 GiB; it fixes the 32-bit offset
  overflow that degraded compression between 2 GiB and 4 GiB (upstream issue
  #64). The **format is unchanged**: the output uses the same block types and
  decodes with any LZFSE decoder, including zpaq-std's `ZPAQLZFSE` and zpaq
  7.15. Only the sequence of blocks differs.
- No new magic values, block types or field layouts were introduced.

Applications that need byte-identical output to Apple should keep their input
blocks below 64 MiB, which is the usual case for archive formats that split
data into blocks anyway.

## Decoder compatibility

- Streams produced by Apple's encoder decode to the same bytes as before.
- 1.0.1 fixed undefined behavior in overlapping match copies; 1.0.2 fixed an
  8-byte over-read in the FSE input stream on damaged data. Neither changes
  the decoded output for valid streams.
- The decoder uses `memcpy`-based load/store helpers rather than type-punned
  or unaligned accesses, so it is safe on strict-alignment targets (including
  WASM).
- Damaged input is rejected with an error status; the decoder does not read or
  write outside the caller's buffers and does not hang.

## Limits

- Match distance is limited by the format to 262,139 bytes; match lengths are
  split at 2,359 bytes per symbol.
- The library is buffer-to-buffer: the whole input and output live in memory.
  The command line tool reads the entire file into RAM (and the encoder needs
  at most `input + 12` bytes of output buffer).
- The encoder block size is 256 KiB, and the blocked path is used from 64 MiB
  of input; this keeps internal 32-bit offsets in range.

## No integrity field

The LZFSE format has no checksum and does not store the original size. A
damaged stream can fail to decode, or decode silently to the wrong bytes; the
codec cannot tell. Store a hash next to the file if you need integrity.
