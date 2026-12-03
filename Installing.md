# Installing

`lzfse-ex` has no dependencies beyond a C99 compiler and either `make` or
CMake 3.5 or later. There are **no prebuilt binaries**: it is built from
source.

## Build and install

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
sudo cmake --install build --prefix /usr/local
```

The classic Makefile builds the same static library and tool:

```sh
make -j
make install INSTALL_PREFIX=/usr/local
```

Both install:

```
/usr/local/bin/lzfse        command line tool
/usr/local/include/lzfse.h  library header
/usr/local/lib/liblzfse.a   library
```

With CMake, `liblzfse` is a shared library by default; set
`-DBUILD_SHARED_LIBS=OFF` for a static one. The Xcode project
(`lzfse.xcodeproj`) installs the same three files on macOS.

## Platforms

| System | Architectures | Notes |
|---|---|---|
| Linux | x86, x86-64, ARM64 | GCC or Clang |
| Windows | x86 (XP SP3+), x86-64 (7+) | MSVC or MinGW-w64 |
| macOS | Intel, Apple Silicon | Apple Clang |

Details and what the CI runs: [Platforms](Platforms). Cross compilation and
Windows commands: [Building](Building).

## Verify the build

```sh
ctest --test-dir build --output-on-failure   # 18 tests
```

and a round trip of any file:

```sh
printf 'hello' | build/lzfse -encode | build/lzfse -decode
```

## Vendoring into another project

The release archive `lzfse-ex-<version>-embed.tar.gz` contains only the 14
library `.c`/`.h` files (no command line tool, no tests). Add them to your
source tree and compile them with the rest of your code; `lzfse.h` is the only
header a caller needs.
