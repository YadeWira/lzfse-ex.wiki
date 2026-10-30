# Performance

Measurements of the encoder and decoder on a Linux x86-64 host (GCC 14,
`-O3 -DNDEBUG`, no `-march=native`), using the buffer API directly
(`lzfse_encode_buffer` / `lzfse_decode_buffer`). Ratio is compressed size
divided by original size, lower is better; times are wall-clock, best of
several runs on a pinned core.

## Datasets

| Set | Size | Contents |
|---|---|---|
| mixed | 52 MB | 68 files from a file-format corpus: text, images, audio, executables, documents |
| text | 1.7 MB | the text files of the mixed set |
| log | 40 MB | repeated log lines (`2026-10-30 ... INFO request ...`) |
| zeros | 40 MB | zero bytes |

## Results

| Variant | Set | Ratio | Encode | Decode |
|---|---|---|---|---|
| default | mixed | 79.60% | 70 MB/s | ~500 MB/s |
| default | text | 19.54% | 75 MB/s | — |
| default | log | 5.33% | 137 MB/s | 1250 MB/s |
| default | zeros | 24.8 KB | 19 MB/s | 590 MB/s |
| **fast** | mixed | 79.78% | ~100 MB/s | ~500 MB/s |
| **fast** | text | 20.00% | 102 MB/s | — |
| **fast** | log | 5.20% | 196 MB/s | 1250 MB/s |
| **fast** | zeros | 29.4 KB | 129 MB/s | 590 MB/s |

`fast` is `-DLZFSE_FAST_ENCODE=ON` (hash width 2 and no match scan past the
maximum encodable length of 2359 bytes). It changes the encoded bytes but not
the format: streams made by either build decode with the other, with Apple's
LZFSE and with zpaq-std's ZPAQL decoder (verified in both directions). The
default build is byte-identical to Apple's encoder.

## What was tried and did not help

| Change | Effect |
|---|---|
| `HASH_BITS` 15 | ratio −0.05% on mixed, but encode −6%; worse on the repetitive set |
| `HASH_WIDTH` 8 | ratio −0.15% on mixed, encode −37%; worse on the repetitive set |
| `GOOD_MATCH` 64 | ratio ~0%, encode +3–7% (mixed measured, unchanged on text) |
| 16-byte match copies in the decoder | within measurement noise (~1%), not adopted |
| LTO, PGO | within noise |

The compression ratio is essentially at its practical limit for this parser:
the remaining wins are in speed, and they cost a small amount of ratio. Larger
ratio gains would need a different parser (for example an optimal parse), which
is format-compatible but a much larger change.

## Reproducing

The numbers above come from a small harness that links the library and times
`lzfse_encode_buffer` / `lzfse_decode_buffer` on each file, verifying every
roundtrip and keeping the best of N runs. To compare a local change, build the
same harness against both source trees and run it on the same files; ratios are
deterministic, speeds vary with the CPU, its frequency scaling and the load.
