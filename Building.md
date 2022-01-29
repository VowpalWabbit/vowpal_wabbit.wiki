[Getting started](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Getting-started) **>** [Dependencies](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Dependencies) **>** [**[Building]**](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Building) **>** [Installing](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing) **>** [Tutorial](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Tutorial)

<hr>

## CMake Configuration
CMake is used to generate the build system used on each platform. It allows for extensive configuration of the build definition. The following sections explain some of the most common configuration options available.

### Options
The CMake definition supports the following options that can be set when invoking CMake:

| Option  | Description | Values | Default |
| ------- | ----------- |------- |-------- |
| CMAKE_BUILD_TYPE | Controls base flags for building. Release includes optimization, Debug is unoptimized  | Debug, Release  | Release |
| PROFILE | Turn on flags required for profiling | ON, OFF | OFF |
| VALGRIND_PROFILE | Turn on flags required for profiling with valgrind in gcc | ON, OFF | OFF |
| GCOV | Turn on flags required for code coverage in gcc | ON, OFF | OFF |
| WARNINGS | Turn on warning flags | ON, OFF | ON |
| STATIC_LINK_VW | Link VW executable statically | ON, OFF | OFF |
| VW_INSTALL | Add install targets | ON, OFF | ON |
| BUILD_TESTS | Build and enable tests | ON, OFF | ON |
| BUILD_JAVA | Add Java targets | ON, OFF | OFF |
| BUILD_PYTHON | Add Python targets | ON, OFF | OFF |
| PY_VERSION | Python version to build Python bindings for | x.x | 2.7 |
| BUILD_DOCS | Add documentation targets | ON, OFF | OFF |
| BUILD_FLATBUFFERS | Turn on flatbuffer support | ON, OFF | OFF |

Options can be specified at configuration time on the command line, for example:
```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF -DVW_INSTALL=OFF
```

### Build type

The default build type is release. To perform a debug build this should be specified at configure time.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
```

## Linux/MacOS
On most systems, from the `vowpal_wabbit` directory, you should be able to build with:
```sh
cmake -S . -B build
cmake --build build --parallel $(nproc) --target vw-bin
```
which calls cmake under the hood and creates a binary in the `build` directory.

If the above commands don't work then CMake may be too old. You can try with the following:
```sh
mkdir build
cd build
cmake ..
make vw-bin -j $(nproc)
```

### Using Vcpkg with Cmake
If using vcpkg for dependencies the toolchain file needs to be supplied to cmake at configuration time:
```sh
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg root>/scripts/buildsystems/vcpkg.cmake
```

### Specify compiler

CMake allows you to specify the compile to be used with environment variables

```sh
export CC=clang
export CXX=clang++
cmake -S . -B build
```

### Compiling a Static Executable

A statically linked `vw` executable that is not sensitive to boost
version upgrades and can be safely copied between different Linux
versions (e.g. even from Ubuntu to Red-Hat) can be built with:

```sh
cmake -S . -B build -DSTATIC_LINK_VW=ON
cmake --build build --parallel $(nproc) --target vw-bin
```

### Running Test Suite
The following command will build all dependencies and then run the test suite:
```
make test_with_output -j `nproc`
```
Everything should pass. If you see:
```
minor (<0.001) precision differences ignored
```
That's ok. Floating point arithmetic does not round exactly the same way on all platforms.

[Next step: installing on Linux](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing#linux)

## Windows
```cmd
cmake -S . -B build  -DCMAKE_TOOLCHAIN_FILE=<vcpkg_root>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows -A x64 -G "Visual Studio 16 2019"
rem Generates a solution you can open and use in Visual Studio
.\build\vowpal_wabbit.sln
```

> See [here](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Building-windows-old-solution) for the old instructions for the solution based approach.

[Next step: installing on Windows](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing#windows)