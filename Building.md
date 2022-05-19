[Getting started](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Getting-started) **>** [Dependencies](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Dependencies) **>** [**[Building]**](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Building) **>** [Installing](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing) **>** [Tutorial](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Tutorial)

<hr>

In most cases the default build should work:
```
cmake -S . -B build
cmake --build build --target vw_cli_bin
```

## CMake Configuration
CMake is used to generate the build system used on each platform. It allows for extensive configuration of the build definition. The following sections explain some of the most common configuration options available.

### Common options
The CMake definition supports the following options that can be set when invoking CMake:

| Option  | Description | Values | Default |
| ------- | ----------- |------- |-------- |
| VW_GCOV | Turn on flags required for gcov | ON, OFF | OFF |
| WARNINGS | Turn on warning flags | ON, OFF | ON |
| WARNING_AS_ERROR | Turn on warning as error | ON, OFF | OFF |
| STATIC_LINK_VW | Link VW executable statically | ON, OFF | OFF |
| STATIC_LINK_VW_JAVA | Link VW-JNI shared library statically | ON, OFF | OFF |
| VW_INSTALL | Add install targets | ON, OFF | OFF |
| BUILD_BENCHMARKS | Build benchmarks | ON, OFF | OFF |
| BUILD_ONLY_STANDALONE_BENCHMARKS | Build only the benchmarks that can run standalone (and do not use vw internals) | ON, OFF | OFF |
| BUILD_JAVA | Add Java targets | ON, OFF | Off |
| BUILD_PYTHON | Add Python targets | ON, OFF | Off |
| BUILD_DOCS | Add documentation targets | ON, OFF | Off |
| BUILD_EXPERIMENTAL_BINDING | Add targets for experimental bindings | ON, OFF | OFF |
| LTO | Enable Link Time optimization (Requires Release build, only works with clang and linux/mac for now) | ON, OFF | Off |
| RAPIDJSON_SYS_DEP | Override using the submodule for RapidJSON dependency. Instead will use find_package | ON, OFF | OFF |
| FMT_SYS_DEP | Override using the submodule for FMT dependency. Instead will use find_package | ON, OFF | OFF |
| SPDLOG_SYS_DEP | Override using the submodule for spdlog dependency. Instead will use find_package | ON, OFF | OFF |
| VW_BOOST_MATH_SYS_DEP | Override using the submodule for boost math dependency. Instead will use find_package | ON, OFF | OFF |
| VW_ZLIB_SYS_DEP | Override using the submodule for zlib dependency. Instead will use find_package | ON, OFF | ON |
| VW_BUILD_VW_C_WRAPPER | Enable building the c_wrapper project | ON, OFF | ON |
| BUILD_FLATBUFFERS | Build flatbuffers | ON, OFF | OFF |
| BUILD_PRIVACY_ACTIVATION | Enable privacy activation feature | ON, OFF | OFF |

Options can be specified at configuration time on the command line, for example:
```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF -DVW_INSTALL=OFF
```

If the above commands don't work then CMake may be too old. You can try with the following:
```sh
mkdir build
cd build
cmake ..
make vw_cli_bin -j $(nproc)
```

### Using Vcpkg with Cmake
If using vcpkg for dependencies the toolchain file needs to be supplied to cmake at configuration time:
```sh
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg root>/scripts/buildsystems/vcpkg.cmake
```

### Compiling a Static Executable

A statically linked `vw` executable that is not sensitive to boost
version upgrades and can be safely copied between different Linux
versions (e.g. even from Ubuntu to Red-Hat) can be built with:

```sh
cmake -S . -B build -DSTATIC_LINK_VW=ON
cmake --build build --target vw_cli_bin
```

### Running tests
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

[Next step: installing on Linux](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing#linux)

## Windows
```cmd
cmake -S . -B build  -DCMAKE_TOOLCHAIN_FILE=<vcpkg_root>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows -A x64 -G "Visual Studio 16 2019"
rem Generates a solution you can open and use in Visual Studio
.\build\vowpal_wabbit.sln
```

[Next step: installing on Windows](https://github.com/VowpalWabbit/vowpal_wabbit/wiki/Installing#windows)