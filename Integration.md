# Integration

## Vendoring the sources

heatshrink is small enough to copy into a project. The minimum set is:

    include/heatshrink_common.h
    include/heatshrink_config.h
    include/heatshrink_encoder.h   + src/heatshrink_encoder.c
    include/heatshrink_decoder.h   + src/heatshrink_decoder.c

Set `HEATSHRINK_DYNAMIC_ALLOC` and the static sizes in `heatshrink_config.h`
(or override them with `-D` and your own copy earlier in the include path).

## As a CMake subproject

    add_subdirectory(third_party/heatshrink-ex)
    target_link_libraries(my_app PRIVATE heatshrink::heatshrink_dynamic)

## Against an installed copy

    find_package(heatshrink 0.5 CONFIG REQUIRED)
    target_link_libraries(my_app PRIVATE heatshrink::heatshrink)

## Storing the settings

heatshrink does not put `-w`/`-l` in the stream. A container that wants to be
self-describing should store at least two bytes before the bit stream, for
example:

    magic   'H' 'S'
    flags   version (4 bits) | window_sz2 (4 bits)
    further lookahead_sz2, uncompressed size, checksum ...
    payload raw heatshrink bit stream

`heatshrink-ex` keeps the payload raw on purpose so that existing embedded
decoders keep working; a self-describing frame is planned for a later release
and will be opt-in.

## zpaq-std integration

`zpaq-std` vendors the codec into `compressors/hs` (six files, unmodified) and
drives it through its own `hs_wrapper.c`, which stays in its tree. Integration
is therefore a file replacement, not a library dependency.

* Compile with `HEATSHRINK_DYNAMIC_ALLOC 1` and `HEATSHRINK_USE_INDEX 1`.
* Whole zpaq blocks (up to tens of MB) are passed through
  `sink`/`poll`/`finish`; the decoder input buffer is 256 bytes. Memory used by
  the codec: `w14` = 32 KiB + 64 KiB index (encoder) and 16 KiB + 256 B
  (decoder); `w15` = 64 KiB + 128 KiB and 32 KiB + 256 B.
* Compression levels `-ma:hs` store `w` and `l` in the first byte of the zpaq
  stream (low nibble `w`, high nibble `l`): `0 = w11 l4`, `1 = w13 l5`,
  `2 = w14 l6`. `w15` is not enabled because the ZPAQHS decoder would have to
  support it; measured gain over `w14 l6` on 10 MB of mixed data is +0.3
  percentage points at 60 % of the speed.
* Streams are byte-identical to upstream 0.4.1 for `w <= 14` (198
  file/parameter combinations verified), so existing archives remain valid.

Pending verification on their side: `codec_check` under ASan/UBSan with
corrupted blocks, ZPAQHS and zpaq 7.15 decoding, and Windows 7.

