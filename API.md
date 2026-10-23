# API

The public API is in [`src/lzfse.h`](https://github.com/YadeWira/lzfse-ex/blob/master/src/lzfse.h).
It is the same API as upstream LZFSE plus an additive decode function and
version macros. All symbols use the `lzfse_` prefix, the header is usable from
C++ (`extern "C"`), and the code is C99 with no dependencies.

## Compression

```c
size_t lzfse_encode_scratch_size(void);

size_t lzfse_encode_buffer(uint8_t *dst, size_t dst_size,
                           const uint8_t *src, size_t src_size,
                           void *scratch);
```

- Returns the number of bytes written to `dst`, or `0` on failure (input does
  not fit, or an error). The contents of `dst` are unspecified on failure.
- LZFSE never expands input by more than 12 bytes: `dst_size >= src_size + 12`
  is always sufficient. (The encoder falls back to an uncompressed block.)
- `scratch` may be `NULL`, in which case the function allocates and frees its
  own workspace with one `malloc`/`free` pair. Otherwise it must point to at
  least `lzfse_encode_scratch_size()` bytes. The scratch buffer is not shared
  between calls, so concurrent calls each need their own.
- The workspace is a C struct with 64-bit members: allocate it with `malloc`
  or with an object of sufficient alignment.

## Decompression

```c
size_t lzfse_decode_scratch_size(void);

size_t lzfse_decode_buffer(uint8_t *dst, size_t dst_size,
                           const uint8_t *src, size_t src_size,
                           void *scratch);
```

Returns the number of bytes written on success. Two special cases share the
same value space, which is why the status variant below exists:

- if the destination is too small, the first `dst_size` bytes are written and
  `dst_size` is returned;
- if the input is invalid or truncated, `0` is returned.

A successful decode that produces exactly `dst_size` bytes also returns
`dst_size`, so a caller cannot distinguish "buffer full" from "success".

### Decode with status

```c
enum {
  LZFSE_DECODE_STATUS_OK = 0,
  LZFSE_DECODE_STATUS_DST_FULL = 1,   /* call again with a larger buffer */
  LZFSE_DECODE_STATUS_SRC_EMPTY = 2,  /* truncated input */
  LZFSE_DECODE_STATUS_ERROR = 3       /* invalid input */
};

int lzfse_decode_buffer_with_status(uint8_t *dst, size_t dst_size,
                                    const uint8_t *src, size_t src_size,
                                    void *scratch, size_t *decoded_size);
```

- Returns one of the values above and, when `decoded_size` is non-NULL, the
  number of bytes written (also for `DST_FULL`).
- This removes the ambiguity of `lzfse_decode_buffer()` and lets a caller tell
  corrupt input from a buffer that is merely too small.
- `lzfse_decode_buffer()` and `lzfse_decode_buffer_with_scratch()` keep their
  historical return values; the new function is purely additive.

Damaged input is safe: the decoder never reads or writes outside `src` and
`dst`, returns an error instead of crashing, and does not hang. This is
exercised by the bundled `codec_check` test (see [Testing](Testing)).

## Version macros

```c
#define LZFSE_VERSION_MAJOR 1
#define LZFSE_VERSION_MINOR 0
#define LZFSE_VERSION_PATCH 3
#define LZFSE_VERSION_STRING "1.0.3"
#define LZFSE_EX_VERSION_STRING LZFSE_VERSION_STRING
```

`LZFSE_EX_VERSION_STRING` is an alias provided for codec listings such as
`codecinfo`.

## Example

```c
#include <stdlib.h>
#include <string.h>
#include "lzfse.h"

int roundtrip(const void *src, size_t n) {
  size_t cap = n + 12;                    /* sufficient for any input */
  uint8_t *cmp = malloc(cap);
  uint8_t *out = malloc(n ? n : 1);
  if (!cmp || !out) { free(cmp); free(out); return -1; }

  size_t csize = lzfse_encode_buffer(cmp, cap, src, n, NULL);
  if (csize == 0) { free(cmp); free(out); return -1; }

  size_t dsize = 0;
  int status = lzfse_decode_buffer_with_status(out, n, cmp, csize, NULL,
                                               &dsize);
  int ok = (status == LZFSE_DECODE_STATUS_OK && dsize == n &&
            (n == 0 || memcmp(out, src, n) == 0));

  free(cmp);
  free(out);
  return ok ? 0 : -1;
}
```

## Not public

`src/lzfse_internal.h` exposes the internal streaming state machine and the
LZVN buffer functions (`lzvn_encode_buffer`, `lzvn_decode_buffer`). They are
not exported from the shared library and their interfaces are not stable; use
the four `lzfse_*` functions above.
