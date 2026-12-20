# network-apps

A cross-platform C++23 networking library and accompanying test suite.

## Overview

This repository contains a network library implementation plus test programs. It supports building with both the existing `GNUmakefile` and a new `CMakeLists.txt` for better portability across platforms and toolchains.

Run the commands in this README from the repository root unless noted
otherwise.

## Build Options

### GNU Make

The existing build system uses `gmake` and the provided `GNUmakefile`.

```sh
gmake clean
gmake all
```

### CMake

The CMake build supports the core library, tests, and platform-specific
utilities. You can build in a separate directory:

```sh
cmake -S . -B build-cmake -DCMAKE_BUILD_TYPE=Default
cmake --build build-cmake
```

CMake and its presets require version 3.24 or newer.

CMake supports `Debug`, `Default`, `Minimal`, `Release`, `Small`,
`RelWithDebInfo`, and `MinSizeRel` build types. Compiler selection uses
CMake's standard `CMAKE_CXX_COMPILER` setting. The following options provide
Make-like control over instrumentation and toolchain settings:

With multi-configuration GNU/Clang generators, select `Debug`, `Release`,
`RelWithDebInfo`, or `MinSizeRel` at build time with `--config`; the project's
profile-specific flags follow that selection. To use the additional `Default`,
`Minimal`, or `Small` profiles, include them in `CMAKE_CONFIGURATION_TYPES`
when configuring.

Tests and examples are enabled by default. Use the standard CMake
`-DBUILD_TESTING=OFF` option to disable tests or
`-DBUILD_EXAMPLES=OFF` to disable examples:

```sh
cmake -S . -B build-cmake -DBUILD_TESTING=OFF -DBUILD_EXAMPLES=OFF
```

### macOS

On Apple silicon, use the macOS preset to configure for arm64 with Apple
Clang and the Unix Makefiles generator:

```sh
cmake --preset macos-arm64-debug
cmake --build --preset macos-arm64-debug --parallel
ctest --preset macos-arm64-debug
```

The preset writes build files to
`build-cmake/macos-arm64-debug`. Additional ARM64 presets cover the supported
build profiles:

| Preset | Architecture | Build type |
|--------|--------------|------------|
| `macos-arm64-default` | arm64 | Default |
| `macos-arm64-debug` | arm64 | Debug |
| `macos-arm64-minimal` | arm64 | Minimal |
| `macos-arm64-release` | arm64 | Release |
| `macos-arm64-small` | arm64 | Small |

Each preset has matching configure, build, and test preset names.

