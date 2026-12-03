# Benchmarks

All numbers below were measured with the command line tool of lzfse-ex 1.0.4
on 2026-12-02: Intel Xeon E5-2697A v4 @ 2.60 GHz, Linux x86-64, single thread,
CMake Release build, warm cache, best of three runs. Ratio is compressed size
divided by original size; speeds are end-to-end and include reading and
writing the file.

## Datasets

| Set | Size | Contents |
|---|---|---|
| mixed | 52.1 MB | 68 files from a file-format corpus: text, images, audio, executables, documents |
| log | 40 MB | repeated log lines |
| zeros | 40 MB | zero bytes |

## Results

| Variant | Set | Ratio | Encode | Decode |
|---|---|---|---|---|
| default | mixed | 79.66% | 57.7 MB/s | 195.3 MB/s |
| default | log | 5.33% | 116.4 MB/s | 352.7 MB/s |
| default | zeros | 24,835 B | 9.7 MB/s | 184.0 MB/s |
| **fast** | mixed | 79.84% | 83.8 MB/s | 195.3 MB/s |
| **fast** | log | 5.20% | 169.4 MB/s | 352.7 MB/s |
| **fast** | zeros | 29,444 B | 114.1 MB/s | 184.0 MB/s |

`fast` is `-DLZFSE_FAST_ENCODE=ON` (hash width 2 and no match scan past the
maximum encodable length of 2359 bytes). It changes the encoded bytes but not
the format: streams made by either build decode with the other, with Apple's
LZFSE and with zpaq-std's ZPAQL decoder. The default build is byte-identical
to Apple's encoder below 64 MiB. Decoding speed does not depend on the preset.

## What was tried and did not help

Measured with the library API on the same host and datasets:

| Change | Effect |
|---|---|
| `HASH_BITS` 15 | ratio −0.05% on mixed, but encode −6%; worse on the repetitive set |
| `HASH_WIDTH` 8 | ratio −0.15% on mixed, encode −37%; worse on the repetitive set |
| `GOOD_MATCH` 64 | ratio ~0%, encode +3–7% (mixed measured, unchanged on text) |
| 16-byte match copies in the decoder | within measurement noise (~1%), not adopted |
| LTO, PGO | within noise |

The compression ratio is essentially at its practical limit for this parser:
the remaining wins are in speed, and they cost a small amount of ratio. Larger
gains would need a different parser (for example an optimal parse), which is
format-compatible but a much larger change.

## Reproducing

```sh
lzfse -v -encode -i file -o file.lzfse     # ratio and encode speed
lzfse -v -decode -i file.lzfse -o file.out # decode speed
```

Ratios are deterministic; speeds vary with the CPU, its frequency scaling and
the system load. Compare builds on the same machine, in the same session.
