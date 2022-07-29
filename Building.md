[Getting started](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Getting-started) **>** [**[Building]**](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Building) **>** [Installing](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing) **>** [Tutorial](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Tutorial)

<hr>

First, clone the repo:
```sh
git clone --recursive https://github.com/VowpalWabbit/vowpal_wabbit.git
cd vowpal_wabbit
```

There are several ways to configure the project to choose from:
1. [Using vcpkg and CMake Presets (CMake 3.20+)](#using-vcpkg-and-cmake-presets-cmake-320) (Recommended)
1. [Using vcpkg standalone](#using-vcpkg-standalone)
3. [Using general system dependencies](#using-general-system-dependencies)
4. [Using vendored dependencies](#using-vendored-dependencies) (Not recommended)

# Using vcpkg and CMake Presets (CMake 3.20+)

## Prerequisites

- CMake 3.20+ (For other methods, 3.10+ can be used)
- Ninja

```sh
cmake --preset=vcpkg-release -DBUILD_TESTING=OFF
cmake --build --preset=vcpkg-release
```

# Using vcpkg standalone

```sh
cmake -S . -B build -G Ninja \
    -DCMAKE_BUILD_TYPE:STRING="Release" \
    -DCMAKE_TOOLCHAIN_FILE:FILEPATH="./ext_libs/vcpkg/scripts/buildsystems/vcpkg.cmake" \
    -DFMT_SYS_DEP:BOOL="ON" \
    -DRAPIDJSON_SYS_DEP:BOOL="ON" \
    -DSPDLOG_SYS_DEP:BOOL="ON" \
    -DVW_BOOST_MATH_SYS_DEP:BOOL="ON" \
    -DVW_GTEST_SYS_DEP:BOOL="ON" \
    -DVW_ZLIB_SYS_DEP:BOOL="ON" \
    -DBUILD_TESTING:BOOL="OFF"
cmake --build build
```

# Using general system dependencies

To use dependencies from some other source such as Homebrew, the vcpkg specific pieces just need to be omitted.

`e.g. Homebrew`:
```sh
brew install cmake ninja rapidjson spdlog fmt boost zlib googletest
```

```sh
cmake -S . -B build -G Ninja \
    -DCMAKE_BUILD_TYPE:STRING="Release" \
    -DFMT_SYS_DEP:BOOL="ON" \
    -DRAPIDJSON_SYS_DEP:BOOL="ON" \
    -DSPDLOG_SYS_DEP:BOOL="ON" \
    -DVW_BOOST_MATH_SYS_DEP:BOOL="ON" \
    -DVW_GTEST_SYS_DEP:BOOL="ON" \
    -DVW_ZLIB_SYS_DEP:BOOL="ON" \
    -DBUILD_TESTING:BOOL="OFF"
cmake --build buildZ
```

# Using vendored dependencies

To use vendored dependencies the following can be used:

```sh
cmake -S . -B build -G Ninja \
    -DCMAKE_BUILD_TYPE:STRING="Release" \
    -DFMT_SYS_DEP:BOOL="OFF" \
    -DRAPIDJSON_SYS_DEP:BOOL="OFF" \
    -DSPDLOG_SYS_DEP:BOOL="OFF" \
    -DVW_BOOST_MATH_SYS_DEP:BOOL="OFF" \
    -DVW_GTEST_SYS_DEP:BOOL="OFF" \
    -DVW_ZLIB_SYS_DEP:BOOL="OFF" \
    -DBUILD_TESTING:BOOL="OFF"
cmake --build build
```

# Notes
## Windows specific info

- `10.0.16299.0` or newer Windows 10 SDK must be installed
- The default triplet on Windows is 32 bit. Therefore `-DVCPKG_TARGET_TRIPLET=x64-windows` should be added to the first CMake command to use 64 bit.
- To generate a Windows solution `-A x64 -G "Visual Studio 17 2022"` should also be added to the CMake command. It will generate a solution in the build directory that can be opened.
  - Alternatively, you can use Visual Studio's `open folder` feature to open the repo directly without needing to run any CMake commands

## WSL
- If using `WSL` ensure you clone the repo in WSL and not in Windows to prevent broken line endings.
- If building on WSL on an NTFS drive, also be sure that the drive is mounted with the "metadata" option, or CMake will not complete successfully. (See: [here](https://github.com/microsoft/WSL/issues/4257#issuecomment-507799403))

## Compiling a Static Executable

A statically linked `vw` executable that is not sensitive to boost
version upgrades and can be safely copied between different Linux
versions (e.g. even from Ubuntu to Red-Hat) can be built with:

```sh
cmake -S . -B build -DSTATIC_LINK_VW=ON
cmake --build build --target vw_cli_bin
```

## Running tests
Unit tests:
```
ctest --test-dir build --label-regex VWTestList
```

Integration tests:
```
python test/run_tests.py --epsilon 0.01 --fuzzy_compare
```

If you see:
```
Diff OK, Minor float difference ignored
```
That's ok. Floating point arithmetic does not round exactly the same way on all platforms.

[Next step: Installing](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing)