For local macOS debugging from Emacs, `.dir-locals.el` selects Dape's
`lldb-dap` adapter. Install it with `brew install lldb`; see Dape's [LLDB
adapter documentation](https://github.com/svaante/dape#supported-debug-adapters)
and Homebrew's [`lldb` formula](https://formulae.brew.sh/formula/lldb). Since
Homebrew keeps `lldb` keg-only, add its executable directory to Emacs's `PATH`,
for example in `~/.zprofile`:

```sh
export PATH="$(brew --prefix lldb)/bin:$PATH"
```

Restart Emacs after changing the path. If using GDB directly, macOS may
require code-signing it with the debugger entitlement to access local
processes; see the [GDB Darwin permissions
guide](https://sourceware.org/gdb/wiki/PermissionsDarwin).

### Ubuntu and Podman

The `Containerfile.ubuntu` file in the repository root describes a build image
based on Ubuntu 24.04 with GCC 14 (for C++23 library support), CMake, Ninja,
GDB, `clangd`, Git, and GoogleTest from the distribution package, so
configuration does not download GoogleTest. Build the image with:

```sh
podman build -t network-apps-build:24.04 -f Containerfile.ubuntu .
```

To pull the base image from a registry mirror, add
`--build-arg BASE_IMAGE=<mirror>/library/ubuntu:24.04`. Mount the source tree
into the container and run the Linux presets there. The `--userns=keep-id`
option keeps build output owned by the invoking user, and `:Z` relabels the
mount for SELinux hosts:

```sh
podman run --rm --userns=keep-id \
  -v "$PWD":/src:Z -w /src \
  network-apps-build:24.04 \
  sh -c 'cmake --preset linux-x64-debug && \
         cmake --build --preset linux-x64-debug --parallel && \
         ctest --preset linux-x64-debug'
```

The presets use the Unix Makefiles generator and are enabled on any Linux
host, so they also work outside the container when a suitable toolchain is
installed. Build files are written to `build-cmake/linux-x64-debug`. The
Linux presets mirror the macOS presets, without an enforced architecture
setting. Choose the name matching the host or configured toolchain:

| Preset | Architecture | Build type |
|--------|--------------|------------|
| `linux-x64-default` | x64 | Default |
| `linux-x64-debug` | x64 | Debug |
| `linux-x64-minimal` | x64 | Minimal |
| `linux-x64-release` | x64 | Release |
| `linux-x64-small` | x64 | Small |
| `linux-arm64-default` | arm64 | Default |
| `linux-arm64-debug` | arm64 | Debug |
| `linux-arm64-minimal` | arm64 | Minimal |
| `linux-arm64-release` | arm64 | Release |
| `linux-arm64-small` | arm64 | Small |

Each preset has matching configure, build, and test preset names.

#### Emacs

To edit and debug from Emacs, start a long-lived container and open the source
tree through TRAMP's `podman` method (built into Emacs 29 and later):

```sh
podman run -d --name network-apps-dev --userns=keep-id \
  -v "$PWD":/src:Z -w /src \
  network-apps-build:24.04 sleep infinity
```

Visit `/podman:network-apps-dev:/src/` and run `M-x gdb` there to debug the
binaries in `build-cmake/linux-x64-debug` with the container's GDB. The
`dape` package can debug through GDB's Debug Adapter Protocol support instead:
run `M-x dape`, which defaults to `unix-server`; edit the `:program` value to
debug another binary such as `unix-client`. The `.dir-locals.el` file selects
the macOS ARM64 preset for local macOS Emacs and the Linux x64 preset for
Linux or Podman remote Emacs. It sets `M-x compile` to configure and build with
that preset, selects Dape's `lldb-dap` adapter on local macOS and GDB on Linux
or Podman, and points Eglot at the corresponding `compile_commands.json`.
Emacs ignores directory-local variables on remote files unless
`enable-remote-dir-locals` is non-nil. Set it in the Emacs initialization file
with `(setq enable-remote-dir-locals t)`. Emacs then asks once to trust these
directory-local variables.

### Cygwin

Install Cygwin 64-bit from the Cygwin setup program. At minimum, select the
`gcc-core`, `gcc-g++`, `make`, `ninja`, `cmake`, `git`, `python3`, and
`curl` packages. The following unattended setup command uses the Cygwin package
mirror and installs the packages for `C:\cygwin64`:

```powershell
setup-x86_64.exe --quiet-mode --root C:\cygwin64 `
  --packages gcc-core,gcc-g++,make,ninja,cmake,git,python3,curl `
  --site https://mirrors.kernel.org/sourceware/cygwin/ `
  --no-shortcuts --no-startmenu --no-desktop
```

Run Cygwin builds from a Cygwin Bash shell. The inherited Windows `PATH` does
not reliably place Cygwin executables first, so set the Cygwin `PATH` explicitly:

```sh
export PATH=/usr/bin:/usr/local/bin:/bin:$PATH
cd /cygdrive/c/Users/mgmor/git/network-apps

cmake -S . -B build-cmake/cygwin-x64-debug \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_COMPILER=/usr/bin/g++
cmake --build build-cmake/cygwin-x64-debug --parallel
ctest --test-dir build-cmake/cygwin-x64-debug --output-on-failure
```

The Cygwin toolchain used for the verified build is GCC/G++ 17.0.0
(experimental snapshot), CMake 4.4.5, Ninja 1.13.2, GNU Make 4.4.1, and Git
2.51.0.

Cygwin adds `_GNU_SOURCE` for portability declarations. Cygwin's
AF_UNIX pathname `::connect()` implementation can block for the Unix socket
client/server tests, so CMake excludes `test-socket-unix` on Cygwin. The
remaining Cygwin CTest suite currently passes 14 tests, including socket-pair
coverage. The Unix-domain client/server example pair is not built on Cygwin.

Norton or another antivirus product may scan newly linked Cygwin executables.
An exclusion for `C:\Users\mgmor\git\network-apps\build-cmake` can avoid repeated
scans and startup delays. Use the narrowest practical exclusion and continue
scanning source and published binaries.

### MSYS2 CLANG64

Install MSYS2, open the **MSYS2 CLANG64** shell, and install the Clang64
toolchain with:

```sh
pacman -Syu
pacman -S --needed \
  mingw-w64-clang-x86_64-clang \
  mingw-w64-clang-x86_64-cmake \
  mingw-w64-clang-x86_64-ninja \
  mingw-w64-clang-x86_64-gdb
```

Restart the CLANG64 shell after package updates, then enter the repository and
build with the Ninja generator:

```sh
export PATH=/clang64/bin:/usr/bin:/bin:$PATH
cd /c/Users/mgmor/git/network-apps

cmake -S . -B build-cmake/msys2-clang64-debug \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_COMPILER=/clang64/bin/clang++
cmake --build build-cmake/msys2-clang64-debug --parallel
ctest --test-dir build-cmake/msys2-clang64-debug --output-on-failure
```

The verified MSYS2 CLANG64 toolchain is Clang 23.1.3,
CMake 4.5.1, and Ninja 1.13.2. CMake recognizes the MSYS system name and
selects Windows/MinGW sources and WinSock automatically. This build currently
passes 13 CTest tests.

### MSYS2 MINGW64

Install MSYS2, open the **MSYS2 MINGW64** shell, and install the MINGW64
toolchain with:

```sh
pacman -Syu
pacman -S --needed \
  mingw-w64-x86_64-gcc \
  mingw-w64-x86_64-cmake \
  mingw-w64-x86_64-ninja \
  mingw-w64-x86_64-gdb
```

Restart the MINGW64 shell after package updates, then enter the repository and
build with the Ninja generator:

```sh
export PATH=/mingw64/bin:/usr/bin:/bin:$PATH
cd /c/Users/mgmor/git/network-apps

cmake -S . -B build-cmake/msys2-mingw64-debug \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_COMPILER=/mingw64/bin/g++
cmake --build build-cmake/msys2-mingw64-debug --parallel
ctest --test-dir build-cmake/msys2-mingw64-debug --output-on-failure
```

The verified MSYS2 MINGW64 toolchain is GCC/G++ 16.2.0,
CMake 4.5.1, and Ninja 1.13.2. CMake recognizes the MSYS system name and
selects Windows/MinGW sources and WinSock automatically. This build currently
passes 13 CTest tests.

### Visual Studio and MSVC

Install Visual Studio with the **Desktop development with C++** workload,
including an MSVC toolset and Windows SDK. CMake presets provide separate
build directories for Visual Studio 2022 and 2026; use the preset matching
the version installed on the machine. List the available presets with:

```sh
cmake --list-presets
```

For Visual Studio 2022, configure, build, and test with:

```sh
cmake --preset vs2022-x64-debug
cmake --build --preset vs2022-x64-debug --parallel
ctest --preset vs2022-x64-debug
```

For Visual Studio 2026, replace `vs2022-x64-debug` with
`vs2026-x64-debug`. The CMake version must recognize the selected Visual
Studio generator. In VS Code, run **CMake: Select Configure Preset**, choose
the matching Visual Studio preset, then use the CMake Tools build and test
commands. This avoids relying on an implicit compiler or generator selection.

Visual Studio's multi-configuration generator selects the configuration at
build time. The project uses the MSVC standard library and WinSock on Windows.
GCC/Clang-specific options such as coverage, `WITH_SANITIZE`, Fortify Source,
and DWARF selection are not available with MSVC.

The GNU Make build profiles are compiler flag recipes, not CMake
configurations. With a single-configuration generator such as Ninja, CMake's
`CMAKE_BUILD_TYPE` can select the project's `Default`, `Debug`, `Minimal`,
`Release`, or `Small` flags. Visual Studio ignores `CMAKE_BUILD_TYPE` and uses
its configuration selected at build time. The closest MSVC configurations
are approximate and do not reproduce the GNU/Clang flags exactly:

| GNU Make profile | GNU/Clang behavior | Closest Visual Studio configuration |
|------------------|--------------------|-------------------------------------|
| `Default` | Debug symbols, no optimization by default | `Debug` |
| `Debug` | `-Og` and debug symbols | `Debug` |
| `Minimal` | `-O1`, preserve frame pointers | `MinSizeRel` |
| `Release` | `-O2`, keep assertions enabled | `Release` |
| `Small` | `-Os` | `MinSizeRel` |

For example, build the size-oriented `Minimal`/`Small` approximations with
`cmake --build <build-directory> --config MinSizeRel`. MSVC's optimization,
debug-runtime, and assertion behavior can differ; notably, the Make `Release`
profile explicitly keeps assertions enabled. The Visual Studio presets in
`CMakePresets.json` currently define `Debug` only. CMake presets are a
cross-platform format, but these presets use Visual Studio generators and
therefore require Windows and the corresponding Visual Studio installation.
Other platforms can use separate presets with Ninja or another available
generator; compiler-specific flags and supported options still vary by
toolchain.

```sh
cmake -S . -B build-cmake \
  -DCMAKE_BUILD_TYPE=Debug \
  -DWITH_COVERAGE=ON \
  -DWITH_SANITIZE=address,undefined \
  -DWITH_LTO=ON \
  -DWITH_LOADMAPS=ON
```

`WITH_SANITIZE` accepts sanitizer names supported by the selected compiler.
Leave it empty to disable sanitizers.
`USING_STDLIB` may be left empty to use the compiler default, or set to
`libc++` or `libstdc++`. For example, select Clang and a specific standard
library or linker with `-DCMAKE_CXX_COMPILER=clang++`,
`-DUSING_STDLIB=libc++`, and `-DUSING_LINKER=lld`. `WITH_FORTIFY_SOURCE`
accepts levels 0 through 3 (or an empty value to disable Fortify); set
`WITH_BACKTRACE=ON` for libstdc++ debug-mode backtraces and
`USING_GDBDWARF` to 2 through 5 to choose the debug information format in
`Default` or `Debug` builds. Coverage is off by default and is available for
`Default` and `Debug` configurations when `BUILD_TESTING=ON`. With a
multi-configuration generator, build the `coverage` target using
`--config Debug` (or `Default` if configured); with testing off, no coverage
instrumentation is added.
LTO and linker maps are opt-in. Assembler
listings are also opt-in, require GCC with GNU assembler, and are written to
the build directory's `listings/` folder.

## Examples

The project builds a Unix-domain client/server example pair on macOS, Linux,
and FreeBSD. It uses sequenced-packet sockets on Linux and FreeBSD, and
newline-delimited stream sockets on macOS:

```sh
cmake --build build-cmake --target examples
```

Start the server in one terminal:

```sh
build-cmake/unix-server
```

Then send a sequence of integers from another terminal; the client prints
their sum:

```sh
build-cmake/unix-client 1 2 3
```

Send `DOWN` to stop the server:

```sh
build-cmake/unix-client DOWN
```

Use `cmake --build build-cmake --target run-examples`
to run the paired example as a smoke test. With GNU Make, use `gmake examples`
to build the programs or `gmake run-examples` to run that smoke test. Examples
are not installed with the library.

Additional examples:

- `resolve-host [hostname]` resolves a host and prints addresses.
- `runtime-info` prints networking runtime version and status.
- `tcp-loopback` binds, connects, and exchanges messages over local TCP.

Build all examples with `cmake --build <build-directory> --target examples`;
run the cross-platform smoke examples with
`cmake --build <build-directory> --target run-examples`.

## Tests

Test targets are enabled by default with `BUILD_TESTING=ON`. CMake uses a
system-installed GoogleTest package when available; otherwise, it fetches the
pinned GoogleTest 1.17.0 release with `FetchContent`. For libstdc++ `Debug` or
`Default` configurations, CMake skips the system package and builds the fetched
dependency to keep its `_GLIBCXX_DEBUG` ABI consistent with the project.

Run the complete CTest suite with:

```sh
cmake --build build-cmake --target check
ctest --test-dir build-cmake --output-on-failure
```

## Installing and Packaging

Install the library and public headers using CMake's install prefix:

```sh
cmake --install build-cmake \
  --prefix install
```

Create a `.tar.gz` package containing the installed files with:

```sh
cmake --build build-cmake --target package
```

The archive is written to the build directory.

## Maintenance and Developer Targets

The CMake build provides equivalents for common Make maintenance targets:

```sh
cmake --build build-cmake --target assembly
cmake --build build-cmake --target compile-flags
cmake --build build-cmake --target sizes
cmake --build build-cmake --target tags
cmake --build build-cmake --target distclean
```

`assembly` writes per-source `.s` files under `assembly/`; `compile-flags`
writes `compile_flags.txt` for single-config generators and
`compile_flags-<config>.txt` for multi-config generators; and `sizes` writes
built library and executable sizes to `sizes.txt`, preserving the previous
report as `sizes.txt~`. The `tags` target is available when ctags is installed.
Source-count targets are also available: `count-source-files`,
`count-library-common-source-files`, `count-library-source-files`,
`count-test-source-files`, and `count-unix-source-files`. CMake's built-in
`clean` target removes compiled outputs; `distclean` additionally removes
generated reports and developer artifacts.

## Running Tests

With CMake, the project is integrated with CTest.

- Run all tests:

```sh
cmake --build build-cmake --target check
```

- Run all tests in parallel:

```sh
cmake --build build-cmake --target check-parallel
```

## Static Analysis

If `cppcheck` is available when CMake is configured, the `analyze` target is
enabled. The `tidy` target is enabled when `clang-tidy` is available and the
CMake generator exports a compile commands database:

```sh
cmake --build build-cmake --target analyze
cmake --build build-cmake --target tidy
```

## Coverage

The CMake build also includes a coverage target.

```sh
cmake --build build-cmake --target coverage
```

If coverage is enabled, this generates:

- `coverage.json`
- `coverage/coverage.html`

Both reports exclude programs under the `examples/` directory and test sources,
so coverage totals reflect production code.

## Notes

- The project is tested on multiple platforms, including Linux, macOS, Cygwin, MinGW, and Visual Studio.
- The CMake integration is intended as a portable alternative to the existing `GNUmakefile`.
On Windows, CMake supports MinGW/MSYS and Visual Studio with MSVC, using the
Windows-specific sources and WinSock library.

## Platform Support

This project has been tested on the following platforms and toolchains. The
Visual Studio 2026 row records a successful CMake configure and build, with all
12 CTest tests passing. The Ubuntu 24.04 WSL2 host row records a successful
Clang 20.1.2 CMake/Ninja build with all 15 CTest tests passing. CMake 3.28.3,
Ninja 1.11.1, GNU Make 4.4.1, and Git 2.43.0 are installed on this host.

| OS Family | Distro / Environment | OS Version (Port) | GCC | Clang | MSVC |
|-----------|----------------------|-------------------|-----|-------|-------|
| GNU/Linux | Debian | 13 (aarch64) | 14.2.0 | 22.1.8 | N/A |
| GNU/Linux | Debian | 13 (x86_64) | 14.2.0 | 19.1.7 | N/A |
| GNU/Linux | Fedora | 42 (x86_64) | 15.2.1 | 20.1.8 | N/A |
| GNU/Linux | Oracle | 9.8 (x86_64) | 14.2.1 | 21.1.8 | N/A |
| GNU/Linux | openSUSE Tumbleweed | 20261219 (x86_64) | 16.2.1 | 23.1.7 | N/A |
| GNU/Linux | Ubuntu (WSL2) | 24.04.5 (x86_64) | 13.3.0 | 20.1.2 | N/A |
| GNU/Linux | Ubuntu (Podman container) | 24.04 (x86_64) | 14.2.0 | N/A | N/A |
| Unix | Apple macOS | 27.2.1 (arm64) | N/A | 21.0.0 | N/A |
| Windows | Cygwin | 10.0 (amd64) | 17.0.0 | N/A | N/A |
| Windows | MSYS2 CLANG64 | 10.0 (amd64) | N/A | 23.1.3 | N/A |
| Windows | MSYS2 MINGW64 | 10.0 (amd64) | 16.2.0 | N/A | N/A |
| Windows | Visual Studio 2026 Professional | Windows (x64) | N/A | N/A | 19.51.36256.0 |

The various OS ports have been tested on the following processors:

| CPU ISA | CPU Vendor and Microarchitecture | 32 bit | 64 bit |
|---------|----------------------------------|--------|--------|
| ARMv8.4-A | Apple M1 | N/A | arm64 |
| x86-64 | Intel Silvermont, Kaby Lake, Coffee Lake, and Alder Lake-S (Core i7-12700) | N/A | amd64 / x86_64 |
