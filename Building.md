# Building

Requirements: a C99 compiler and CMake 3.5 or newer. There are no external
dependencies.

## Linux (native)

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Install:

```sh
cmake --install build --prefix /usr/local
```

The classic `Makefile` is still available and builds a static library plus
the command line tool:

```sh
make -j
make install INSTALL_PREFIX=/usr/local
```

## Linux x86 (32-bit)

```sh
cmake -S . -B build-x86 -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS=-m32 -DCMAKE_EXE_LINKER_FLAGS=-m32
cmake --build build-x86 --parallel
ctest --test-dir build-x86 --output-on-failure
```

Requires the 32-bit libc (`gcc-multilib` on Debian/Ubuntu). The command line
tool uses 64-bit file offsets on 32-bit POSIX systems, so files larger than
2 GiB can be read.

## Linux ARM64

Cross compilation with the GNU toolchains, running the tests under qemu-user:

```sh
cmake -S . -B build-arm64 -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
  "-DCMAKE_CROSSCOMPILING_EMULATOR=qemu-aarch64;-L;/usr/aarch64-linux-gnu"
cmake --build build-arm64 --parallel
ctest --test-dir build-arm64 --output-on-failure
```


## Windows (MSVC)

```bat
cmake -S . -B build -A x64
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

Use `-A Win32` for 32-bit. The x86 build runs on Windows XP SP3 and later
(it uses msvcrt APIs available there); the x86-64 build requires Windows 7 or
later. Windows XP has been verified with the MinGW-w64 x86 build: the test
suite, `codec_check` and roundtrips up to 10 MB pass on a real XP SP3 VM.

## Windows (MinGW-w64) and testing under Wine

```sh
cmake -S . -B build-win -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_C_COMPILER=x86_64-w64-mingw32-gcc
cmake --build build-win --parallel
ctest --test-dir build-win --output-on-failure   # uses Wine if installed
```

Both `x86_64-w64-mingw32-gcc` and `i686-w64-mingw32-gcc` are supported.
Shared builds export the API through `LZFSE_API` (`LZFSE_DLL`).

## macOS

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

The Xcode project (`lzfse.xcodeproj`) is still present for Xcode users.

## All targets at once

On a Linux host with the cross toolchains installed, `scripts/ci-matrix.sh`
builds and tests every available target:

```sh
./scripts/ci-matrix.sh
./scripts/ci-matrix.sh linux-x64 windows-x64   # only selected targets
```

| Target        | Toolchain                        | Runs tests with    |
|---------------|----------------------------------|--------------------|
| `linux-x64`   | host GCC/Clang                   | native             |
| `linux-x86`   | host compiler `-m32`             | native             |
| `linux-arm64` | `aarch64-linux-gnu-gcc`          | `qemu-aarch64`     |
| `windows-x64` | `x86_64-w64-mingw32-gcc`         | Wine               |
| `windows-x86` | `i686-w64-mingw32-gcc`           | Wine               |
| `sanitizers`  | host compiler, ASan + UBSan      | native             |

Targets whose toolchain is missing are reported and skipped.

## Build options

| Option                   | Default | Meaning                                |
|--------------------------|---------|----------------------------------------|
| `BUILD_SHARED_LIBS`      | `ON`    | Build `liblzfse` as a shared library   |
| `LZFSE_BUNDLE_MODE`      | auto    | Do not install when used via `add_subdirectory` |
| `LZFSE_DISABLE_TESTS`    | off     | Do not build or register tests         |
| `ENABLE_SANITIZER`       | empty   | e.g. `address,undefined`               |
