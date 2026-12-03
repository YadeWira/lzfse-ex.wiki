# FAQ

**Is it lossless?**
Yes. Compressing and decompressing returns the exact original bytes; the
tests compare hashes on every round trip.

**Does it work on Windows?**
Yes: x86-64 on Windows 7 or later and x86 on Windows XP SP3 or later, with
MSVC or MinGW-w64. macOS, Linux x86, x86-64 and ARM64 are also supported. See
[Platforms](Platforms).

**Is the output the same as Apple's?**
Below 64 MiB, byte for byte. From 64 MiB up the encoder uses 256 KiB blocks,
so the bytes differ but the format does not: any LZFSE decoder reads both.
Details in [Compatibility and format](Compatibility-and-format).

**Can I read a stream written by an old version?**
Yes. There has been no format change, and every stream any version wrote still
decodes.

**What happens with a corrupt or truncated file?**
The decoder returns an error status; the command line tool exits 1 and writes
no output file. There is no repair. The format has no checksum, so silent
corruption cannot be detected.

**Is it multithreaded?**
No. Encoder and decoder are single-threaded and the command line tool has no
`-th`/`-T` option.

**Does it stream?**
No: the library is buffer-to-buffer and the command line tool reads the whole
input into memory. Peak memory is about the input plus the output buffer.

**Why did my encode of a 3 GiB file produce different bytes from Apple's?**
Because of the blocked path used from 64 MiB up (upstream issue #64). The
format is the same and the stream decodes everywhere.

**Where do I report a bug?**
Open an issue at <https://github.com/YadeWira/lzfse-ex/issues>. Include the
version (release tag or `LZFSE_VERSION_STRING`), platform, compiler and the
smallest input that reproduces it. See [Safety and robustness](Safety-and-robustness).
