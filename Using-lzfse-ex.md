# Using lzfse-ex

```
lzfse -encode|-decode [-i input_file] [-o output_file] [-h] [-v]
```

The tool is a filter with explicit file names. It has no suffix conventions:
it never guesses an output name from the input name.

## Flags

| Flag | Meaning |
|---|---|
| `-encode` | compress |
| `-decode` | decompress |
| `-i FILE` | input file; default is stdin |
| `-o FILE` | output file; default is stdout |
| `-v` | verbose statistics on stderr; repeat for no additional effect |
| `-h` | print usage and exit 0 |

## Examples

Compress and decompress a file:

```sh
lzfse -encode -i data.bin -o data.lzfse
lzfse -decode -i data.lzfse -o data.out
```

Pipes, both using stdin and stdout:

```sh
tar -cf - dir | lzfse -encode > dir.tar.lzfse
lzfse -decode < dir.tar.lzfse | tar -xf -
```

Verbose statistics (sizes, ratio, speed):

```sh
lzfse -v -encode -i data.bin -o data.lzfse
```

## File safety

- The destination may not be the input file, **even with the same content
  through a symbolic link or a hard link**. The tool compares device and inode
  (file ID on Windows) and refuses with status 1.
- The output is written to a temporary file in the destination directory,
  synced, and renamed into place. A kill, a full disk or a failed decode
  leaves the previous file untouched; at worst a `NAME.tmp.PID` file remains.
- An existing destination is replaced. There is no confirmation prompt, so the
  tool is safe to use from scripts.

## Exit status

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | any error: usage, unreadable input, invalid or truncated stream, write failure |

The status is currently a single error value; the c-ex common codes
(0/1/2/3, with 2 for usage) are planned for the next release line.

## Memory and limits

The tool reads the whole input into memory and writes the whole output from
memory, so peak memory is about the input size plus the output buffer. For
decoding there is no size hint in the stream, so the buffer starts at four
times the input and grows if the decoder reports it is full. The format's own
limits are in [Compatibility and format](Compatibility-and-format).

## Encoder preset

By default the encoder is byte-identical to Apple's. A build configured with
`-DLZFSE_FAST_ENCODE=ON` (or `make FAST=1`) encodes faster with the same
format; see [Benchmarks](Benchmarks). The preset is a build-time choice, not
a command line flag.
